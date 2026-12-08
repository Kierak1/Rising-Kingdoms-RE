# docs/script_vm.md — SC.XML Script Virtual Machine

> **Corrections:** the registration ABI and several type ids below are
> superseded by `AI_Logic/VS_Scripting/08_engine_extension.md` (registrars take
> the VM in ESI, not ECX; `20=Obj`, `23=ObjList`). Use that file for new native
> bindings.

## Overview
Rising Kingdoms uses a custom XML-based scripting language (`SC.XML` and other XML files) to drive game logic, spell effects, AI behaviors, and UI events. These scripts call native C++ functions that are registered into the VM's namespace at game startup.

## Registration Process
Script bindings are registered via the global function at `0x61BB80` (`RegisterScriptFunction`). The game registers over 1,100 script functions across 30+ initialization subroutines (e.g., `0x593FB0` for the `Obj::` module, `0x4223A0` for AI, etc.).

### `RegisterScriptFunction` Signature
```cpp
void __thiscall RegisterScriptFunction(
    void* vm_context,   // ECX
    void* func_ptr,     // The native C++ handler function
    const char* name,   // Script function name (e.g., "Obj::Damage")
    int return_type,    // Integer ID defining the return type
    int arg_count       // Number of arguments the function expects
);
```

### Return Type IDs
The VM uses integer IDs to represent script types:
- `0` : `void` (no return)
- `1` : `int` (integers)
- `6` : `Point3` / `Position` (X, Y, Z vector)
- `7` : `bool` (boolean)
- `11` : `string` (text)
- `20` : `ObjList` (Array of handles)
- `21` : `Unit` (Handle to a CVXUnit)
- `22` : `Building` (Handle to a CVXBuilding)

## Handler Implementation
Native handler functions follow a standard `__cdecl` signature:
```cpp
int __cdecl ScriptHandler(char** stack_ptr);
```
Arguments are popped from the script stack right-to-left. For example, `Obj::Damage(target, attacker, amount)` pops the damage amount first, then the attacker handle, and finally the target handle.

Example (`Obj::Damage` handler at `0x588130`):
```cpp
int __cdecl Handle_Obj_Damage(char** stack) {
    int damage = PopInt(stack);
    CVXScriptObj* attacker = PopHandle(stack);
    CVXScriptObj* target = PopHandle(stack);
    
    // Calls target->TakeDamage(damage, attacker)
    return target->vtable[47](damage, attacker); 
}
```

## Extracting the Full Command List
Since there are over 1,100 bindings, we have identified the primary registration subroutines. A modder can hook these routines or statically extract the cross-references to `0x61BB80` to dump a complete reference manual of every script command available in the game engine.

**Known Namespaces:**
- `Obj::` (Base entities)
- `Unit::` (Units)
- `Building::` (Buildings)
- `Hero::` (Heroes)
- `Army::` (AI Armies)
- `Cmd::` (Command queueing)
- `Env::` (Environment)
- `UI::` (User Interface)
