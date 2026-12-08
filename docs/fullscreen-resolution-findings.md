# Fullscreen / resolution mod findings

Date: 2026-12-06
Status: **research stopped; 1080p native path proven, full UI art/font scaling incomplete.**

This records the engine facts learned while building `Tools\RK_Borderless` so the
next fullscreen/resolution attempt does not re-derive them. The builder's live
evidence is in `Tools\RK_Borderless\docs\report.md`,
`Tools\RK_Borderless\docs\PLAN.md`, and
`Tools\RK_Borderless\docs\evidence\optionA_1080p_first\`.

## What was proven

- Borderless `WS_POPUP` at 1920x1080, centered on a 2560x1440 desktop; desktop
  mode stays unchanged.
- D3D8 windowed backbuffer 1920x1080; `Present` is 1:1 (no whole-frame
  stretch).
- In-game world renders natively at 1920x1080.
- The Options resolution combo can be extended by adding `Res3/4/5` to
  `DATA/VXCONST.INI`; it is populated by `Options_BuildResolutionList`.
- `Options_SelectResolution` stores the selected index in the options struct
  at `+36`; the combo is **editor-only**, not the game window.
- Game window size comes from `config.ini [system] WindowX/Y`, applied by
  `App_ApplyWindowSize` -> `App_SetScreenBounds`.
- A runtime hook of `UI_ParseRectProperty` can scale the final local UI rects
  from the 1024x768 design to the target resolution.
- UI bitmap art is drawn at native size (`UI_BlitBitmapNative`,
  `CUIButton_Draw`), and fonts are native; rect scaling alone leaves small
  buttons/text.
- HUD quads are D3D geometry built by `HUD_LoadFrameQuads`; `destN` can be
  scaled, `srcN` must not.
- Minimap surfaces are blitted at native size by `CZoomMap_Draw`; a larger
  rect does not enlarge the content.
- `Present` is called with `NULL,NULL`; D3D8 windowed Present stretches the
  backbuffer to the client. A 60 FPS cap can be applied in `Present`.
- Do **not** globally hook `GetClientRect`: `SysWOW64\d3d8.dll` imports it,
  and the detour affects the Present path.
- `sub_67C6B0` case `0x1004` is the **SaveGame** dialog, not the resolution
  combo. The real combo-change path is `sub_672E70` event `0x1A000004`
  (control `4100`) -> `sub_674280`.

## Function map

| EA | Proposed / current name | Role | Evidence |
|---|---|---|---|
| `0x006D6090` | `UI_ParseRectProperty` | Read `Rect`/`RectWH` and return four local screen coordinates. | `work/decomp/funcs/006D/006D6090_sub_6D6090.c:1-7`; builder report §3; recon. |
| `0x006D6700` | `UI_ComputeControlRect` | Read the rect, add the parent origin, call SetRect. | `006D6700_sub_6D6700.c:35-57`; builder report §3; recon. |
| `0x006D5FD0` | `UI_ParseRectValues` | Parse four integer rect values. | `006D5FD0_sub_6D5FD0.c:1-19`; called by `UI_ParseRectProperty`. |
| `0x006D5C10` | `UI_GetPropertyExpanded` | Read a UI property, expand macros, cache `;Key`. | `006D5C10_sub_6D5C10.c:22-52`; recon. |
| `0x006D53B0` | `UI_ExpandMacros` | Expand `%Var%` and `#...#` macros in UI INI values. | `006D53B0_sub_6D53B0.c:47-135`; recon. |
| `0x006D5660` | `UI_EvalRectExpression` | Evaluate `left/top/right/bottom/width/height` and arithmetic. | `006D5660_sub_6D5660.c:37-269`; recon. |
| `0x006D08D0` | `UI_SetControlRect` (existing medium `CUIDialog::UpdateRect`) | Store the rect at `+16..+22` and offset children. | `006D08D0_sub_6D08D0.c:14-45`; recon. |
| `0x006D6870` | `UI_ParseControl` (existing medium `CUIControl::Method_6D6870`) | Parse a normal UI control. | `006D6870_sub_6D6870.c:34-72`; recon. |
| `0x006D6AE0` | `UI_ParseDialog` (existing medium `CUIDialog::Method_6D6AE0`) | Parse a dialog, `MinSize`/`MaxSize`/focus keys. | `006D6AE0_sub_6D6AE0.c:25-44`; recon. |
| `0x006D8090` | `CUIButton_LoadImage` | Load button image and store native `+108/+110` size. | `006D8090_sub_6D8090.c:370-375`; recon. |
| `0x006E7B30` | `UI_BlitBitmapNative` | Draw UI bitmap with `SetDIBitsToDevice`; clamps to source, no stretch. | `006E7B30_sub_6E7B30.c:48-150`; builder report §3; recon. |
| `0x006CEC00` | `CUIButton_Draw` | Draw a button using the image native size, not the control rect. | `006CEC00_sub_6CEC00.c:11-23`; builder report §3. |
| `0x006CEB50` | `CUIButton_HitTest` (existing low `Vtable_7D5058_slot3`) | Hit-test the control rect + image frame. | `006CEB50_sub_6CEB50.c:14-36`; recon. |
| `0x005F59B0` | `HUD_LoadFrameQuads` (existing medium `Particle_LoadFrameTextures`) | Read HUD `Texture`/`srcN`/`destN` and build D3D quads. | `005F59B0_sub_5F59B0.c:91-232`; recon. |
| `0x005F5930` | `HUD_TransformDest` | Transform HUD destination coords through the screen matrix. | `005F5930_sub_5F5930.c:12-20`; recon. |
| `0x005F9400` | `GameScreen_Create` | Rebuild the game screen/renderer after a resolution change. | `005F9400_sub_5F9400.c:10-38`; recon. |
| `0x005F9540` | `GameScreen_Destroy` | Tear down the game screen/renderer. | `005F9540_sub_5F9540.c:1-14`; recon. |
| `0x006722F0` | `Options_BuildResolutionList` | Loop `Res%d_x`/`Res%d_y` until missing; build resolution list. | `006722F0_sub_6722F0.c:21-52`; builder report §2; recon. |
| `0x00672850` | `Options_PopulateResolutionCombo` | Populate the combo with `"%d x %d"` labels. | `00672850_sub_672850.c:97-217`; builder report §2. |
| `0x00674280` | `Options_SelectResolution` | Read selected index at control `+0xC0`, store options `+36`. | `00674280_sub_674280.c:32-61`; recon. |
| `0x00672E70` | `CGameOptionsDialog_OnEvent` | Options dialog event; IDs 4098/4101 call Apply/OK. | `00672E70_sub_672E70.c:144-173`; recon. |
| `0x00671AF0` | `Config_ApplyGameOptions` | Apply options; writes `Config.ini [system] EditorWindowX/Y`, not `WindowX/Y`. | `00671AF0_sub_671AF0.c:32-38`; builder report §3; recon. |
| `0x006732E0` | `VXSettings_LoadOptions` | Load `vxSettings.ini [Options]`, including `Resolution` index. | `006732E0_sub_6732E0.c:23-24,60`; recon. |
| `0x00673610` | `VXSettings_SaveOptions` | Save options incl. `Resolution` index. | `00673610_sub_673610.c:59-60`; recon. |
| `0x00725370` | `App_ApplyWindowSize` | Read `config.ini WindowX/Y` and call the screen-size path. | `00725370_sub_725370.c:118-134`; recon. |
| `0x00725A60` | `App_SetScreenBounds` | Set screen bounds and call window mode/size methods. | `00725A60_sub_725A60.c:1-70`; recon. |
| `0x00726DA0` | `App_ResetView` (already named) | Destroy/recreate the game screen when the size changes. | `00726DA0_App_ResetView.c:16-35`; recon. |
| `0x006E5250` | `OSWindow_Create` | Create `OSWndClass` with `WS_POPUP` and `GetSystemMetrics` client rect. | `006E5250_sub_6E5250.c:20-36`; recon. |
| `0x006E6180` | `OSWindow_OnMessage` | Window proc; WM_SIZE recenter, mouse `lParam` handling. | `006E6180_sub_6E6180.c:95-177`; recon. |
| `0x006E5530` | `OSWindow_ScreenToClient` | Screen-to-client transform via client origin. | `006E5530_sub_6E5530.c:13-16`; recon. |
| `0x006E5580` | `OSWindow_ClientToScreen` | Client-to-screen transform. | `006E5580_sub_6E5580.c:14-17`; recon. |
| `0x006A7500` | `VFS_OpenFile` (already named) | Runtime override point for `VXCONST.INI`/`GAMEOPTIONS.INI`. | `006A7500_sub_6A7500.c:1-28`; `RK_ServerMod` reference; builder report §3. |

## Resolution flow

1. The Options combo is populated from `VXCONST.INI [Resolutions]` by
   `Options_BuildResolutionList` and `Options_PopulateResolutionCombo`.
   Adding contiguous `Res3_x/y`, `Res4_x/y`, `Res5_x/y` entries is enough; the
   list is cached, so the VFS override must be active before the first Options
   dialog opens.
2. The selected index is stored in the options struct at `+36` by
   `Options_SelectResolution`.
3. OK/Apply calls `Config_ApplyGameOptions`, which writes
   `Config.ini [system] EditorWindowX/Y` (editor only) and persists the index
   in `vxSettings.ini [Options] Resolution`.
4. The **game** window uses `Config.ini [system] WindowX/Y`:
   `App_ApplyWindowSize` -> `App_SetScreenBounds`; `App_ResetView` can rebuild
   the game screen via `GameScreen_Destroy`/`GameScreen_Create`.
5. A destination-resolution mod must own this path: set `WindowX/Y`, call the
   resize/rebuild path, and not rely on the Options combo alone.

## UI layout / art

- Layout: `UI_ParseRectProperty` (final local rect) -> `UI_ComputeControlRect`
  (adds parent origin) -> `UI_SetControlRect`. Scale the final numeric rect
  once; do not scale inside `UI_ExpandMacros`/`UI_EvalRectExpression` or
  formulas double-scale.
- Custom controls parse `PosN`/`SizeN`, image hotspots, and `MinSize`/
  `MaxSize` outside the normal path; they need separate scale points.
- UI bitmaps are native-size: `UI_BlitBitmapNative` uses
  `SetDIBitsToDevice`; `CUIButton_Draw` uses image `+108/+110`. Rect scaling
  alone positions the controls but leaves the art small.
- Fonts are native; a font/glyph height/destination scaler is required for
  native UI text.
- HUD quads: `HUD_LoadFrameQuads` builds D3D geometry from `srcN`/`destN`;
  scale `destN` only. `HUD_TransformDest` applies the screen matrix.
- Minimap: `CZoomMap_Draw` blits native surfaces into the dialog rect; scaling
  the rect does not scale the minimap content.

## Window / D3D8

- `OSWindow_Create` already uses `WS_POPUP`; window size/position and the
  WM_SIZE center flag are the parts a borderless mod must control.
- `OSWindow_OnMessage` (WM_SIZE) re-centers the logical rect when the client
  differs; clear the window object `+12` center flag or bypass it.
- `CreateDevice` uses 1024x768, A8R8G8B8, `D3DSWAPEFFECT_COPY`, windowed,
  D16, lockable backbuffer; force `Windowed=TRUE` and the client size.
- `Present` is called with `NULL,NULL` and stretches a smaller backbuffer to
  the client. Hook it for a 60 FPS cap.
- Do not globally hook `GetClientRect`; d3d8 imports it. Force the real window
  size in `CreateWindowExA`/`SetWindowPos`.
- Call `SetProcessDPIAware` early.

## Known gaps

- Button/background art and fonts do not scale with the layout.
- HUD/command bar/minimap art is native-size; layouts leave gaps.
- 1440p/4K were not tested; 4K on a 1440p monitor must be clamped or rendered
  offscreen and downscaled.
- Same-session resolution apply is blocked by the current WM_SIZE/renderer
  path; persist/restart was the working fallback.
- Full native UI requires a complete layout + image + font scaler; the hybrid
  alternative keeps menus at 1024 and scales the 4:3 menu picture.

## References

- `Tools\RK_Borderless\docs\report.md` — live 1080p result and evidence.
- `Tools\RK_Borderless\docs\PLAN.md` — Option A/B plans and recon corrections.
- `Tools\RK_Borderless\docs\evidence\optionA_1080p_first\` — screenshots.
- `1.42.230224 +HD Launcher.zip` — external 1080p reference; its menu edits
  change only top-level `RectWH`, which is why the menu breaks.
