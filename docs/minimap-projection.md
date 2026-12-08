# Minimap projection (RK.exe)

World -> command-bar minimap pixel mapping, the render path that draws the dots, and the
live verification of both. Everything below is for the **windowed 1024x768** client
(`config.ini Fullscreen=0`), client coordinates with the origin at the **top-left**.

Status: **verified live** on 2026-11-02 21:10-21:12 (P1, `D:\Dev\RK\TestGame\instances\P1\RK.exe`,
PID 14292, one skirmish) and against `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`.
Items that are code-only or still unknown are marked **UNVERIFIED**.

Evidence:

- `Tools/RK_Bot/test/evidence/object_tracking/minimap_probe_20261102-211350.json`
- `Tools/RK_Bot/test/evidence/object_tracking/minimap_live_20261102-211350.png`
- `Tools/RK_Bot/test/evidence/object_tracking/minimap_compare_20261102-211350.png`
  (same crop with the probe's projected own-unit/building points circled)
- `Tools/RK_Bot/tools/minimap_probe.ps1` (read-only probe; no writes, no instance control)

---

## 1. Rectangle in client coordinates

| item | value | source |
|---|---|---|
| cmdbar screen origin | `(0, 541)`, dialog `1024x227` | bottom-anchored; live rect check |
| minimap dialog (ZoomMap) | `x 825..1003`, `y 582..760` -> **179 x 179** | live `CZoomMap+0x10..0x16` |
| decorative frame (CMDBAR `[MinimapOverlay]`) | `(825, 41, 182, 182)` in cmdbar space -> `x 825..1006`, `y 582..763` | `DATA/INTERFACE/<race>/CMDBAR.INI` |
| map drawing surface | full 179 x 179 at `(825, 582)`; image is blitted 1:1 | `CZoomMap::Draw` `sub_693F90` |

The INI rect is `DATA/INTERFACE/COMMON/ZOOMMAP.INI`:

```ini
[ZoomMap]
RectWH = 825, 41, 179, 179
```

`825,41` is relative to the command bar (origin `(0,541)` in client space), which is why
the live rect is `825,582,1003,760`. The command-bar overlay button is 3 px larger and is
purely the frame/art; it does not change the projection.

Live read (2026-11-02 21:11):

```
dword_903B80 -> CZoomMap*, vtable 0x7DC798
rect (+0x10,+0x12,+0x14,+0x16) = 825, 582, 1003, 760   (179 x 179)
```

`CZoomMap` fields used here:

| offset | type | meaning |
|---|---|---|
| `+0x10` | int16 x4 | screen rect `left, top, right, bottom` (inclusive) |
| `+0x64` | 16 image ptrs | `gameres/Minimap/*.rle` icons, loaded by `sub_6944D0` |
| `+0xA8` | uint32 | icon fallback colour `0xFFBADC01` |
| `+0xAC` | uint32 | viewport-box colour `0x20FFFFFF` |

The separate pop-up map (`COMMON/MINIMAP.INI`, `dword_903A68`) is **not** this widget; it
uses its own 273x292 dialog and `[Area]` control `0x4001`. See section 8.

---

## 2. Globals, classes, functions

| address | symbol | role |
|---|---|---|
| `0x903B80` | `dword_903B80` | `CZoomMap*`, the in-game command-bar minimap |
| `0x903B7C` | `dword_903B7C` | `CMiniMapBuilder*`, world/image spans + surfaces |
| `0x8F3768` | `dword_8F3768` | `CVXWorld*`, map/view rect |
| `0x903A84` | `dword_903A84` | map object (terrain grid, fog, view rect) |
| `0x903A68` | `dword_903A68` | `CMiniMap*`, the pop-up map (0 when closed) |
| `0x8F3730` | `dword_8F3730` | `CPlayerManager*` |

`CMiniMapBuilder` live layout (read 21:11):

| offset | value (live) | meaning |
|---|---|---|
| `+0x64` | surface ptr | terrain surface |
| `+0x68` | surface ptr | overlay surface (entity/unit stamp layer) |
| `+0x6C` | `16384` | world span X (`worldMaxX - worldMinX + 1`) |
| `+0x70` | `16384` | world span Y |
| `+0x74` | `179` | image width in pixels |
| `+0x78` | `179` | image height in pixels |
| `+0x7C` | 1 | built flag |

`CVXWorld` rect (live):

| offset | value | meaning |
|---|---|---|
| `+0xF0`..`+0xFC` | 0, 0, 16383, 16383 | second rect (not used by the dot path) |
| `+0x100` / `+0x104` | 0 / 0 | `worldMinX` / `worldMinY` |
| `+0x108` / `+0x10C` | 16383 / 16383 | `worldMaxX` / `worldMaxY` |

Functions (static addresses; see IDA for the full bodies):

| address | function | note |
|---|---|---|
| `0x693F90` | `CZoomMap::Draw` | blits both surfaces, icons, unit markers, viewport box |
| `0x6946C0` | `CZoomMap::DrawObjectIcons` | per-object icon pass (world -> image px) |
| `0x6948F0` | `CZoomMap::DrawUnitMarkers` | live unit marker pass |
| `0x695100` -> `0x695190` | rebuild overlay surface | stamps a 2x2 dot per object |
| `0x694ED0` | `GetMinimapDotColor` | owner colour + fog/state modulation |
| `0x695BE0` | `WorldToMinimapPx` | canonical world -> image transform |
| `0x695BB0` | `MinimapPxToWorld` | inverse (mouse click) |
| `0x6AC9C0` | `GetMapPos` (object vtable slot 0x40) | returns `[obj+0x24], [obj+0x28]` |
| `0x695C20` | `ViewRectToMinimapPx` | viewport box |
| `0x694210` | `CZoomMap::OnEvent` | WM_MOUSEMOVE 257 / WM_LBUTTONDOWN 273 -> camera |
| `0x5DA9E0` | `CMiniMap::Draw` | pop-up map draw (separate widget) |

Object fields (CVXUnit vtable `0x7CD6E8`, CVXBuilding `0x7C3608`):

| offset | type | meaning |
|---|---|---|
| `+0x24` | int32 | **map X** (0..world span-1) |
| `+0x28` | int32 | **map Y** |
| `+0x2C` | uint32 | entity flags (`0x400000` = enemy-ish, `0x1000000` = state tint, ...) |
| `+0x78` | `CPlayer*` | owner (player object); live unit `0x3C68BC68` -> `0x397AF6D0` = `CPlayerManager+0x4C0+3*0x5FC` (slot 3) |
| `+0x390` | `CVXUnit*` | `m_pNextUnit` (SDK) |

Owner (`CPlayer`) fields used by the dot colour:

| offset | type | meaning |
|---|---|---|
| `+0x08` | int32 | player slot index (0..15) — live: 0..15 in array order |
| `+0x5EC` | uint32 | owner RGB, `0x00RRGGBB` (live: slot 3 = `0x00FF1717`, slot 4 = `0x00FFFF00`) |
| `+0x5F0` | uint32 | darker variant (live: `0x00990D0D`, `0x00999900`) |

Note: the SDK header's float position at `CVXScriptObj+0x3C/+0x40` is **not** the map
position used by the minimap. The live values there were 0.0/0.3 (animation/height-like);
the minimap reads the integer map cell at `+0x24/+0x28` via vtable slot `0x40`.

---

## 3. World -> minimap transform

```
worldW = builder->worldSpanX   // +0x6C, live 16384
worldH = builder->worldSpanY   // +0x70, live 16384
imgW   = builder->imageW       // +0x74, live 179
imgH   = builder->imageH       // +0x78, live 179
minX   = world->minX           // +0x100, live 0
minY   = world->minY           // +0x104, live 0
L, T   = zoomMap->rect.left, zoomMap->rect.top   // live 825, 582

// integer math, C truncation; map coords are non-negative
px = L + (mapX - minX) * imgW / worldW
py = T + (mapY - minY) * imgH / worldH
```

No Y flip: map Y increases downward on the minimap exactly as it increases in the map
grid. Scale on both axes is `179 / 16384 = 0.010925 px per map unit`, i.e. **1 px =
91.53 map units**. The image is blitted 1:1 into the 179x179 rect (`sub_693F90`), so
image px == screen px when `imgW == rect width` (true at runtime).

The inverse, used by the minimap mouse handler (`sub_694210` -> `sub_695BB0`):

```
imgX  = (screenX - L) * worldW / imgW
imgY  = (screenY - T) * worldH / imgH
mapX  = imgX + minX
mapY  = imgY + minY
```

`sub_694210` also clamps the click to the dialog rect and then routes the resulting map
point to the camera (`sub_5E8970`), which is the same "click the minimap to look there"
behaviour.

`sub_695BE0` implements the first formula and `sub_695BB0` the second; `sub_6946C0`
(the icon pass) uses the identical expression and additionally subtracts `world->minX/Y`.

---

## 4. Render path and dots

`CZoomMap::Draw` (`sub_693F90`) runs every frame:

1. Blit `builder+0x64` (terrain surface) to the whole dialog rect.
2. Blit `builder+0x68` (overlay surface) to the whole dialog rect.
3. `sub_6946C0` — draw the large object icons. Each entry in `builder+0x08` has a type
   index at `node+0x10` (0..15) selecting `CZoomMap+0x64+4*type` (`gameres/Minimap/*.rle`);
   the object position comes from vtable slot `0x40` and is projected with the formula
   above, then the icon is centred on it (`- iconW/2, - iconH/2`).
4. `sub_6948F0` — draw live unit markers. It iterates the map's unit grid, filters by fog
   and by the local player's visibility/ally mask, projects each unit with `sub_695BE0`,
   and draws a 5x5 cross in the graphics context.
5. Draw the viewport box: `sub_5E9D30` derives the camera view rect from the map object,
   `sub_695C20` maps it to pixels with the same scale, then it is clamped to the dialog
   rect and drawn in `CZoomMap+0xAC` = `0x20FFFFFF` (the white box).

The moving coloured dots themselves are **not** drawn by step 4; they are stamped into
the overlay surface (`builder+0x68`) and then blitted in step 2:

```
sub_695100(surface, builder):
    for each object in builder->objectList:
        sub_695190(obj, builder, surface)

sub_695190:
    imgX = mapX * imgW / worldW
    imgY = mapY * imgH / worldH
    if fogGrid[imgY*imgW + imgX] == 0 and not fog_disabled: return
    if obj->flags & 0x200000 and local player not in obj ally mask: return
    if obj->owner and (1 << ownerSlot) not in local player ally mask and not always_visible: return
    if obj->flags & 0x400000 and (obj->field_354 & 0x200): return
    colour = sub_694ED0(builder, obj)
    write colour to a 2x2 block at (imgX,imgY), (imgX+1,imgY), (imgX,imgY+1), (imgX+1,imgY+1)
```

`GetMinimapDotColor` (`sub_694ED0`) returns:

- default: `*(CPlayer*)(obj+0x78) + 0x5EC` — the owner's RGB (`0x00RRGGBB`);
- `obj->flags & 0x1000000`: the owner colour blended toward `builder+0x20` (brighten);
- `obj->flags & 0x400000`: the owner colour multiplied by `7/6` (clamped), unless an
  alliance/visibility condition applies, in which case `builder+0x1C` is used;
- no separate hard-coded enemy colour exists. **Own and enemy dots differ only by the
  owner player's colour.** In the live sample slot 3 (local) was red `0x00FF1717` and
  slot 4 (AI) yellow `0x00FFFF00`; the AI units were fogged in that sample, so the
  yellow-dot case is code-verified but not screenshot-verified.

Visibility: `sub_695190` culls objects that are outside the local player's fog/ally mask,
which is why hidden enemy units do not appear even though their world position is known.
This is the same object position the icon pass uses (`obj+0x24/+0x28`); there is no
separate "enemy position" copy.

---

## 5. Live sample calculations

Match: 2026-11-02 21:13, P1 (slot 3, red), map world rect `0..16383`, minimap
`(825,582,1003,760)`, `179/16384`.

Own units (owner slot 3, colour `0x00FF1717`), read from `minimap_probe_20261102-211350.json`
(the object pointers are per-match heap allocations; re-scan every session, do not reuse):

| object | mapX | mapY | `(mapX*179)/16384` | `(mapY*179)/16384` | px | py |
|---|---|---|---|---|---|---|
| `0x3C68BC68` | 10760 | 9718 | 117 | 106 | **942** | **688** |
| `0x3C68C018` | 10693 | 9750 | 116 | 106 | **941** | **688** |
| `0x3CA69050` | 10790 | 9519 | 117 | 103 | **942** | **685** |
| `0x3CA69400` | 10815 | 9347 | 118 | 102 | **943** | **684** |
| own building `0x3CA3C730` | 10842 | 9286 | 118 | 101 | **943** | **683** |
| AI unit `0x3CA9AE78` | 9466 | 10721 | 103 | 117 | **928** | **699** |

Screenshot check (`minimap_live_20261102-211350.png`, captured immediately after the probe):

- red dot pixels in the minimap crop: centroid `(941.1, 687.2)`, 9 pure-red pixels
  within `x 939..942, y 684..690`;
- the four own units project to `(942, 688)`, `(941, 688)`, `(942, 685)`, `(943, 684)`
  (mean `(942.0, 686.3)`), i.e. **~1.3 px** from the observed dot centroid;
- the projected own building lands on the red building pixels at `(943, 683)`.

`minimap_compare_20261102-211350.png` overlays the probe points on the crop; the own-unit
circles sit on the red cluster inside the white viewport box. The white box itself was
observed at `x 937..948, y 676..685`, i.e. world `x 10250..11257, y 8602..9428` by the
inverse formula. The cyan circles are AI units from the probe; the ones with no dot under
them are hidden by the fog/ally cull in `sub_695190`, which the probe does not apply.

---

## 6. Verification commands

Build/run the probe (read-only; `PROCESS_VM_READ` only):

```powershell
# start a match first; the script never starts or controls the game
powershell -NoProfile -ExecutionPolicy Bypass -File Tools\RK_Bot\tools\minimap_probe.ps1 `
  -TargetPid <pid> -Out Tools\RK_Bot\test\evidence\object_tracking\minimap_probe.json
```

It prints the live rect, spans, scale, viewport colour, then every unit/building with
`mapX, mapY, px, py, ownerId, ownerColor`.

Cross-check a screenshot:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Tools\RK_Bot\test\save_window.ps1 `
  -TargetPid <pid> -Out D:\temp\minimap.png
# then crop (825,582)-(1003,760) and compare the px/py points with the coloured pixels
```

Direct field reads used by the probe (all link-time addresses, module base `0x400000`,
delta 0 in every build seen so far):

```
zoom    = *(u32*)0x903B80
builder = *(u32*)0x903B7C
world   = *(u32*)0x8F3768
rect    = i16[zoom+0x10 .. zoom+0x16]      # L,T,R,B
worldW  = i32[builder+0x6C]                # 16384
worldH  = i32[builder+0x70]                # 16384
imgW    = i32[builder+0x74]                # 179
imgH    = i32[builder+0x78]                # 179
minX    = i32[world+0x100]
minY    = i32[world+0x104]
mapX    = i32[obj+0x24]                    # via obj vtable+0x40 (sub_6AC9C0)
mapY    = i32[obj+0x28]
owner   = *(u32*)(obj+0x78)
colour  = *(u32*)(owner+0x5EC)             # 0x00RRGGBB
```

Object discovery in the probe uses the global handle table at `0x895128` (65536 u32
entries, handle -> object pointer; match `vtable == 0x7CD6E8` for units and `0x7C3608`
for buildings). This is the same table the minimap's icon pass indexes with
`node->handle` (`dword_895128 + 4*handle`).

---

## 7. What is still unverified

- **Dot colour modulation.** The raw owner colour, the `7/6` enemy factor and the
  `0x1000000` blend are from `sub_694ED0`; the observed pixel values are darker
  (e.g. `(205,21,20)` vs `0xFF1717`) because the overlay surface is blended with terrain.
  The exact blend equation was not decompiled.
- **Icon catalogue.** Which `gameres/Minimap/*.rle` file belongs to which `node+0x10`
  type index (0..15) is data, not code; not needed for the dot projection.
- **World rect changes during a match.** `world+0x100..0x10C` equalled the full
  `0..16383` rect in the live sample and the builder spans were `16384`. If a future
  map/zoom changes them, re-read `builder+0x6C..0x78`; do not hard-code 16384/179.
- **Pop-up map (`dword_903A68`).** The separate 273x292 window (`COMMON/MINIMAP.INI`,
  `[Area]` id `0x4001`, surface 256 or 512) was not open in the live sample. Its draw
  (`sub_5DA9E0`) and input (`sub_5DABF0`) use the same world rect but its own control
  rect; treat it as a separate widget, not the command-bar rect.
- **Minimap frame pixels.** The CMDBAR `[MinimapOverlay]` image is 3 px larger than the
  map rect and covers the outermost pixels; do not use eyeballed frame edges when a
  precise rect is needed, read `CZoomMap+0x10`.

---

## 8. Pop-up MiniMap (secondary)

For completeness, the pop-up map uses the same world rect and image builder:

- singleton `dword_903A68`, ctor `sub_5DA5E0`, vtable `0x7CFE18`;
- dialog `COMMON/MINIMAP.INI`, `RectWH = 0,0,273,292`; `[Area]` control `0x4001` is
  `(9,27,256,256)`;
- `sub_5DA8D0` copies the `0x4001` rect into `CMiniMap+0x78..0x84` (L,T,R,B) and builds
  a 256x256 (or 512x512 expanded) surface;
- `sub_5DA9E0` blits that surface into the control rect and draws the viewport box
  using `world->minX/minY` and the hard-coded `1023` in `sub_5DA9E0`. That hard-coded
  value predates the 16384 world used by the command-bar map; the pop-up box was not
  validated live and may be stale. Use the command-bar widget (section 3) for overlay work.
