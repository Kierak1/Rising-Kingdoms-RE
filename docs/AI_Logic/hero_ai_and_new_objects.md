# AI heroes and unfamiliar objects

Status: verified from `RK.exe` (image base `0x400000`), 2026-11-11. The
missing-property crash is from decompiling the AI init path; it has not been
reproduced live.

## Per-hero AI start path

- AI player init: `sub_426D20` (`0x426D20`) -> `sub_425820` (`0x425820`).
- `sub_425820` runs `opening_script.vs`, then collects the AI player's objects and
  filters `CSSHero` through type descriptor `off_809B70` (`0x809B70` ->
  `"CSSHero..."`). For each hero it calls `sub_4255D0` (`0x4255D0`).
- `sub_636D20` (`0x636D20`) also starts/stops the per-hero AI when the hero's
  owner changes; `sub_636EE0` (`0x636EE0`) stops it on death/removal.
- `sub_4255D0` -> `sub_425770` (`0x425770`) reads the class string
  `hero_ai_special_script` via `sub_56D190` (`0x56D190`).
- `sub_4259A0` (`0x4259A0`) resolves `data/ai/profiles/<profile>/<script>` first,
  then `data/ai/<script>`; `sub_620190` runs the compiled script.

## The crash: missing `hero_ai_special_script`

`sub_56D190` returns `0` when the class has no `hero_ai_special_script` and does
**not** write the output `std::string`. `sub_425770` still constructs its result
string from that uninitialized stack slot. The AI then uses the garbage as a
script path and crashes during AI init, or when the hero is assigned to an AI
player.

Every stock hero the AI can own defines it:

- `DATA/CLASSES/HUMAN_BATTLEANGEL.SC.XML:79` -> `hero.bangel.vs`
- `DATA/CLASSES/DARKLING_AXEMASTER.SC.XML:87` -> `hero.axemaster.vs`
- `DATA/CLASSES/FORESTER_FAIRY.SC.XML:84` -> `hero.fairy.vs`

The `CSSHero` classes without it (`Darkling_Empath`, `Human_WindRider`,
`Forester_Sharpshooter`) are outside the AI hero pools. `DATA/AI/BASE.GLORY.VS:71`
sets `nHeroes = 3` for Foresters, so the fourth entry (Sharpshooter) is never
trained.

## Minimum fix for a new hero

In the concrete hero class:

```xml
<static_str hero_ai_special_script="hero.yourhero.vs"/>
```

The file goes in `DATA/AI/` (resolved as `data/ai/hero.yourhero.vs`) and must
accept `(int nPlayer, Obj This)`:

```vs
// void, int nPlayer, Obj This

Hero this;
this = This.AsHero;
if (!this.IsValid)
    return;

Sleep(1000);
while (1)
{
    Sleep(AIGetConst(nPlayer, "HeroResponseTime"));
    if (!.IsValid)
        return;

    // hero-specific logic; empty is fine
}
```

`DATA/AI/HERO.SPECIALS.DEFAULT.VS` is a usable template. The class must also use
`cpp_class="CSSHero"` and a hero-compatible `parent` (normally `Hero`), or
`AsHero` will not recognize it and the AI will ignore it.

If the AI should **train** the hero, also add it to the `aHeroes` /
`aHeroesBuildList` arrays in `DATA/AI/BASE.GLORY.VS` (Darkling `:33`, Human `:51`,
Forester `:71`), increment `nHeroes`, and provide the matching `train_...` build
list and command.

## How the AI sees new objects

The AI does not discover classes by name. It works through:

| mechanism | effect |
|---|---|
| armies / gaikas | strategy commands armies; `ai_cant_be_in_army="1"` keeps an object out |
| `AIValue` | computed from stats; used for army strength, retreat and target choice |
| `override_ai_value` | replace the computed value when it is wrong |
| `independent_value` | neutral object value; default `-1` (`UNIT.SC.XML:91`) means the AI ignores it |
| `ai_ignore` | ignore a neutral/critter object entirely |
| `ai_*` flags | micro behaviour: `ai_melee_protection`, `ai_hyper_protective`, `ai_concentrate_group`, `ai_draw_back_if_disabled`, `ai_shaman`, `ai_monk`, `ai_spirit_healer`, `ai_soul_collector`, `ai_splash_attack`, `ai_prefer_as_concentrate_target` |
| runtime flags | e.g. `SetRevealer(true)` makes a unit count as a revealer for `FilterRevealers` |
| hardcoded class filters | e.g. `ARMY.STRATEGY.VS:409` rangers, `AIH_HEAL.VS:109` monks, `BASE.RESOURCES.VS:489` workers, `BASE.GUARD.VS:146` dark mages |
| build lists / commands | `.bl` files in `DATA/AI/BUILD LISTS/` plus the train/build command; the AI cannot produce an object that has no build list |

Defaults for the `ai_*` properties live in `DATA/CLASSES/OBJECT.SC.XML:52-66`, so
a new unit inherits safe zero values; a new class name simply will not match any
of the hardcoded role filters until it is added there (or it inherits a
recognized class).
