# Patch and Idempotency

UEBPCracker's patch system allows safely updating **existing, plugin-owned** Blueprints using a three-way ownership diff — similar to a 3-way merge in version control.

---

## Overview

Direct tool calls (like `AddVariable`, `AddNode`) always create new elements. The patch system handles **updates to existing content** by tracking what the plugin previously wrote and detecting user changes.

**Tools:**
- `PlanBlueprintPatch` — compute three-way diff, return sealed plan hash
- `ApplyBlueprintPatch` — apply the plan using the sealed hash

---

## Ownership Manifest

Every element written by UEBPCracker is tracked in an **ownership manifest** stored as asset metadata on the Blueprint package:

```json
{
  "documentId": "health_actor_v1",
  "lastSpecHash": "sha256:...",
  "elements": [
    {
      "specId": "health",
      "kind": "variable",
      "unrealName": "Health",
      "unrealGuid": "{A1B2C3D4-...}",
      "baseSemanticFingerprint": "blake3:f820f1d1...",
      "baseSnapshotFingerprint": "blake3:9b2c1d8e..."
    },
    {
      "specId": "begin_play",
      "kind": "node",
      "graphKey": "EventGraph",
      "unrealGuid": "{E5F6A7B8-...}",
      "identityKind": "event_override",
      "identityName": "ReceiveBeginPlay",
      "baseSemanticFingerprint": "blake3:..."
    }
  ]
}
```

---

## Three-Way Diff

For each element in the spec, the patch planner compares three fingerprints:

```
Base fingerprint   = what plugin wrote last time
Current fingerprint = what is in the Blueprint right now
Spec fingerprint   = what the new spec wants
```

### Decision table

| Base == Current | Spec == Current | Decision |
|---|---|---|
| ✅ Yes | ✅ Yes | **No-op** (element already matches spec) |
| ✅ Yes | ❌ No | **Patch** (plugin can safely update — user hasn't changed it) |
| ❌ No | ✅ Yes | **No-op** (user changed it, but it already matches the spec) |
| ❌ No | ❌ No | **Conflict** (user changed it AND spec wants something different) |

### Conflict check order

Conflict is checked **before** the no-op branch. An element with a non-empty conflict detail is always a conflict, even if the diff appears empty.

---

## Sealed Plan Hash

The plan hash ensures the plan you approved is the plan that gets applied:

```
planHash = SHA1(
    specContentHash +
    policyFingerprint +
    baseFp +
    currentFp
)
```

If the Blueprint changes between `PlanBlueprintPatch` and `ApplyBlueprintPatch`, the `currentFp` changes → hash mismatch → `UEBP.PLAN_HASH_MISMATCH`.

If security policy changes → `policyFingerprint` changes → hash mismatch → must re-plan.

---

## Idempotency

Applying the same spec twice is safe:

- First apply: all elements → `Patch`
- Second apply (identical Blueprint): all elements → `No-op` (base == current == spec)
- Result: zero mutations, no recompile, no resave

**Note:** The plan hash **must include** the current semantic fingerprint in its inputs. Without it, identical spec ops would produce identical hashes even when the Blueprint has changed — making the "stale plan hash" check never trigger.

---

## Node Adoption

For Blueprints that already have matching content (e.g. default event nodes that every Actor BP ships with), the patch system uses **node adoption** via stable identity matching:

- Event nodes: matched by `(identity_kind, event_name)`
- Function nodes: matched by `(identity_kind, function_path)`
- Variable nodes: matched by `(identity_kind, variable_name)`

Adopted nodes are added to the ownership manifest as plugin-owned, with their existing GUID.

The manifest's `BuildManifest` falls back to stable-signature matching for adopted nodes when `NodeIdToGuid` (from this run's newly-created nodes) doesn't contain the ID.

---

## RecommitOwnership

After a successful restore from backup (see [[Transaction and Recovery]]), `DuplicateAsset` regenerates all GUIDs. The old ownership manifest references stale GUIDs, which would cause the next three-way plan to see every element as "user changed."

`FUEBPPatchService::RecommitOwnership` fixes this:
1. Reload manifest
2. Take live snapshot of restored asset
3. Re-match elements by **stable identity** (variable/component by name; node by single-candidate identity_name in the graph)
4. Refresh `UnrealGuid + Base*Fingerprint + BaseSnapshotFingerprint`
5. `WriteAssetMetadata + Save`

Keeps `DocumentId` and `LastSpecHash` unchanged.

---

## Patch Conflict Resolution

When the planner detects conflicts:

1. `PlanBlueprintPatch` returns the conflict list — **no mutation yet**
2. The AI or user reviews the conflicts
3. Options:
   - **Accept spec:** User manually adjusts the Blueprint to match the conflict element, then re-plan
   - **Accept user change:** Update the spec to reflect what the user wants, then re-plan
   - **Keep user change (exclude element):** Remove the element from the spec, then re-plan

There is no automatic conflict resolution. Conflicts always require human decision.

---

## Unmanaged Content Protection

Elements NOT in the ownership manifest (i.e. created manually in the editor) are protected:

```
UEBP.UNMANAGED_CONTENT_PROTECTED
```

The patch system will not touch manually-created variables, nodes, or components — only plugin-owned elements.

---

## Example Workflow

```
1. CreateBlueprint + ApplyBlueprintSpec
   → Health variable written, owned, baseFp recorded

2. [Manual edit: user changes Health default from 100 to 150 in editor]

3. PlanBlueprintPatch (spec still says 100)
   → base=100, current=150, spec=100
   → Decision: CONFLICT (base≠current AND current≠spec)
   → Returns conflict report (no mutation)

4. [User decides: spec wins. Manually resets Health to 100 in editor]

5. PlanBlueprintPatch again
   → base=100, current=100, spec=100
   → Decision: No-op
   → planHash returned

6. ApplyBlueprintPatch (expected_plan_hash=<hash>)
   → Zero mutations, compile skipped (no changes), result: success
```

---

## See Also

- [[Snapshot and Fingerprint]] — fingerprint mechanics
- [[Transaction and Recovery]] — backup before patch, undo on failure
- [[Security Model]] — sealed plan hash, unmanaged content guard
- [[Tool Reference]] — `PlanBlueprintPatch`, `ApplyBlueprintPatch`
