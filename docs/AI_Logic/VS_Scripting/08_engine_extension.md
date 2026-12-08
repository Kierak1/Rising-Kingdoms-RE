# Extending the VS Engine with Native Functions

How to add a new native (`C`/`C++`) function that `.vs` scripts can call.
Companion to `../script_vm.md`; this file corrects its calling-convention and
type-id claims where the binary disagrees.

**Status key:** **V** = verified in `RK.exe` / decompiled code with VA or
`file:line`. **I** = inferred (ABI reconstruction, build/timing advice).
All addresses assume image base `0x400000`; decomp paths are relative to
`D:\Dev\RK\Decompilation\`.

## 1. What a binding is

Every script-visible function name lives in a VM table of 174-byte entries:

| Entry field | Meaning | Evidence |
|---|---|---|
| `+128` (`uint16`) | argument count | `decomp/work/decomp/funcs/0061/0061BB80_sub_61BB80.c:40` |
| `+130` (`uint16[16]`) | argument type ids | copy loop `.../0061/0061BB80_sub_61BB80.c:44-54` |
| `+162` (`uint16`) | return type id | `.../0061/0061BB80_sub_61BB80.c:39` |
| `+164` (`uint16`) | dispatch id for special opcodes | `.../0061/0061BE70_sub_61BE70.c:43` |
| `+166` (`uint8`) | special-opcode flag | `.../0061/0061BE70_sub_61BE70.c:42` |
| `+167` (`uint32`) | internal binding token / name hash (role inferred) | `.../0061/0061BB80_sub_61BB80.c:55` |
| table size | 4096 entries max | asm check `.../0061/0061BB80_sub_61BB80.asm:2` (`cmp word ptr [esi+4004h],1000h`) |
| name length | < 128 chars | `.../0061/0061BB80_sub_61BB80.c:25` |
| argument count | <= 16 (`0x10`) | `.../0061/0061BB80_sub_61BB80.c:28` |

The 128-char name limit applies to all registrars; the 16-argument cap is
enforced by `0x61BB80`/`0x61BE70` and by the 16-slot signature table used by
`0x61BCF0`. Registration returns `NULL` on success or an engine error string
(`off_80A850` / `off_80A874` / `off_80A85C`).

## 2. Registration APIs

The three function registrars (`0x61BB80`, `0x61BCF0`, `0x61BE70`) take the VM
context in **ESI** and the remaining arguments on the stack (cdecl, caller
cleans). `script_vm.md:11-17` describes this as `__thiscall` with the VM in
ECX; the binary does not match that description.

| VA | Purpose | C-level shape (after adding ESI) | Example |
|---|---|---|---|
| `0x61BB80` | register a native function | `char* Reg(vm, Fn fn, const char* name, int retType, int argc, ...uint16 argTypes)` | `.../004C/004C2570_sub_4C2570.c:28-33` (`WRand`, 2..7 args) |
| `0x61BCF0` | register with a signature string | `char* RegTyped(vm, Fn fn, const char* name, const char* sig)` | `.../004C/004C2570_sub_4C2570.c:26-27` (`rand`, `"int, int max"`) |
| `0x61BE70` | register a compiler-special opcode | `char* RegOp(vm, OpFn fn, const char* name, int id, int retType, int argc, ...uint16 argTypes)` | `.../0061/0061A220_sub_61A220.c:94` (`Sleep`) |
| `0x61B5F0` | register a value type | `void RegType(name, id, size, fn1..fn5)` (handler roles not confirmed) | `.../0059/00593FB0_sub_593FB0.c:25-124` (`Obj`, `ObjList`, ...) |
| `0x61C030` | register a named constant | `void RegConst(vm, name /*ESI*/, int value)` | `PlayerIndexNeutral = 15` at `.../0059/00593FB0_sub_593FB0.asm:338-341` |

`0x61BCF0` parses the signature immediately with `0x611BF0`; the grammar is the
same first-line grammar used by `.vs` files (`void`, `int`, `bool`, `str`,
`point`, `Obj`, `Gaika`, `OUT`, `*`). `0x61BB80` is **variadic**: after `argc`,
the caller must push exactly `argc` `uint16` type ids, argument 0 first in
memory (last pushed). The decompiler hides those pushes; the asm does not
(compare `WRand` 2-arg: `push 1; push 1; push 2; push 1; push name; push fn` at
`.../004C/004C2570_sub_4C2570.asm:103-109`).

**Do not use `0x61BE70` for a new ordinary function.** It sets the special flag
and stores a dispatch id; its handler receives the bytecode/instruction frame,
not the value stack. `Sleep` (`0x6161F0`) and `Army::CallAIHelper` (`0x42B430`)
read inline operands and manipulate the scheduler/refcounts. Adding one safely
requires matching how the compiler emits those inline operands, which is not
documented here.

### Init sites (where the engine calls these)

| VA | Module / table | Count |
|---|---|---|
| `0x61A220` | VM core: types, operators, `Sleep`, `KillScript`, string/point ops | 252 data refs |
| `0x4C2570` | world script command table (`ADDR_WorldScriptTable`) | 72 calls |
| `0x593FB0` | `Obj::` / `Unit::` / `Building::` / `Hero::` / `Item::` | 274 calls |
| `0x428510` | AI helpers (`AIRunScript`, `AIGetConst`, `ailog`, `AIStartBuildlist`) | 20 calls |
| `0x42E4A0` | `Army::` methods | many |
| `0x4223A0`, `0x444460`, `0x4D3EA0`, `0x5AEB80`, `0x61A220` | further namespaces | from `query.py callers 0x61BB80` |

The VM pointer is the global used as the first argument of every registrar; the
loader and compiler use the same pointer (`dword_81D5B0` at
`.../0042/00426680_sub_426680.c:34`, `.../0042/00425FD0_sub_425FD0.c:218`,
`.../0061/0061EAB0_sub_61EAB0.c:18`).

## 3. Type ids

Verified from the type registrations; this corrects `script_vm.md:22-29`.

| Id | Type | Size | Id | Type | Size |
|---:|---|---:|---:|---|---:|
| 0 | `void` | 0 | 23 | `ObjList` | 16 |
| 1 | `int` | 4 | 24 | `Hero` | 8 |
| 3 | `float` | 8 | 30 | `Item` | 8 |
| 6 | `point` | 8 | 32 | `Query` | 12 |
| 7 | `bool` | 1 | 33 | `PlaceFeedback` | 8 |
| 8 | `rect` | 16 | 34 | `NamedObj` | 12 |
| 10 | `pstr` | 256 | 46 | `Flying` | 8 |
| 11 | `str` | 8 | 47 | `ParticleSystem` | 8 |
| 12 | `IntArray` | 8 | 48 | `Army` | 8 |
| 13 | `StrArray` | 8 | 49 | `Gaika` | 8 |
| 14 | `StrMap` | 8 | | | |
| 20 | `Obj` | 8 | | | |
| 21 | `Unit` | 8 | | | |
| 22 | `Building` | 8 | | | |

Add `0x100` to an id to mark an output/reference slot (`point::x` getter is
registered as `257 = 1 | 0x100`). Sources: scalar/array table
`.../0061/0061A220_sub_61A220.c:8-70`; object table
`.../0059/00593FB0_sub_593FB0.c:25-124`; `Gaika`/`Army`
`.../0042/00428510_sub_428510.c:3-4`.

The C++ class hierarchy behind the handles (BaseObj -> Army/Gaika/Hero/Unit/...)
is mapped in `../vs_oop_api.md:5,390,408,444,462,514,621,655`; the VM type ids
above are what registration uses.

## 4. Handler ABI (normal functions)

A normal handler is:

```c
// Pseudo-signature, verified from every 0x61BB80/0x61BCF0 handler.
int __cdecl Handler(int** sp);   // sp points at the VM value stack pointer
```

- `*sp` is the current top of stack. Pop arguments in reverse declaration order
  by decrementing `*sp`.
- Results are pushed by writing `*(*sp)++ = value;`.
- Return codes: `0` = continue, `1` = yield/reschedule this script, `2` = kill
  the script instance.
- Stack slots are type-specific: `int` 4 bytes; `bool` 1 byte; `point` 8;
  `Obj`/`Unit`/`Building`/`Hero`/`Army`/`Gaika` handles 8; `ObjList` 16;
  `str` a 4-byte pointer on x86. The "size" column in the type table is the VM
  storage size, not always the stack slot size.
- There is no runtime type checking of arguments. The compiler checks the call
  against the registered count and stored type ids; the handler must pop
  exactly what it was registered to receive.

### Verified examples

| Function | VA | Behavior |
|---|---|---|
| int `+` | `0x6167F0` | pops rhs, lhs; pushes sum; returns 0 (`decomp/work/decomp/funcs/0061/006167F0_sub_6167F0.c:1-13`) |
| `WRand` (2 args) | `0x4BE270` | pops two ints, pushes chosen index; returns 0 (`.../004B/004BE270_sub_4BE270.c:12-37`) |
| `Obj::Damage` | `0x588130` | pops bool/tag, int damage, 8-byte Obj handle; calls `TakeDamage`; returns 0 (`.../0058/00588130_sub_588130.c`) |
| `Sleep` | `0x6161F0` | **special opcode**: reads inline operand, stores wake time, returns 1 (`.../0061/006161F0_sub_6161F0.c:1-16`) |
| `KillScript` | `0x511A30` | returns 2 (`.../0051/00511A30_sub_511A30.c:1-4`) |
| `invalid_obj` | `0x6160B0` | pushes the canonical invalid 8-byte object handle; returns 0 (`.../0061/006160B0_sub_6160B0.c:1-10`) |

`Obj::Damage` shows the handle layout: the two dwords are looked up in the
object registry (`&dword_895128 + (uint16)handle[0]`, then `+ handle[1]`) to get
the C++ object pointer. Do not hand-roll this unless you are copying an existing
handler; there is no exported "resolve handle" API with a stable name in this
SDK yet. **I**

### Example registration call

```c
// 0x4C2570, world table. Decompiler view (hides the trailing type ids):
sub_61BB80(a1: sub_4BE270, a2: "WRand", a3: 1, a4: 2);  // int WRand(a,b)
// Actual stack arguments: fn, "WRand", ret=1, argc=2, type[0]=1, type[1]=1.
```
(`decomp/work/decomp/funcs/004C/004C2570_sub_4C2570.c:28`;
asm `.../004C/004C2570_sub_4C2570.asm:103-109`)

Overloads are separate registrations with the same name and a different
argument count or type list: `WRand` has 2..7 args
(`.../004C/004C2570_sub_4C2570.c:28-33`), `Obj::Heal` has 1 and 2 payload args
(`.../0059/00593FB0_sub_593FB0.c:261-262`), and `debug` is registered four times
with different return types (`.../004C/004C2570_sub_4C2570.c:71-74`). The compiler
picks the match; duplicate identical signatures are not useful.

## 5. Adding a new function: procedure

1. **Pick a name.** Use a namespace that cannot collide with the engine, e.g.
   `Mod::Foo` for a method-style name or `Mod_Foo` for a global. Method-style
   names (`Class::Method`) are a naming convention; the receiver is simply
   argument 1 (`Army::IsValid` = ret 7, argc 1 at
   `.../0042/0042E4A0_sub_42E4A0.c:16`).
2. **Write the handler** against the ABI in section 4. Keep it to int/str/bool/
   point at first; object handles need the registry lookup pattern.
3. **Register before scripts compile.** The AI loader compiles every `.vs` in
   `data/ai/` and the profile directory at startup
   (`.../0042/00426680_sub_426680.c:65-95`, `.../0042/00425FD0_sub_425FD0.c:217-230`).
   A function registered after that is an unknown identifier to the compiler.
   Hook one of the init routines in section 2 (or run from a DLL at the same
   point) and call `0x61BB80` with the same VM pointer. This timing requirement
   is **I** but follows directly from the compile-at-load path.
4. **Pass the VM in ESI.** In C/C++ use a naked trampoline or inline asm,
   because `0x61BB80` is not a normal `__cdecl`/`__fastcall` function. See the
   skeleton below.
5. **Match count and types exactly.** `retType` must be a type id; `argc` counts
   all values including the receiver for `Class::Method` names. A mismatch is
   not caught by the registrar; it becomes a wrong pop in the handler.
6. **Test from a `.vs`.** Put a script in `DATA/AI/` (or a profile directory)
   with a valid first-line signature, call the function, and gate the test on a
   value: `if (Mod_Clamp(0, 10, 15) == 10) pr("ok");`. Compile failures are
   logged as `Error compiling script %s`
   (`.../0059/00591EC0_sub_591EC0.c:43-50`).
7. **Record it.** Add the handler and registration VAs to
   `ReverseEngineering/SDK/addresses.h` (next to
   `ADDR_WorldScriptTable` at `SDK/addresses.h:107`), name the handler in IDA
   with the `int __cdecl(int** sp)` prototype and a comment containing the
   script signature, then refresh the graph:
   `graphify update D:\Dev\RK\ReverseEngineering --force`.
8. **Update this SDK.** Add a row to the examples table and, if the function is
   generally useful, to `script_vm.md` / the observed API reference. Do not
   edit generated data files by hand.

## 6. Minimal skeleton (pseudo-code, not a compiled patch)

```c
// Intended for MSVC x86. Pseudo-code: names and helper macros are illustrative.
// Script signature: "int, int value, int lo, int hi"  -> ret 1, argc 3.

static int __cdecl Script_Mod_Clamp(int** sp)
{
    int hi = *--(*sp);          // last declared argument
    int lo = *--(*sp);
    int v  = *--(*sp);
    if (v < lo) v = lo;
    if (v > hi) v = hi;
    *(*sp)++ = v;               // push int result
    return 0;                   // 0 = continue; 1 = yield; 2 = kill
}

// VM in ESI; cdecl stack args: fn, name, retType, argc, type[0..argc-1].
// 0x61BB80 returns NULL on success, an error string on failure.
static const char s_ModClamp[] = "Mod_Clamp";

__declspec(naked) static void Register_Mod(void* vm)
{
    __asm {
        push ebp
        mov  ebp, esp
        push esi
        mov  esi, [ebp + 8]          // vm
        push 1                       // type[2] = int (arg 2)
        push 1                       // type[1] = int (arg 1)
        push 1                       // type[0] = int (arg 0)
        push 3                       // argc
        push 1                       // ret: int
        push offset s_ModClamp
        push offset Script_Mod_Clamp
        mov  eax, 0x61BB80
        call eax
        add  esp, 28                 // cdecl: 4 fixed + 3 type args = 7 dwords
        pop  esi
        pop  ebp
        ret
    }
}
```

Notes on the skeleton:

- The registrar is cdecl (`retn` with no operand at
  `.../0061/0061BB80_sub_61BB80.asm`), so the caller cleans `4 + argc` dwords;
  here `(4 + 3) * 4 = 28`.
- Type ids are pushed in reverse argument order (last argument first); the
  entry copies them from the stack in memory order arg0..argN.
- `push esi` protects the caller's ESI; the registrar uses ESI as the VM.
- The string must outlive the call (static/global, not a stack buffer).
- `0x61BCF0` is only a convenience alternative: it parses a static signature
  string, e.g. `"int, int value, int lo, int hi"`, into the same table.
- For a method-style name, register as `"Mod::Clamp"` and count the receiver in
  `argc`; scripts then write `obj.Clamp(lo, hi)`.

## 7. Limits, risks, unverified points

| Topic | Limit / risk |
|---|---|
| Capacity | 4096 script functions; 127-char name; 16 args (`0x61BB80`) |
| ABI | VM in ESI, cdecl stack args. Wrong convention corrupts the stack immediately |
| Argument mismatch | No runtime check; handler pops the wrong types/values and can crash |
| Type ids | Wrong `retType` or argument type ids break compile-time type checks; the handler still receives whatever the caller passed |
| Special opcodes | `0x61BE70` handlers read inline operands from compiled code; do not imitate without the compiler contract |
| Compile timing | Registration must precede `.vs` compilation (startup loader); late registration is an unknown symbol |
| Overloads | Same name can be registered repeatedly; the compiler resolves by count/types. Ambiguous signatures should be avoided |
| Object handles | 8-byte, registry-validated; layout is verified for `Obj::Damage` but there is no stable named resolve helper in this SDK |
| Save/load | Whether new native state is serialized is not verified; assume it is not and recompute in script |
| Multiplayer | Client/server execution split for AI scripts is not verified; a client without the DLL cannot compile scripts that call the function |
| Determinism | Native code using `rand`, time, or unordered containers can desync a replay; use engine RNG/time APIs |
| Testing | `pr`/`ailog` output and the console error log are the practical diagnostics; there is no debugger integration for the VM |

Unverified: exact handling of `bool`/`str` tags on the value stack for every
type; the meaning of the `+164` dispatch id for special opcodes; whether the
registrar can be called outside the main thread; and whether a mod-loaded DLL
can reliably obtain the VM pointer before `CGlobalAIData::Init`. Confirm those
in IDA or with a minimal test DLL before shipping a native extension.
