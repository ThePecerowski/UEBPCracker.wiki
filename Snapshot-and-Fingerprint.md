# Snapshot and Fingerprint

UEBPCracker's snapshot system provides stable, content-addressed fingerprints of Blueprint state — enabling restart-stable change detection, semantic diff, and the ownership baseline for patch operations.

---

## Overview

A **snapshot** captures the current state of a Blueprint and stores it in an in-memory 32-slot FIFO. Each snapshot has a unique ID and three fingerprints.

**Tools:**
- `GetBlueprintSnapshot` — capture a snapshot
- `CompareBlueprintSnapshots` — element-level diff between two snapshots

---

## Fingerprint Types

| Type | What it covers | Includes node positions? | Use case |
|---|---|---|---|
| **Semantic** | Variables, components, graphs, nodes (kind/identity), connections, pin defaults, CDO defaults | ❌ | Change detection, restart stability, ownership baseline |
| **Layout** | Node X/Y coordinates, comment text only | ✅ | Detecting layout-only edits |
| **Full** | Semantic + layout combined | ✅ | Complete equality check |

### Blake3 format

All fingerprints use **BLAKE3** and are formatted as:
```
blake3:<64 hex chars>
```

Example:
```
blake3:f820f1d1a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1
```

> The `blake3:` prefix is 7 characters. Total fingerprint string length: **71 characters**.

---

## Snapshot Store

- **Capacity:** 32 slots (FIFO — oldest evicted when full)
- **Lifetime:** In-memory only; not persisted to disk
- **ID format:** `snapshot:<UUID>` (e.g. `snapshot:a3b4c5d6-1234-...`)
- **Stability:** Semantic fingerprint is **restart-stable** — the same Blueprint produces the same semantic fingerprint after editor restart (verified at 59/59 assertions in Module 21)

---

## What the Semantic Fingerprint Includes

The semantic fingerprint covers **content identity**, not implementation details:

| Included | Excluded |
|---|---|
| Variable names, types, default values | Generated class path (SKEL_/REINST_ prefixed names) |
| Component names, classes, hierarchy | Compile status (compiled/uncompiled) |
| Graph names and kinds | Package dirty state |
| Node identity (kind, event name, function path, variable name) | Node X/Y positions |
| Node pin connections (topology) | Comment text |
| Pin default values (codec-normalized) | Internal GUIDs (variable/component GUIDs are normalized) |
| CDO property defaults | |

### CDO defaults

Blueprint variable defaults are **not stored in `NewVariables[].DefaultValue`** after compile in UE 5.8 — the compiler bakes them into the CDO (Class Default Object). The snapshot system reads CDO defaults via `FBlueprintEditorUtils::PropertyValueToString` and normalizes them through `FUEBPDefaultValueCodec::Decode`.

---

## Element-Level Diff

`CompareBlueprintSnapshots` returns an element-level diff with **logical paths**:

```json
{
  "success": true,
  "snapshotIdA": "snapshot:...",
  "snapshotIdB": "snapshot:...",
  "semanticFingerprintA": "blake3:...",
  "semanticFingerprintB": "blake3:...",
  "changed": true,
  "diff": [
    {
      "path": "variables/Health/defaultValue",
      "changeType": "modified",
      "before": "100.0",
      "after": "200.0"
    },
    {
      "path": "graphs/EventGraph/nodes/PrintString_0/pins/InString/default",
      "changeType": "modified",
      "before": "Hello!",
      "after": "Health changed!"
    },
    {
      "path": "variables/MaxHealth",
      "changeType": "added"
    }
  ]
}
```

### Change types

| Type | Meaning |
|---|---|
| `added` | Element exists in B but not in A |
| `removed` | Element exists in A but not in B |
| `modified` | Element exists in both; value changed |
| `unchanged` | Element exists in both; identical |

---

## Partial Snapshot Failure

Snapshots **fail rather than hash incomplete data**. A snapshot fails with an error if:

| Condition | Error code |
|---|---|
| Result exceeds 8 MiB cap | `UEBP.SNAPSHOT_LIMIT_EXCEEDED` |
| Unresolved type reference | `UEBP.UNRESOLVED_REFERENCE` |
| Graph topology inconsistency | `UEBP.INCONSISTENT_GRAPH` |

---

## Content Fingerprint (for Recovery)

The **content fingerprint** used in recovery verification is different from the snapshot fingerprint:

- It is **GUID-normalized**: component/variable/graph GUIDs are stripped; node GUIDs are mapped to stable ordinals
- **Node array order is unstable** across reinstancing — nodes are sorted by `(identity_kind, identity_name, x, y)` before ordinal assignment
- Connection endpoints are remapped to use ordinal-based node references

This allows verifying restore correctness even though `DuplicateAsset` regenerates all GUIDs (see [[Transaction and Recovery]]).

---

## Usage Patterns

### Capture before and after a change

```
1. GetBlueprintSnapshot → snapshotA
2. [make changes via tools]
3. GetBlueprintSnapshot → snapshotB
4. CompareBlueprintSnapshots snapshotA snapshotB → diff
```

### Verify restart stability

```
1. GetBlueprintSnapshot → snapshotA (before restart)
2. [restart editor]
3. GetBlueprintSnapshot → snapshotB (same Blueprint)
4. CompareBlueprintSnapshots → should show semanticFingerprintA == semanticFingerprintB
```

### Use as patch baseline

Snapshot semantic fingerprints serve as the **base fingerprint** in the patch ownership manifest. The three-way diff compares:
- `baseFp` — fingerprint when plugin last wrote this element
- `currentFp` — fingerprint of element right now
- `specFp` — fingerprint of element as described in the new spec

See [[Patch and Idempotency]] for details.

---

## See Also

- [[Patch and Idempotency]] — how fingerprints enable three-way diff
- [[Transaction and Recovery]] — content fingerprint in restore verification
- [[Tool Reference]] — `GetBlueprintSnapshot`, `CompareBlueprintSnapshots`
