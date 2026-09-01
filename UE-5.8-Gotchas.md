# UE 5.8 Gotchas

This page documents confirmed Unreal Engine 5.8 API behaviors that differ from documentation, older engine versions, or common expectations. All entries are verified against UE 5.8.2 (CL 56702186) on Windows x64.

Source: [`memory-bank/gotchas_export.md`](https://github.com/ThePecerowski/UEBPCracker/blob/main/memory-bank/gotchas_export.md)

---

## API Naming Changes

### `FString::Last()` removed
`FString::Last()` does not exist in UE 5.8.
```cpp
// Wrong:
TCHAR c = MyStr.Last();
// Correct:
TCHAR c = MyStr[MyStr.Len() - 1];
```

### `UEnum::FindEnumIndex` removed
```cpp
// Wrong:
int32 idx = MyEnum->FindEnumIndex(NAME_Something);
// Correct:
int32 idx = MyEnum->GetIndexByNameString(TEXT("Something"));
```

### `UEditorAssetSubsystem::Get()` does not exist
```cpp
// Wrong:
UEditorAssetSubsystem* Sub = UEditorAssetSubsystem::Get();
// Correct:
UEditorAssetSubsystem* Sub = GEditor->GetEditorSubsystem<UEditorAssetSubsystem>();
```

Same for `UEditorValidatorSubsystem`.

### `FUNC_Deprecated` / `FUNC_Latent` / `FUNC_BlueprintImplementableEvent` removed
Use metadata instead:
```cpp
// Deprecated:
bool bLatent = Func->HasAnyFunctionFlags(FUNC_Latent);
// Correct:
bool bLatent = Func->HasMetaData(TEXT("Latent"));

// CRITICAL: GetMetaData(...).IsEmpty() misses valueless meta keys!
// meta=(Latent,...) stores an EMPTY STRING — always use HasMetaData, not IsEmpty check
```

---

## Blueprint API Behaviors

### `AddFunctionGraph` creates ONLY the entry node
`UBlueprintEditorLibrary::AddFunctionGraph(BP, Name)` creates only the function entry node — NOT the result/return node. Add a return node explicitly if needed.

### Blueprint function name lookup is unreliable
`FindFunctionByName(IncludeSuper)` is unreliable in UE 5.8. Walk the hierarchy manually:
```cpp
for (TFieldIterator<UFunction> It(Class, EFieldIterationFlags::None); It; ++It) {
    // EFieldIterationFlags::None in 5.8 = ExcludeSuper doesn't exist; default IS IncludeSuper
}
```

### Function names may live in ScriptName meta
Blueprint function names may be in `ScriptName` meta:
- `K2_SetActorLocation` → ScriptName = `"SetActorLocation"`
- Collision checks must compare both `GetFName()` AND `ScriptName` meta

### `ReceiveBeginPlay` not `BeginPlay`
`AActor::BeginPlay` is NOT a `UFUNCTION` — the BP-overridable event is `ReceiveBeginPlay` (BlueprintImplementableEvent).

```
// Wrong event name:
event_override: "BeginPlay"
// Correct:
event_override: "ReceiveBeginPlay"
```

### Default Actor Blueprint ships with event nodes
New Actor Blueprints from `CreateBlueprintAssetWithParent` ship with default `ReceiveBeginPlay`, `ActorBeginOverlap`, and `Tick` event nodes. If you then call `add_node event_override ReceiveBeginPlay`, it returns `UEBP.EVENT_ALREADY_IMPLEMENTED`. Reuse the existing node's GUID or adopt it via the patch system.

### `CreateBlueprintAssetWithParent` does NOT save the package
The newly created Blueprint is not saved automatically. Call `UEditorAssetSubsystem::SaveLoadedAsset(Blueprint, true)` before reload tests.

---

## K2 Node Creation

### `FGraphNodeCreator::Finalize()` implicitly calls `AllocateDefaultPins()`
When `Pins.Num() == 0`, `Finalize()` calls `AllocateDefaultPins()`. **Never call it again after Finalize** — doing so duplicates every pin (custom event/variable/flow nodes get 4 pins instead of 2).

### `UBlueprintFunctionNodeSpawner` position snapping
The spawner snaps node positions to a 16-unit floor:
```
x=1000 → 992  (16 * floor(1000/16) = 16*62 = 992)
y=600  → 592
```
Postcondition checks must accept both requested and snapped coordinates.

### Event override node on postcondition failure stays in graph
If a postcondition fails after node creation (e.g. position mismatch), the created node **remains in the graph** — rollback is deferred to the undo loop (Module 23 mechanics).

---

## JSON API

### `FJsonSerializer::Deserialize` drops top-level scalars
`FJsonSerializer::Deserialize` returns false and drops top-level scalar values (root state only accepts `{` or `[`). Workaround: wrap scalars in a 1-element array.

### `FJsonObject::TryGetField` returns a VALUE in UE 5.8 (not a pointer)
```cpp
// Wrong (older API references):
const TSharedPtr<FJsonValue>* V = Obj->TryGetField(TEXT("x"));
// Correct (UE 5.8):
const TSharedPtr<FJsonValue> V = Obj->TryGetField(TEXT("x"));
if (V.IsValid() && V->Type == EJson::Array) { ... }
```

### `FJsonObject::Values` keys are `UE::FSharedString`
```cpp
// Wrong:
FString Key = Pair.Key;
// Correct:
FString Key(Pair.Key.operator*(), Pair.Key.Len());
```

### `FJsonObject` has no `DeepCopy()` in UE 5.8
Serialize and re-deserialize to get a deep copy.

### `TJsonWriter::WriteValue(FString)` inside an object crashes
```cpp
// WRONG — crashes with appError (JsonWriter.h:250):
Writer->WriteValue(FString("something")); // inside WriteObjectStart/End
// Correct:
Writer->WriteIdentifierPrefix(TEXT("key"));
Writer->WriteValue(FString("something"));
```

Object keys MUST use `WriteIdentifierPrefix(Key)` before `WriteValue`.

### `FJsonSerializer::Serialize(bare FJsonValue scalar, "")` returns false
Top-level scalar serialization fails silently. Write scalars via `TJsonWriter::WriteValue` directly.

### RapidJSON rejects trailing non-whitespace after root
Trim spec text before parsing:
```cpp
SpecText.TrimEndInline(); // remove trailing whitespace BEFORE parse
```

---

## `FUTF8ToTCHAR` Uninitialized Slack — CRITICAL

```cpp
// WRONG — leaves garbage TCHARs at tail (causes nondeterministic JSON parse failures):
FUTF8ToTCHAR Converted(reinterpret_cast<const ANSICHAR*>(Bytes.GetData()), Bytes.Num());
FString Str(Converted.Get());

// Correct — NUL-terminate first, use null-terminated ctor:
Bytes.Add(0);
FUTF8ToTCHAR Converted(reinterpret_cast<const ANSICHAR*>(Bytes.GetData()));
FString Str(Converted.Get());
```

The ctor `FUTF8ToTCHAR(const ANSICHAR*, int32 Len)` leaves uninitialized slack in the result. The garbage TCHARs caused UE's JSON parser to report "Unexpected additional input found" nondeterministically (when garbage happened to be whitespace, it parsed successfully!).

---

## Name Collisions with UE Globals

### `MakeError` collides with UE 5.8 global template
`UE/Core` has a global `MakeError(ArgTypes&&...)` in `Templates/ValueOrError.h`. A local helper `MakeError(const FString&, ...)` loses overload resolution. Use a distinct name: `MakeUebpError`, `MakeDomainAssetError`, etc.

### `EscapeJsonString` collides
`EscapeJsonString` exists in `JsonWriter.h`. Prefix local helpers: `UebpEscapeJsonString`.

---

## SCS (Simple Construction Script)

### `USCS_Node::AddChildNode` does NOT set `ParentComponentOrVariableName`
Tree parent is tracked only via `ChildNodes` (no parent-pointer member). Inspector must derive `Parent`/`bIsRoot` from the SCS tree walk.

### "Transient compile class" detection
Transient compile classes have `SKEL_`, `REINST_`, or `TRASH_` name patterns — NOT the `CLASS_Transient` flag. Example: `UInputComponent` IS `CLASS_Transient` but is NOT a transient compile class and IS NOT BP-spawnable. `PawnNoiseEmitterComponent` IS spawnable. Use name pattern check.

---

## Pin System

### `UBlueprintGraphPinLibrary` members are NOT exported for C++ callers
These are script-only. Use the schema API directly:
```cpp
// Read pin default:
FString Default = Pin->GetDefaultAsString();

// Write pin default:
Schema->TrySetDefaultValue(*Pin, Value, false);
if (!Schema->IsPinDefaultValid(Pin, Value, ...).IsEmpty()) {
    Schema->ResetPinToAutogeneratedDefaultValue(Pin);
}

// Connect pins:
Graph->GetSchema()->TryCreateConnection(PinA, PinB);
```

### New-style container pins
`TArray<float>` → `PinCategory="real"` / `PinSubCategory="float"`. Container resolver uses `UBlueprintEditorLibrary::GetArrayType`.

### Locale note for float strings
Turkish locale (tr-TR) uses comma as decimal separator. Always use `FString::SanitizeFloat` / `Atof` (dot decimal) for round-trips. Verified in Module 11.

---

## Transaction System

### `FScopedTransaction::Cancel()` does NOT roll back
Cancel only drops the undo record. Actual rollback requires `GEditor->UndoTransaction()` in a loop.

### Compile/reinstancing pops empty transactions
UE 5.8 compile/reinstancing creates a transaction with no recorded changes → `UTransBuffer::End()` POPS it from the undo buffer. Strict top-context checks fail. Use a bounded undo-until-fingerprint loop (≤16 undos).

---

## `DuplicateAsset` in UE 5.8 — CRITICAL

`UEditorAssetSubsystem::DuplicateAsset` **regenerates all node/graph/component/variable GUIDs** AND **drops package metadata tags** (ownership manifest is lost). Consequences:

1. Exact full-fingerprint restore verification is impossible — use GUID-normalized content fingerprint
2. Node array order is unstable across snapshots — sort by `(identity_kind, identity_name, x, y)` before ordinal assignment
3. Ownership manifest references stale GUIDs after restore — call `RecommitOwnership`

---

## `-ExecCmds` Reliability

`-ExecCmds` console handlers **occasionally never fire at boot** even when the `Cmd:` echo appears in the log (~1 in 4 boots). No "Unknown command" error, no handler output. **Confirmed 3+ times.**

For deterministic self-tests, use a **command-line PARAM + deferred FTSTicker**:
```cpp
// In StartupModule:
if (FParse::Param(FCommandLine::Get(), TEXT("RunMyTest")))
{
    FTSTicker::GetCoreTicker().AddTicker(FTickerDelegate::CreateLambda(
        [](float DeltaTime) -> bool {
            static int32 Attempt = 0;
            // Ticker lambdas can't capture locals — use static
            RunMyTest();
            return false; // run once
        }
    ), 5.0f); // delay 5s for editor to fully load
}
```

Note: Ticker lambdas can't capture local variables (C3493 on implicit capture). Use `static` variables.

---

## Compile Behavior

### BeginPlay does not fire in transient worlds
`AActor::FinishSpawning` skips BeginPlay for `bIsEditorPreviewActor`, and manual `DispatchBeginPlay` on preview-world actors doesn't run the K2 ubergraph chain (even for engine-default event graphs). **Use CDO/ProcessEvent for runtime proof**, not transient-world spawns.

### Dirty packages block further operations
Force-killing the editor with dirty packages causes the "Restore Packages" dialog on next boot (blocks startup). Clear `Saved/Autosaves/` or answer the dialog (TAB+ENTER works since Slate dialogs have no UIA buttons).

---

## PowerShell Test Script Notes

| Issue | Workaround |
|---|---|
| `A + B, C` → binary comma binds tighter than `+` | Always parenthesize: `($a + 'b')` |
| `-replace` fails silently on patterns with `()` | Use `.Replace()` or line-based editing |
| MCP SSE responses escape inner JSON (`\"key\":\"value\"`) | Strip `\` before regex matching |
| `$rows += ...` inside a function mutates local copy | Use `$script:rows` |
| Function named `Rv` collides with `rv` alias (Remove-Variable) | Use `Get-` prefix for variable-inspection functions |
| `[0-9a-f:]+` with colon inside class fails silently | Use `(sha1:[0-9a-f]+)` or `(blake3:[0-9a-f]+)` |
| JSON duplicate keys — LAST value wins | Put common params first, overrides last |
| `ReceiveBeginPlay` contains `BeginPlay` substring | Regex count checks on event names are misleading |

---

## See Also

- [[Architecture]] — how these gotchas influenced the plugin design
- [[Transaction and Recovery]] — FScopedTransaction, DuplicateAsset details
- Full source: [`memory-bank/gotchas_export.md`](https://github.com/ThePecerowski/UEBPCracker/blob/main/memory-bank/gotchas_export.md)
