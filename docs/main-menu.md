# Main menu — how it is built and how to add or remove a button

Date: 2026-12-08
Status: **static RE complete; the main-menu + ModLoader screen recipe is
exercised in game (2026-12-08).**
Binary: `RK.exe` SHA-256 `C6176FD251B6BEC63101C3D7856835D35F0EE6FE01B8BA28087A9EAC84EBE41F`
(image base `0x400000`; all addresses are VA).

This is the modder-facing map of the Rising Kingdoms front-end main menu:
what file defines it, which C++ methods lay it out and animate it, how a
button click reaches a handler, and the safe ways to add or remove a button.

Companion docs: `SDK/docs/net/ui-invoke.md` (UI object model, event router,
`Notify` path) and `SDK/docs/net/ui-direct-invoke.md` (driving buttons by id).

---

## 0. TL;DR

* Layout and button list: `DATA/INTERFACE/MENU/MAINMENU.INI`
  (pak path `menuini/mainmenu.ini`), merged with
  `DATA/INTERFACE/MENU/TEMPLATE.INI` (pak path `menuini/template.ini`).
* Screen class: `CVXUIMainMenu`, vtable **`0x7D9950`**, object size `0x1BC`.
  Constructed by `sub_6628A0`; created at startup by `App_RunFrontEnd`
  (`0x727B60`) after `App_CreateMenuFrame` (`0x727A70`) builds the front-end
  frame (`dword_903B0C`).
* A button exists only if its section name is listed in **`[MainMenu Objects]`**.
  Each section is built by its `Type` (or `Template`) through the control
  factory; `ImgButton300` → `Type = ImageButton` → loader `0x651C20`.
* Button clicks arrive in **`CVXUIMainMenu::OnEvent`** (`0x6631A0`, vtable slot
  20) as `UIEvent { type = 0x12345604, pControl, id }`. The method switches on
  the control **Id**; the id → action table is in §5.
* Adding a custom button with a custom action needs a DLL hook on `0x6631A0`
  (data alone can only trigger an existing id's action). Removing a button is
  data-only **if it is hidden, not deleted**: every id in the visible page
  range must still exist or the next page animation dereferences NULL and
  crashes (§7).
* IDs `0x1000..0x1019` are special: `OnInit` snapshots their rects at
  `screen+0x68`, and the page animations read that array. Animated buttons
  must stay inside that block. Id `0x1018` is unused; `0x1019` is SwordShadow.
* A custom list screen can reuse `CVXUIMultiplayerLobby` (vtable `0x7DA618`)
  with the stock `List` control (`0x7DFA18`) and a custom INI. The front-end
  calls that lobby's tick `0x66F280` **directly every frame**; every second it
  runs `sub_670320`, which clears the list via `DeleteRange` (`0x6D3330`).
  Hook the tick and skip it for the custom screen, or the rows disappear
  about a second after `OnInit` fills them. Full recipe: §11.

Database-name warning: the label DB calls `0x6631A0` `UI_HandleLANMenu`
(from `SDK/addresses.h`). That is wrong for this class. The vtable
(`0x7D9950`, slot 20) and the fact that the function switches on
`MAINMENU.INI` ids make it `CVXUIMainMenu::OnEvent`. `LoadMenuIni`
(`0x662A80`, slot 34) was already correctly named in the DB.

---

## 1. Files

| file | pak mount | role |
|---|---|---|
| `DATA/INTERFACE/MENU/MAINMENU.INI` | `menuini/mainmenu.ini` | root dialog `[MainMenu]`, `[MainMenu Objects]` child list, one section per control |
| `DATA/INTERFACE/MENU/TEMPLATE.INI` | `menuini/template.ini` | shared templates (`StdDlg`, `ImgButton300`, `StaticText`, …) and `%ButtonNRect%` macros |
| `DATA/INTERFACE/MENU/MENUBACK.INI` | `menuini/menuback.ini` | front-end frame background, loaded by `App_CreateMenuFrame` |
| `DATA/INTERFACE/MENU/MAINMENU_MULTIPLAYERDEMO.INI` | `menuini/mainmenu_multiplayerdemo.ini` | alternate menu chosen by `byte_9141F7 != 0` (demo build); not analyzed here |

`TestGame` has the paks unpacked, so edits to `TestGame\DATA\INTERFACE\MENU\*.INI`
are live. The VFS mount points are in `TestGame\config.ini` (`[mount]` section).

`MAINMENU.INI` structure (verified in the file):

```ini
[MainMenu]                  ; dialog: Template = %TmplIni%, StdDlg, full-screen 1024x768
Template = %TmplIni%, StdDlg
Style = TRANSPARENT
RectWH = 0, 0, 1024, 768

[MainMenu Objects]          ; creation list: every control name, one per line
Sword
SwordShadow
...
SinglePlayer
MultiPlayer
...
Quit

[SinglePlayer]
Template = %TmplIni%, ImgButton300
RectWH = %Button1Rect%
Text = [[21760303]]Single player[[]]
Id = 0x1001
```

The section names are arbitrary; the **Ids** are what the C++ code uses.
`RectWH` is in the 1024x768 design space (frame coordinates).

---

## 2. How the INI becomes live controls

Verified chain, all static:

```
App_RunFrontEnd (0x727B60)
  App_CreateMenuFrame (0x727A70)          ; frame from menuback.ini, dword_903B0C
  new(0x1BC) + sub_6628A0                 ; CVXUIMainMenu ctor
  UI_FindDialogByName (0x653720)          ; register / page-carry
  loop until frame+112 != -1              ; 0 = quit, 1 = start game
```

`CVXUIMainMenu::LoadMenuIni` (`0x662A80`, vtable slot 34 / offset `0x88`)
selects the file and calls the generic loader `sub_6DB910` (slot 33):

```
sub_6DB910(this, "menuini/mainmenu.ini", ...)   ; parse INI tree
  -> vtable slot 32 (0x6DBAE0) -> sub_6D6650
     -> builds "<DialogName> Objects" (here "[MainMenu Objects]")
        -> sub_6D65B0 walks the object-name lines
           -> sub_6D6510 reads each section's "Type"
              -> factory record match (case-insensitive)
                 -> type loader, e.g. ImageButton -> 0x651C20 -> 0x6D8090
```

Consequences:

* A section that is **not listed** in `[MainMenu Objects]` is never created.
* A listed name with **no section** / no `Type` cannot be built.
* `Template = %TmplIni%, X` merges template section `[X]` from `TEMPLATE.INI`;
  `Type` may come from the template (`ImgButton300` → `ImageButton`,
  `StaticText` → `TextW`, …).
* The control factory registry is an array table at **`0x80A0A0`**:
  16-byte records `{name_ptr, loader, vtable_setup, style_table}`, terminated
  by a null name. Names are the concatenated strings starting `0x7D7108`.
  Relevant menu types:

| Type | loader | factory/setup | notes |
|---|---|---|---|
| `Dialog` | `0x6D6AE0` | — | nested dialogs |
| `Control` | `0x6D6870` | — | base control |
| `ImageButton` | `0x651C20` → `0x6D8090` | `0x6D8030` | all menu buttons |
| `Button` | `0x651CC0` → `0x6D6C70` | — | sword/sheath/caption images |
| `TextW` | `0x651B80` | `0x6D9740` | static text |
| `EditW` | `0x651B80` | `0x6D9740` | edit box |
| `RLEImage` | `0x653210` | — | sword/sheath shadows |
| `BlendBmp` | `0x64B1C0` → `0x64B3D0` | — | credits image |
| `VXMenuBack` | `0x6522F0` | — | background art |
| `Background` | `0x6D8BB0` | — | |
| `Frame` | `0x6D8990` | — | |

Control fields set by the factory/loader that matter here
(see `ui-invoke.md` for the full header):

| offset | meaning |
|---|---|
| `+0x0C` | parent window |
| `+0x18` / `+0x1C` | next / prev sibling |
| `+0x20` | first child |
| `+0x34` | **Id** (getter = vtable slot 7) |
| `+0x38` | TargetId (dialog that receives the event) |

Style strings map through a per-type style table (`0x809C78` = common table):
`TRANSPARENT`=`0x1`, `HIDDEN`=`0x2`, `SETCURSOR`=`0x4`,
`FORCECURSOR`=`0x8`, `COLORUPDATE`=`0x10`, `COLORAWARE`=`0x20`,
`INACTIVE`=`0x100`, `DISABLED`=`0x200`, `TABSTOP`=`0x400`, plus type-specific
bits. The INI loader (`sub_6D6700`) reads `Style` through `sub_6D62B0` /
`sub_6D6160`; `!STYLE` clears a bit. `HIDDEN` works data-wise.

---

## 3. CVXUIMainMenu — methods and slots

Vtable `0x7D9950` (dumped from the IDB). It has 35 slots (0–34); slots
20–25 and 34 are the class-specific overrides, the rest are
`UIDialog`/`CMPMenuDialog` base methods. The *animation* vtables are separate
objects laid out immediately after it (see below).

| VA | slot (byte) | canonical name (proposed unless noted) | DB name | evidence |
|---|---|---|---|---|
| `0x6628A0` | ctor | `CVXUIMainMenu::CVXUIMainMenu` | `sub_6628A0` | writes vtable `0x7D9950`, sets fields |
| `0x6629A0` | dtor | `CVXUIMainMenu::~CVXUIMainMenu` | `sub_6629A0` | restores base vtables, frees credits scroller |
| `0x6631A0` | 20 (`0x50`) | **`CVXUIMainMenu::OnEvent`** | `UI_HandleLANMenu` (wrong alias) | vtable entry `0x7D99A0`; switches on `MAINMENU.INI` ids |
| `0x6643D0` | 21 (`0x54`) | `CVXUIMainMenu::OnInput` (mouse/key, ESC = back) | `sub_6643D0` | filters `0x201`/`0x8201`, `VK_ESCAPE`; calls `0x6DBC70` base |
| `0x6644A0` | 22 (`0x58`) | `CVXUIMainMenu::ForwardToCreditsScroller` | `sub_6644A0` | forwards to credits object `+0x188` vtable slot 4 |
| `0x662AB0` | 25 (`0x64`) | **`CVXUIMainMenu::OnInit`** | `sub_662AB0` | base slot 25 is `CUIDialog::OnInit` (`0x7D90C0+0x64`); sets version/profile/positions, posts first page |
| `0x662A80` | 34 (`0x88`) | **`CVXUIMainMenu::LoadMenuIni`** | named | returns `menuini/mainmenu.ini` |

Animation-object vtables (not screen slots — they start at the dword after
slot 34):

| vtable | slot | member | evidence |
|---|---|---|---|
| `0x7D99DC` | 0 | `0x665580` deleting-destructor thunk → `SwordAnim::OnFinish` `0x6655A0` | `0x7D9950 + 35*4` |
| `0x7D99DC` | 1 | `0x6544C0` `UIAnim::Update` | |
| `0x7D99DC` | 2 | `0x665630` `SwordAnim::OnActionPoint` | posts `0x1C348FA1` |
| `0x7D99E8` | 0 | `0x6652E0` deleting-destructor thunk → `ButtonAnim::OnFinish` `0x665300` | `0x7D99DC + 3*4` |
| `0x7D99E8` | 1 | `0x6544C0` `UIAnim::Update` | |
| `0x7D99E8` | 2 | `nullsub_1` | |

Helper methods called from `OnEvent` / `OnInit` (not in the vtable):

| VA | canonical name | role |
|---|---|---|
| `0x6644C0` | `CVXUIMainMenu::BeginPage(lastId, screen, firstId)` | sets page range at `+0x170..+0x178`, marks range INACTIVE, rebuilds sword animations |
| `0x664670` | `CVXUIMainMenu::HidePage(screen)` | reverses the range and posts `0x1C348FAB` (hide next button step) |
| `0x6646B0` | `CVXUIMainMenu::SetRangeFlags(screen, clearMask, setMask)` | for every id in first..last: `SetFlags((old & ~clearMask) \| setMask)` — **no NULL check**; callers use it to set/clear `INACTIVE` (`0x100`) |
| `0x664760` | `CVXUIMainMenu::SelectRace(screen, raceId, force, refresh)` | toggles the three race buttons, sets `+0x184`, refreshes campaign preview |
| `0x664C50` | `CVXUIMainMenu::RefreshProfileName(screen)` | writes controls `0x1040`/`0x1041` — **no NULL check** |
| `0x664E00` | `CVXUIMainMenu::PlayClickSound()` | `GamePlay/OnButtonClick` |
| `0x664F40` | `CVXUIMainMenu::GetPageEvent(screen)` | maps the page range to `0x1C348F3D..0x1C348F41` (or -1) |
| `0x664FC0` | `CVXUIMainMenu::WaitCreditsBlend(screen)` | starts the blend-out, posts `0x1C348F6F` after `BlendToMainTime+100` |
| `0x6650B0` | `CVXUIMainMenu::StartCreditsImage(screen)` | starts the `0x1060` blend at page entry |
| `0x6650E0` | `CVXUIMainMenu::StartAdventure(screen)` | loads `adventures/<raceName>` and exits the front end |
| `0x665210` | `CVXUIMainMenu::ShowProfileName(screen, show)` | show/hide `0x1040`/`0x1041` |
| `0x6652A0` | `CVXUIMainMenu::CreateButtonAnim(control, from, to, screen, endFlag, …)` | button show/hide animation, vtable `0x7D99E8` |
| `0x665300` | `ButtonAnim::OnFinish` | on last button: posts `0x1C348F6F`, or `0x1C348FC9` on the race page |
| `0x665380` | `SwordAnim::SwordAnim(...)` | vtable `0x7D99DC`; plays `SwordOpen`/`SwordClose` |
| `0x6655A0` | `SwordAnim::OnFinish` | clears `+0x168/+0x16C`, **delivers pending page event `+0x17C`** |
| `0x654020` | `UIAnim::Init` | shared animation geometry/speed setup |
| `0x6544C0` | `UIAnim::Update` | shared per-tick update |
| `0x6D02B0` | `UIControl::Notify` (slot 27) | engine click queue path (see `ui-invoke.md`) |
| `0x6CEC70` | `CUIButton::OnEvent` | hit-test → `Notify(0x12345604, id)` |

### Object fields used by the menu logic (screen = `CVXUIMainMenu*`)

| offset | type | meaning |
|---|---|---|
| `+0x64` | byte | child-dialog/modal flag: when set, `OnEvent` forwards everything to `CMPMenuDialog::OnEvent` (`0x6DBEE0`) |
| `+0x68` | 8-byte[26] | saved rects (x, y as int16 pairs) for ids `0x1000..0x1019`; filled by `OnInit` |
| `+0x168` | ptr | sword open-animation object |
| `+0x16C` | ptr | sword-shadow animation object |
| `+0x170` | dword | current page **first** button id |
| `+0x174` | dword | animation cursor id |
| `+0x178` | dword | current page **last** button id |
| `+0x17C` | dword | **pending page event** (`0x1C348Fxx`), `-1` = none; delivered by `SwordAnim::OnFinish` |
| `+0x180` | dword | initial page event, set to `0x1C348F3D` by the ctor; `OnInit` posts it; carried across a re-entered menu by `0x653720` |
| `+0x184` | dword | selected race button id (default `0x1013` = Human) |
| `+0x188` | ptr | credits text scroller object (`sub_661A70`) |
| `+0x194` | byte | credits image blending in progress |
| `+0x19C` | `std::string` | credits blend image path |
| `+0x1B8` | ptr | secondary vtable (`off_7B7CD4`) |

---

## 4. Page transition state machine

Every page switch is a queue-driven animation, not a simple show/hide:

1. Click on a button with id in the current page range → `OnEvent` sets
   **`screen+0x17C`** to the target page event and calls `HidePage`
   (`0x664670`) or posts `0x1C348F97` (which does the same).
2. `HidePage` reverses the range (`first ↔ last`), sets the cursor to the old
   last id, marks the range INACTIVE (`0x6646B0`, flag `0x100`) and posts
   `0x1C348FAB` for the first button.
3. `0x1C348FAB` steps the cursor down one id per `GamePlay/ButtonAppearInterval`
   ms, animating each button out (`0x6652A0`). When the cursor passes the end,
   it creates the **sword close animation** (`0x665380`, `SwordClose`), which
   moves the sword and its shadow down by `GamePlay/SwordTravelDist`.
4. The sword animation finishes → `SwordAnim::OnFinish` (`0x6655A0`) posts
   `screen+0x17C` (the pending page event) to the screen.
5. The page event case calls `BeginPage(newLast, screen, newFirst)`
   (`0x6644C0`): stores the new range, marks it INACTIVE, recreates the sword
   open animation. `SwordAnim::OnActionPoint` (`0x665630`) posts
   `0x1C348FA1`.
6. `0x1C348FA1` steps the cursor up one id per interval, moving each button in
   from its saved rect. The **last** button's `endFlag` makes
   `ButtonAnim::OnFinish` (`0x665300`) post `0x1C348F6F` (normal pages) or
   `0x1C348FC9` (race page); `0x1C348F6F` clears the `INACTIVE` bit on the
   whole range (`sub_6646B0(screen, 0x100 → 0)`), re-enabling the buttons.

`OnInit` (`0x662AB0`) ends with
`PostUIEvent(0, 0, screen, screen, *(screen+0x180), 0)`, so the first page is
entered by this same machine.

Timing/music keys read from the game config object `dword_91430C`
(`GamePlay` section; defaults are in the config system, not necessarily in the
loose `config.ini`): `ButtonActionDist`, `ButtonSpeed`,
`ButtonAccelerationTime`, `ButtonAppearInterval`, `SwordActionDist`,
`SwordSpeed`, `SwordAccelerationTime`, `SwordTravelDist`, `OnButtonClick`,
`SwordOpen`, `SwordClose`, `PregameUIMusic`, `CreditsMusic`,
`OnlineBattleMusic`, `IsThisADemoVersion`, `IsThisAPressReleaseVersion`.
Credits keys: `Credits/BlendImages`, `ImageBlendingFPS`,
`BlendToMainTime`, `ImageBlendTime`, `Campaign<N>`.

### Page events

| event | meaning |
|---|---|
| `0x1C348F3D` | main page: `0x1001..0x1007` |
| `0x1C348F3E` | single-player page: `0x1008..0x100E` |
| `0x1C348F3F` | multiplayer page: `0x100F..0x1011` |
| `0x1C348F40` | campaign race page: `0x1013..0x1017` |
| `0x1C348F41` | credits page: `0x1012..0x1012` |
| `0x1C348F42` | leave credits → back to `0x1C348F3D` |
| `0x1C348F6F` | page finished appearing: clears `INACTIVE` on the range; also credits blend done |
| `0x1C348F79` | profile chosen for **Custom Game** (AI slot difficulty: `ai-difficulty.md`) → game-setup screen `sub_666170` (vtable `0x7D9C90`, loads `menuini/MPGameMenu.ini`) |
| `0x1C348F83` | profile chosen for **Multiplayer** → `CVXUIMultiplayerLobby` `sub_66EEC0` |
| `0x1C348F8D` | refresh profile name (Change Player) |
| `0x1C348F97` | start page hide animation |
| `0x1C348FA1` | show-next-button timer step |
| `0x1C348FAB` | hide-next-button timer step |
| `0x1C348FB5` | open **Online Battle** login screen (GameSpy, vtable `0x7D90C0`) `sub_65EDD0` |
| `0x1C348FBF` | leave Start-New-Campaign → back to single-player page |
| `0x1C348FC9` | race page finished appearing → refresh preview |
| `0x1C348FD3` | profile chosen for **Start New Campaign** |
| `0x12345604` | button click (`UIEvent.nType`) |
| `0x19C4DA7E` | 1-second update-availability poll that sets the hidden News button state |

`GetPageEvent` (`0x664F40`) only recognizes the five base ranges above
(first/last id 0x1001, 0x1008, 0x100F, 0x1013, or cursor/last 0x1012).
A custom page must extend this function or ESC/page-carry breaks.

---

## 5. Button id map (click → action)

From the `case 0x12345604` switch in `OnEvent` (`0x6631A0`). Every id is the
`Id` in `MAINMENU.INI`.

| Id | INI object | Page | Action in the stock handler |
|---|---|---|---|
| `0x1000` | Sword | main (art) | no case; purely the animated sword |
| `0x1001` | SinglePlayer | main | pending `0x1C348F3E`, hide page |
| `0x1002` | MultiPlayer | main | port error dialog if `byte_80E5E6 == 0`; demo page if `byte_80E601 != 0`; else profile dialog `0x677230(&profile, 0x1C348F83)` |
| `0x1003` | Editor | main | load `Editor/LastMap` (fallback `packs/scn/4x4`), set editor mode, exit front end (`0x6537D0`) |
| `0x1004` | Options | main | open Options dialog `sub_673220(1)` → `CGameOptionsDialog` |
| `0x1005` | Credits | main | pending `0x1C348F41`, play `CreditsMusic` |
| `0x1006` | News | main | if `./update.xml` exists, open update dialog `sub_67F7F0`; otherwise nothing |
| `0x1007` | Quit | main | `frame+112 = 0` → `App_RunFrontEnd` returns, game exits |
| `0x1008` | ContinueCampaign | single | copy the profile's save name into the pending-scene global (`sub_726C20` sets `byte_9141D2`), `frame+112 = 1` → start game |
| `0x1009` | Tutorial | single | load `byte_8E51D0` scene, game mode, exit front end |
| `0x100A` | StartNewCampaign | single | check profile, profile dialog `0x677230(&profile, 0x1C348FD3)` |
| `0x100B` | CustomGame | single | profile dialog `0x677230(&profile, 0x1C348F79)` |
| `0x100C` | LoadGame | single | `sub_688F10(2,1)` → `CLoadGameDialog`; set `screen+0x64` modal flag |
| `0x100D` | ChangePlayer | single | post `0x1C348F8D` → `RefreshProfileName`, then set/clear `DISABLED` (`0x200`) on `0x1008` (Continue Campaign) depending on whether the profile has a save |
| `0x100E` | Cancel | single | pending `0x1C348F3D`, post `0x1C348F97` (hide page) |
| `0x100F` | CustomGameMulti | multi | profile dialog `0x677230(&profile, 0x1C348F83)` |
| `0x1010` | OnlineBattle | multi | post `0x1C348FB5` → create Online Battle login screen (GameSpy, `0x65EDD0`) |
| `0x1011` | CancelMulti | multi | pending `0x1C348F3D`, post `0x1C348F97` |
| `0x1012` | CancelCredits | credits | destroy scroller, pending `0x1C348F3D`, post `0x1C348F97` |
| `0x1013` | Human | race | `SelectRace(0x1013, …)` |
| `0x1014` | Forester | race | `SelectRace(0x1014, …)` |
| `0x1015` | Darkling | race | `SelectRace(0x1015, …)` |
| `0x1016` | StartCampaign | race | `StartAdventure` → load `adventures/<raceName>` |
| `0x1017` | CancelStartNewCampaign | race | post `0x1C348FBF` → back to single-player page |
| other | — | — | default → base `CMPMenuDialog::OnEvent` (`0x6DBEE0`) |

Non-button ids used by the same screen (do not reuse them):

| Id | object |
|---|---|
| `0x1019` | SwordShadow (animated with the sword) |
| `0x1020`, `0x1021` | copyright text |
| `0x1030`, `0x1031` | version text (`OnInit` writes these) |
| `0x1040`, `0x1041` | profile name + shadow (`OnInit` writes, **no NULL check**) |
| `0x1050` | credits text window |
| `0x1051` | hidden input field for the credits easter egg |
| `0x1060` | credits blend image (`OnInit`/credits use) |
| `0x1070` | campaign description text |
| `0x2011`, `0x2017` | frame help/status fields used by `OnInit` |

---

## 6. How to ADD a button

### 6a. Data-only: another visible button that triggers an existing action

Works without touching the binary, because the UI factory creates any control
listed in `[MainMenu Objects]`, and the engine's click path
(`CUIButton::OnEvent` → `Notify` → screen `OnEvent`) is generic.

1. Add a section to `MAINMENU.INI` (copy an existing button):

```ini
[MyButton]
Template = %TmplIni%, ImgButton300
RectWH = 764, 500, 247, 38        ; absolute menu coords (or a %ButtonNRect%)
Text = [[21795568]]Credits[[]]    ; label (locale token or plain text)
Id = 0x2000                       ; unique, not used by another control
```

2. Add the name `MyButton` to `[MainMenu Objects]` (order controls creation;
   put it with the other buttons so it is built after the background art).

3. The click reaches the stock handler with id `0x2000`, which has no case and
   is ignored. To make it do something:
   * rename it to an **existing** id whose action you want (e.g. `0x1005` =
     Credits, `0x1003` = Editor). Two controls with the same id both dispatch
     to that case, but `FindControlByID` returns only one of them (newest
     child first, because the child list is push-front), so only that one
     participates in the page animation. Put the duplicate after the original
     in `[MainMenu Objects]` if the original must keep animating; the
     duplicate then stays at its own `RectWH`.
   * or write a DLL hook (6b) for `0x2000`.

Constraint: use an id **outside** `0x1000..0x1019` (see §7). `0x2000` is safe;
avoid `0x10080..0x100FF` and ids whose `id & 0xFF0000` is `0x20000` or
`0x30000`, which the base dialog handler treats as commands.

### 6b. Data + DLL: new button with a custom action

Same INI changes as 6a with a fresh id (`0x2000`), plus a hook:

1. Find the live screen: `frame = *(void**)0x903B0C` (non-NULL only while the
   front end is up); walk `frame+0x20` → `+0x18` siblings and match
   `*(void**)screen == 0x7D9950`, or use the frame's name-keyed lookup with
   `"CVXUIMainMenu"` (`off_80A400`, via `0x653720`'s second half).
2. Hook `CVXUIMainMenu::OnEvent` (`0x6631A0`) or replace vtable slot 20
   (`0x7D9950 + 0x50 = 0x7D99A0`). The vtable is static, so one patch covers
   every screen instance; the screen object is recreated each time the front
   end starts.
3. In the hook, handle `event->nType == 0x12345604` and
   `event->nParam1 == 0x2000` (also `event->pControl->GetID()`, slot 7, is the
   same id). Run the action on the game thread, then return; otherwise call
   the original.
4. A new button outside every page range stays visible on all pages (page
   switches only touch range members). Hide/show it yourself on the page
   events (`0x1C348F3D..0x1C348F42`) if it should be main-page-only.

`UIEvent` (24 bytes as read by the handler): `+0x0C pControl`,
`+0x10 type` (`0x12345604` = click), `+0x14 id`.

### 6c. Native-animated button on an existing page

Only possible by **reusing an id already inside that page's contiguous range**
(the range is hard-coded in the `BeginPage` calls). Practical options:

* Repurpose the hidden `News` button (`0x1006`, already in the main-page range
  `0x1001..0x1007`): give it a visible `RectWH` and new `Text`, then hook the
  click for `0x1006` if the stock update-dialog action is not wanted. It keeps
  the sword/page animation because the id and position snapshot already exist.
* Add at the end of a page and patch the range constants in `OnEvent`
  (`0x1C348F3D`, `0x1C348F3E`, `0x1C348F3F`, `0x1C348F40` cases), staying
  inside `0x1000..0x1019`.
* Anything else requires renumbering the page block and patching every range
  constant plus `GetPageEvent` (`0x664F40`) and `OnInput` (`0x6643D0`).

Adding an in-range control shifts nothing by itself; the animation reads the
**saved rect array** at `screen+0x68` that `OnInit` fills for
`0x1000..0x1019`. Outside that range the appear math indexes past the array
and uses a wrong position (not a crash).

---

## 7. How to REMOVE a button

### 7a. Recommended: hide it, keep the control

Data-only and safe. Stock does exactly this for `News` (`0x1006`) and
`OnlineBattle` (`0x1010`). This recipe is implemented and verified in game by
`Tools\RK_ModLoader` (the hidden News slot becomes the visible
**ModLoader** button; its click is hooked on `0x6631A0`).

```ini
[News]
RectWH = -200, -200, -200, -200   ; off-screen; still created, still animates
```

or, equivalently at the style level:

```ini
Style = HIDDEN
```

Keep the section and its line in `[MainMenu Objects]`. The control must still
exist because the page animation calls `SetRangeFlags` (`0x6646B0`) for every
id in the current range and **dereferences the result of
`FindControlByID` without a NULL check**. A missing in-range id crashes on the
next click/page change. `HIDDEN` is style bit `0x2`; the page animation only
touches the `INACTIVE` bit (`0x100`), so the hidden state survives animation.
Off-screen removes the control from mouse hit-testing; it may still be
reachable by keyboard focus, so add `HIDDEN` (and `DISABLED` if needed) when
that matters — stock News relies on off-screen only.

This is the only data-only way to remove a **middle** button of a page.

### 7b. True removal at a page edge (needs a code patch)

If the button is the first or last id of a page range you may delete its
section + `[MainMenu Objects]` line **and** shrink the range in the matching
`OnEvent` page case (`BeginPage` arguments). E.g. remove `Quit` from the main
page: drop `0x1007` and change `BeginPage(0x1007, …)` to
`BeginPage(0x1006, …)` at the `0x1C348F3D` case. Also check `GetPageEvent`
(`first == 0x1001` still matches) and `OnInput`'s ESC path. Do not remove a
middle id: the range is contiguous by design.

### Constraints that make deletion dangerous

* Page ranges (`BeginPage` calls in `OnEvent`):
  * main `0x1001..0x1007`
  * single `0x1008..0x100E`
  * multiplayer `0x100F..0x1011`
  * race `0x1013..0x1017`
  * credits `0x1012..0x1012`
* `SetRangeFlags` (`0x6646B0`) has no NULL check; `BeginPage` calls it on
  every page entry and `HidePage` calls it on every click.
* `OnInit` also writes non-button controls. It dereferences `0x1050`
  (credits text window) without a NULL check, and `RefreshProfileName`
  (`0x664C50`) dereferences `0x1040`/`0x1041` without one. `0x1030/0x1031`
  (version), `0x1060` (credits image) and `0x1070` (campaign text) are
  null-checked but should be kept.
* The sword/button animations depend on `0x1000` (Sword) and `0x1019`
  (SwordShadow) being present; do not remove them from the Objects list.

---

## 8. Other common edits

* **Move a button**: change `RectWH` (or the `[Params]` macros
  `ButtonXStart`, `ButtonYStart`, `ButtonSpacing` in `TEMPLATE.INI`). `OnInit`
  snapshots the new rect for ids `0x1000..0x1019`, so the animation follows.
* **Rename a button**: change `Text`. The stock values are locale tokens
  `[[id]]text[[]]`; plain text is passed to the same loader (not verified
  in-game).
* **Reorder buttons**: reorder the lines in `[MainMenu Objects]`. This changes
  creation/sibling order, not ids, so handlers and page ranges are unaffected.
* **Sword/sheath art**: sections `[Sword]` (`0x1000`),
  `[SwordShadow]` (`0x1019`), `[Sheath]`, `[SheathShadow]`; these are the
  animated props, not menu entries.
* **New page/submenu**: copy the single-player pattern: new page event case
  in `OnEvent`, a `BeginPage` call with a contiguous id block inside
  `0x1000..0x1019` (or a full renumber), entries in `GetPageEvent` and
  `OnInput`, and a button that sets `screen+0x17C` to the new event.

---

## 9. Verification status and how to test

Static evidence, plus one live check of the recommended removal/reuse recipe:
`Tools\RK_ModLoader` (combined d3d8 proxy + built-in UI) repurposes the hidden
News button (`0x1006`) as a visible **ModLoader** entry and verifies the
main-page animation, click dispatch and Quit still work
(`Tools\RK_ModLoader\docs\report.md`).
The same mod now implements the in-game ModLoader screen by reusing
`CVXUIMultiplayerLobby` and the MP `List`/`VScroll`; its report also documents
the stock lobby tick (`0x66F280`) that clears that list every second unless
skipped. The rest is static:

* vtable `0x7D9950` dumped from the IDB; ctor `0x6628A0` writes it.
* `OnEvent` decompiled (`work/decomp/funcs/0066/006631A0_sub_6631A0.c`); all
  case values match `MAINMENU.INI`.
* Helper bodies decompiled: `0x6644C0`, `0x664670`, `0x6646B0`, `0x664760`,
  `0x664C50`, `0x664F40`, `0x6652A0`, `0x665300`, `0x665380`, `0x6655A0`,
  `0x665630`, `0x662AB0`, `0x662A80`, `0x6628A0`.
* INI/factory chain decompiled: `0x6DB910`, `0x6DBAE0`, `0x6D6650`,
  `0x6D65B0`, `0x6D6510`, `0x6D6700`, `0x651C20`, `0x6D8090`.
* `TestGame` has the INIs as loose files, so a test needs no pak rebuild.

In-game test plan (not run for this doc):

1. Back up `TestGame\DATA\INTERFACE\MENU\MAINMENU.INI`.
2. Add a `0x2000` button as in §6a, run `TestGame\RK.exe`.
3. Dump the live UI tree (`Tools\NetDebug\rk_ui.ps1 -Dump` from the LAN rig)
   and confirm the control name/id appears under the main menu.
4. Click it: stock handler ignores `0x2000`, proving the control exists and
   dispatches. Then hide `0x1006` off-screen (§7a) and confirm the main page
   still animates and `Quit` works (proves the keep-the-control rule).
5. Only then add the DLL hook (§6b).

Known-untested points: plain-text `Text` values; whether `HIDDEN` alone blocks
hit-testing (off-screen is proven by stock); the demo INI
(`MAINMENU_MULTIPLAYERDEMO.INI`) id mapping, which is not the same as the
normal menu and was not traced.

---

## 10. Evidence index

| claim | evidence |
|---|---|
| vtable + slot 20 | `ida:0x7D9950`, entry `0x7D99A0 = 0x6631A0` |
| OnEvent control switch | `Decompilation/work/decomp/funcs/0066/006631A0_sub_6631A0.c` |
| click → Notify path | `SDK/docs/net/ui-invoke.md` §5.2 (`0x6CEC70`, `0x6D02B0`) |
| load chain | IDA decompile `0x6DB910`, `0x6DBAE0`, `0x6D6650`, `0x6D65B0`, `0x6D6510` |
| factory registry | IDA dwords at `0x80A0A0` (records), strings at `0x7D7108` |
| style bits | style table `0x809C78` (`TRANSPARENT=1`, `HIDDEN=2`, `INACTIVE=0x100`, …) |
| page fields | ctor `0x6628A0`, `OnInit` `0x662AB0`, `BeginPage` `0x6644C0` |
| pending event delivery | `SwordAnim::OnFinish` `0x6655A0` reads `screen+0x17C` |
| main-menu ini strings/class | `0x7D9924` (`menuini/mainmenu.ini`), `0x7D9C34` (`CVXUIMainMenu`) |
| screen creation | `App_RunFrontEnd` `0x727B60`, call to ctor at `0x727C68` |
| lobby screen object | `sub_66EEC0`, vtable `0x7DA618`, size `0x1194` |
| lobby tick clear | `App_RunFrontEnd` call at `0x727CE7` -> `sub_66F280` -> `sub_670320` -> `DeleteRange` `0x6D3330` |
| lobby list control | vtable `0x7DFA18`; add `0x6D31B0`, clear `0x6D3330`, select `0x6D2F90`, is-selected `0x6D3110` |
| ModLoader implementation | `Tools\RK_ModLoader\docs\report.md` (combined proxy + UI) |
| button art frame | `button.bmp` 688x45 = 4x172x45 (`ImgButton200`) |
| list activate (double-click) | list OnEvent event type `16` -> toggle |
| ModLoader toggle/restart | `Tools\RK_ModLoader\docs\report.md` |
| pak-only install | loose `MAINMENU.INI` override; `P1` test with `data.pak` unchanged |
| in-place pak patch | raw entry at `1,959,549` / `6,345`; same-size overwrite proven on a copy |
| ModLoader live menu | `Tools\RK_ModLoader\docs\combined_menu.png`, `combined_after_restart.png` |

---

## 11. Reusing the multiplayer lobby for a custom list (ModLoader)

This is the pattern used by `Tools\RK_ModLoader` to put an in-game mod
list behind the main-menu button. It reuses the stock multiplayer lobby class
and the game-list `List` control instead of creating a new C++ screen.

### 11.1 Screen object

| | |
|---|---|
| class | `CVXUIMultiplayerLobby` |
| vtable | `0x7DA618` (OnEvent slot 20 = `0x66FC60`) |
| object size | `0x1194` |
| ctor | `sub_66EEC0(this, 1)` |
| activate | `sub_653720(frame, screen)` (posts the frame event `0x3544FF00`) |
| frame global | `dword_903B0C` |

The frame's OnEvent (`0x653940`) handles `0x3544FF00`: it destroys the
previous active screen, stores the new one, and calls `sub_653850`, which
invokes vtable slot 34 (`LoadMenuIni`) then slot 25 (`OnInit`), sets the
screen rect and registers it with the UI manager. The lobby's
`LoadMenuIni` (`0x66EFE0`) is a small wrapper around `sub_6DB910`; detour it
to load `menuini/modloader.ini` instead of `mpmenu.ini`.

### 11.2 The list clear that bites custom screens

`App_RunFrontEnd` (`0x727B60`) looks up the active screen by class name
`"CVXUIMultiplayerLobby"` (string `off_80A61C`) and calls **`sub_66F280`**
with the lobby in **ebx** every frame (call at `0x727CE7`). That tick is
frame-driven, not an event, so an OnEvent detour cannot suppress it.

Every 1000 ms `sub_66F280` calls `sub_670320` (the server-browser update).
`sub_670320` calls the list's `DeleteRange` at `0x6703C4`; a DeleteRange hook
sees the return address `0x6703CA`. The effect: a custom list filled in
`OnInit` is wiped about one second later.

The ModLoader fix is a naked detour on `0x66F280`: if `ebx == our screen`,
return immediately; otherwise jump to the original trampoline. The stock
lobby is unaffected.

### 11.3 The List control

The multiplayer game list and the ModLoader list are the stock `List`
(`TextListWithSelect` template):

| | |
|---|---|
| vtable | `0x7DFA18` |
| factory | `0x6D90C0` (`Type = List`) |
| item count | `list + 0x5C` (dword) |
| item array | `list + 0x98` (20 bytes per item) |
| font / bold font | `list + 0xAC` / `list + 0xB0` |
| AddItem | vtable slot 38, `0x6D31B0` (text, icon, a4, a5, index, update) |
| DeleteRange | vtable slot 39, `0x6D3330` (start, count, update) |
| SelectItem | vtable slot 34, `0x6D2F90` (index, select, notify, scroll) |
| IsSelected | vtable slot 35, `0x6D3110` (index) |

Item field `+0` is the text pointer (narrow `char*`); the list stores the
pointer, so the strings must outlive the list. The stock scroll widgets
(`List.VScroll`, `ScrollUp2`, `ScrollDown2`, `ScrollBack`) link through
`ScrollID`/`TargetId` in the INI exactly as in `MPMENU.INI`.

### 11.4 Custom INI caveat

`MODLOADER.INI` copies the MP screen structure but uses **numeric** `RectWH`
values for the list/info panels. The macro engine resolves
`left()/top()/width()/height()` on object names (e.g.
`#left(ListBackFrame)+36#`), not on parameter names; deriving a rect from
`#left(ListFrameRect)#` gives the control a zero-size rect and it never draws.
Parameter substitution (`RectWH = %ListRect%`) is fine.

### 11.5 Init, events and close

* `OnInit` (`0x66F010`): call `sub_6DBB00` (show/layout), then find the List by
  id, clear/insert rows and select the first. Keep the row buffers alive.
* `OnEvent` (`0x66FC60`): handle Close (`0x1005`), Reload (`0x1004`),
  Enable/Disable (`0x1008`), Restart (`0x1009`), selection (`14`) and list
  activate (`16`, double-click); swallow the stock refresh tick
  (`0x1A000005`).
* Close: create a new `CVXUIMainMenu` (`new 0x1BC`, ctor `0x6628A0(1, obj)`)
  and `sub_653720(frame, menu)`; the frame destroys the old lobby when it
  activates the new menu.
* Ids used by the ModLoader screen: list `0x1006`, details `0x1007`,
  Reload `0x1004`, Close `0x1005`, Enable/Disable `0x1008`, Restart `0x1009`.

### 11.6 Mod state source

Scan `Mods\*.ini`; use the first `Enabled=` key in any section. If there is no
such key, fall back to whether `<ini base>.dll` is listed in
`rk_instance.ini` (`Mod=`/`Mod2=`/`Mods=`). Rows are `[ON]/[OFF] name`; the
details pane shows the config section/value, loader state and full path.

### 11.7 Enable/disable and restart

* Toggling rewrites the first `Enabled=` key in the mod's INI in place
  (comments preserved); if there is no such key, it is added to the first
  section. It also adds/removes `Mods\<name>.dll` in `rk_instance.ini`
  (`Mods=` is preferred; the legacy `Mod`/`Mod2` values are folded in when
  `Mods=` is created). The ModLoader's own row is refused; enabling requires
  `<name>.dll`.
* Input: a double-click sends the list activate event (`16`); the
  Enable/Disable button (`0x1008`) does the same. Both call the toggle.
* Restart (`0x1009`): spawn a hidden
  `cmd.exe /c ping -n 6 127.0.0.1 >nul & start "" /d "<dir>" "<RK.exe>"`
  helper, then set `frame+112 = 0` (the Quit path). The old process exits
  normally; the new one reads the edited configs and loader list.
* Button art: `button.bmp` is 688x45 = four 172x45 frames; an
  `ImgButton200` rect must be **172 px wide** or the rounded ends are clipped.
* Installing on a pak-only game: loose files override `.pak` entries. When
  there is no loose `MAINMENU.INI`, the installer drops a patched loose
  `DATA/INTERFACE/MENU/MAINMENU.INI`; the pak is not modified and the user
  edits nothing. Verified on the pak-only `P1` instance (ModLoader button and
  menu from the loose overlay; `P1/Packs/data.pak` timestamp unchanged).
* In-place pak patching is also possible for raw same-size entries:
  `Packs/data.pak` stores `MAINMENU.INI` at offset `1,959,549`, size `6,345`;
  a 6,325-byte patched file padded with a 20-byte INI comment overwrites the
  entry without touching the table or later offsets (proven on a copy).
  The installer does not use it; the loose override is safer.

Live evidence: `Tools\RK_ModLoader\docs\report.md`, `combined_menu.png`,
`combined_after_restart.png`, `rk_loader.log`, `rk_modloader.log`. The UI is
compiled into the combined `d3d8.dll`; final combined SHA-256
`04BE97D2DBF9861F28E93573C8537C9F445429F1B2A6606A4775745C758C28C1`.
