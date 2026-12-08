# Method verify scripts (`<method verify="...">`)

Status: verified from `RK.exe` (image base `0x400000`), 2026-11-11.
This note covers how a `<method>` verifier is loaded, when it is called, and why
`return false` does not always block the command.

## Definition and loading

- Parsed by `CXMLClassDef_ParseNode` (`0x569A40`). The `verify` attribute is stored
  in the 112-byte `MethodDefinition`: `sig +0x00`, `vs +0x1C`, `verify +0x38`,
  `onfinish +0x54`.
- Compiled at class load by `sub_56FC60` (`0x56FC60`). The `verify` file is compiled
  through `sub_621160` / `sub_621280`.
- On compile/open failure the loader logs
  `Error compiling script verifier: <path>` and continues **without** adding a
  verify entry, so the method later runs unverified.
- Each class keeps two signature-keyed maps: methods at `class+0x94`/`+0x98`,
  verifiers at `class+0xA0`/`+0xA4`. The loader merges parent methods and verifiers
  into the child when the child does not define the same signature.
- The **first** `<method>` entry for a signature wins. Adding a second
  `<method sig="attack">` later in the same class does not replace the stored
  script.

## Runtime path

- Command resolver: `sub_4DF8A0` (`0x4DF8A0`).
  - execute path: `sub_5712C0` (`0x5712C0`)
  - availability/dry-run path: `sub_571570` (`0x571570`)

`sub_5712C0` return values:

| value | meaning |
|---|---|
| `0` | verify passed (or no verify) -> execute this class's method |
| `1` | verify returned false |
| `2` | this class has no method for the signature |
| `3` | verify script execution error |

The caller only treats `0` as success. Any nonzero value means "try the next
candidate"; after the candidates are exhausted it moves to the parent class with
`class = *(class + 0x90)` at `0x4DFCC0`. The parent walk stops only for a class
carrying `nodefcmdinherit` (`class+0x1F4`).

Consequence: **`return false` in a derived class verifier is not a hard block.**
It only makes the engine skip that class's implementation and fall back to the
parent's implementation of the same method. The command still executes.

## Dispatch types

`<method verify>` is consulted only for method-dispatch commands:

- `execute method`
- `execute method with no offset`
- `enqueue method`

`run script` commands are selected directly: the resolver checks
`[cmd+0x110] == 4` and skips `sub_5712C0`. Their `verifier_script` /
`selecttarget_verifyscript` fields are separate command-level checks.

## Worked example: Forest Sprite

- `DATA/CLASSES/FORESTER_SPIRIT.SC.XML:3` defines its own `attack`
  (`forester_spirit_attack.vs`) with no `verify`.
- `DATA/CLASSES/MILITARY.SC.XML:1` is empty; its parent is `Unit`.
- `DATA/CLASSES/UNIT.SC.XML:9` defines `attack` with
  `unit_attack_verify.vs`, and `:18` defines `follow` with
  `unit_follow_verify.vs`.

A verify added only to the Sprite's own `attack` returns false, then the resolver
falls back through `Military` to `Unit` and runs `unit_attack.vs` -- the base
attack, not the Sprite's. The same happens for a `follow` method added to the
Sprite class: the fallback runs `unit_follow.vs`.

## Making a verifier a hard block

1. Gate the **base class** method (the last fallback) and filter by class inside
   the verifier:

   ```vs
   // bool, Obj this, Obj other
   if (this.class == "Forester_Spirit")
       return false;
   // ...original verifier logic...
   ```

2. Or override the method in the derived class with a **no-op** `vs`. A method
   that executes successfully is not skipped, so the resolver never falls back.
3. Or gate every class in the chain that defines the method.

## Related gotchas

- The verifier must return a real `bool`. A runtime script error returns `3`,
  which also falls through to the parent and looks like "verify ignored".
- A verifier that reaches the end without returning a value leaves the result as
  the initial `true`, i.e. allowed.
- Verify scripts are compiled at class load; restart the game after editing them.
