# Screen projection (world → main view)

How the game maps an object's world position to a pixel in the 1024×768 client.
Every claim below is cited to a VA in `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64` (IDA, read-only this
session) or to a live-read procedure.

**Image**: `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe`, 4 351 928 bytes,
MD5 `0443cc02a91f4b39d56f3f3c2bb87a03`, `DllCharacteristics = 0`
(**no ASLR / no DYNAMICBASE**), so VA == runtime address and the module base is
always `0x400000`. All addresses in this file are absolute VAs.

Status: **statically verified, not yet confirmed against a running match.**
`RK.exe` was not running during this session (manager `rk_status` → both
instances `running:false`, no `RK.exe` in the process list), and launching an
instance was out of scope for this read-only task. §11 is the exact live
procedure; §10 marks what a live run still has to prove.

---

## 1. TL;DR

Two coordinate spaces, one affine map, no matrices, no rotation, no perspective,
no variable zoom:

```c
// S = "view space" (what the camera rectangle lives in, x in world units,
//                  y compressed by 181/256)
S.x = W.x;
S.y = ((181 * W.y) >> 8) - terrainHeight(W.x, W.y);   // arithmetic >>, ints

// client pixel
client.x = S.x - cam.x1 + view.x1;    // view.x1 is 0 in every layout seen
client.y = S.y - cam.y1 + view.y1;    // view.y1 is 0
```

`terrainHeight()` is the 0..255 heightmap byte at `(W.x, W.y)`, bilinearly
interpolated over 32×32 world-unit cells. Y grows **downward** in both world and
screen space. `181/256 = 0.70703` is the fixed Y compression — numerically
`cos 45°`, so read it as an empirical 45°-dimetric squash, not a derived angle.
There is no user-selectable zoom.

---

## 2. Verified addresses and offsets

### 2.1 Globals

| Global | VA | Meaning |
|---|---|---|
| `dword_8F372C` | `0x008F372C` | Main map-view widget (vtable `off_7D0DE8`, created by `0x005EAF30`). Holds the on-screen rect of the world view. Re-read after every screen change. |
| `dword_903A84` | `0x00903A84` | Projection / camera state object. Holds the camera rectangle in **S space** and the terrain heightmap. |
| `dword_8F3768` | `0x008F3768` | Map object. Map extents in world units + pointer to the projection struct. |
| `dword_903B04` | `0x00903B04` | App object. `+0x10` / `+0x14` = packed client rect `(x1,y1)` / `(x2,y2)`. |
| `byte_903829` | `0x00903829` | "Full-height world view" flag. `0` during a match (set to 0 by `CVXGame_LoadMapAndResetMatch`, `0x0050A05C`). |

### 2.2 `dword_8F372C` — main-view widget (client-space rect)

| Off | Type | Meaning |
|---|---|---|
| `+0x10` | `int16` | view `x1` (client px) |
| `+0x12` | `int16` | view `y1` |
| `+0x14` | `int16` | view `x2` |
| `+0x16` | `int16` | view `y2` |
| `+0x34` | `dword` | pointer to the projection object (the `0x00508BB0` ctor is handed `dword_903A84`, so these should be equal — confirm with §11) |

Evidence: `0x005B52BB`–`0x005B52EB` (`movsx word ptr [eax+10h]` … `[eax+16h]`),
`0x0069ED90` (widget ctor writes the packed rect at `+0x10..+0x17`),
`0x00508BB0` (creates the widget), `0x005E8A10` (`sub_5E8A10(*(dword_8F372C+0x34), …)`).

### 2.3 `dword_903A84` — camera + terrain

| Off | Type | Meaning |
|---|---|---|
| `+0x4C4` | `int32` | camera `x1` (S space; == world x at the left edge) |
| `+0x4C8` | `int32` | camera `y1` (S space, **not** world y) |
| `+0x4CC` | `int32` | camera `x2` |
| `+0x4D0` | `int32` | camera `y2` |
| `+0x4D4` | `int32` | clamp `minX` |
| `+0x4D8` | `int32` | clamp `minY` |
| `+0x4DC` | `int32` | clamp `maxX` |
| `+0x4E0` | `int32` | clamp `maxY` |
| `+0x20` | 4×`int32` | second copy of the current camera rect (used by fog-of-war) |
| `+0x83C` | `ptr` | terrain heightmap data (packed 4 bytes per dword) |
| `+0x84C` | `int32` | heightmap row stride, in dwords |
| `+0x850` | `int32` | heightmap width, in 32-unit cells |
| `+0x854` | `int32` | heightmap height, in 32-unit cells |

Evidence: `0x005E7FB0` (ctor sets `[305..308] = 0,0,-1,-1` and calls
`sub_5E8110`), `0x005E8110` (bounds), `0x005E8A10` (writes `+0x4C4..+0x4D0`
from the rect argument), `0x00598A20`/`0x005985F0` (edge-scroll uses
`+0x4C4..+0x4E0` and clamps new positions against them), `0x005E4AC0`
(`[view+0x83C]`, `[view+0x84C]`; see also §7).

### 2.4 `dword_8F3768` — map

| Off | Type | Meaning |
|---|---|---|
| `+0xF0` | `int32` | terrain-sampling extent `x1` (world) |
| `+0xF4` | `int32` | `y1` |
| `+0xF8` | `int32` | `x2` (also returned by the `MapSize` script call, `0x00506D40`) |
| `+0xFC` | `int32` | `y2` |
| `+0x100` | `int32` | map extent `x1` (world) — used for camera clamping |
| `+0x104` | `int32` | `y1` |
| `+0x108` | `int32` | `x2` |
| `+0x10C` | `int32` | `y2` |
| `+0x110` | `ptr` | projection struct (`+0x834` == the `+0x83C…` block above) |

Evidence: `0x00505E70` (`GetTerrainHeight` clamps against `[60..63]` = `+0xF0..+0xFC`),
`0x005E8110` (`mov …, [dword_8F3768+0x100]` … `+0x10C`), `0x00506D40`.

UNVERIFIED: whether `+0xF0..0xFC` and `+0x100..0x10C` are always identical.
Both are treated as world rects; neither was read live.

---

## 3. The three spaces

```
W  (world)   ints, ground plane. X right, Y "down" the map. 32 units = 1 terrain cell.
   |
   |  S.x = W.x
   |  S.y = (181*W.y)>>8 - height(W.x,W.y)
   v
S  (view)    what the camera rectangle is expressed in. Y is 0.707×W.y,
   |         minus the terrain height in pixels.
   |
   |  client = S - cam.topLeft + view.topLeft
   v
client       the 1024x768 logical client that menus and the overlay use.
```

Repeating a point is deliberately cheap: `S.x == W.x`, so only Y needs the
`181 >> 8` and the height lookup.

**Direction**: both `W.y` and `client.y` increase downward. A larger world Y is
further "south" and lower on screen; higher terrain moves a sprite **up**
(subtracts from `S.y`).

**No zoom.** The camera rect is always exactly the size of the view widget:
`0x005B5270` rebuilds it as `{view.x1+cam.x1, view.y1+cam.y1, view.x2+cam.x1,
view.y2+cam.y1}`. A zoom would make the rect a different size; it never is.

**No angle.** There is no yaw/pitch variable anywhere on this path. The fixed
`181/256` factor and the absence of any X scaling *is* the projection: a
dimetric view with X at 1:1 and Y at cos 45°.

---

## 4. Projection function

There is no single `WorldToScreen` symbol — the compiler inlined it. The exact
expression appears in at least six independent places; the clearest are listed
here with the containing function.

| VA | Function | Use |
|---|---|---|
| `0x005D23E0` | `FloatingText_AtWorldPos` | damage/heal text at a unit |
| `0x005D2500` | `FloatingText_AtWorldPosEx` | same, with colour/offset args |
| `0x005201D0` | `CVXSlot_UpdatePositionHashed` | per-slot cull test |
| `0x005EFA60` | `CVXSlot_GetScreenRect` | sprite bbox in S space |
| `0x005E5FC0` | `FogOfWar_Update` | inverse, `362>>8` |
| `0x005E8110` | `View_InitBounds` | camera clamp from map extents |
| `0x005E9B60` | `View_ScreenToWorldPoint` | mouse → world |

Verbatim (Hex-Rays, `0x005D23E0`):

```c
v6 = ((181 * a2) >> 8) - sub_524C10(a1);          // a1 = world x, a2 = world y
if ( a1 >= view[305] && a1 <= view[307] &&
     v6 >= view[306] && v6 <= view[308] )
    sub_5D1DF0(text, node, a1, v6, ...);          // created at S = (a1, v6)
```

and `0x005201D0`:

```c
v9  = *v7;                                        // world x  (slot+0x24)
v10 = *(this + 10);                               // world y  (slot+0x28)
v11 = ((int)(181 * v10) >> 8) - sub_524C10(v10, terrain, *v7);
if ( v9 < cam[305] || v9 > cam[307] || v11 < cam[306] || v11 > cam[308] )
        /* offscreen */ ;
```

and `0x005EFA60` (sprite bbox):

```c
v21 = slot->GetPos(&v25);                         // vtable +0x40 -> world x,y
v24 = ((int)(181 * v23) >> 8) - sub_524C10(v23, terrain, *v21);
rect = { x + sprite.left, v24 + sprite.top, x + sprite.right, v24 + sprite.bottom };
```

### 4.1 Integer semantics (important for a bit-exact overlay)

- `181 * W.y` is a 32-bit signed multiply; `>> 8` is an **arithmetic** shift
  (`sar`), i.e. `floor(181*W.y / 256)` for non-negative `W.y`.
- Results are truncated to 16 bits in `0x005EFA60` (`LOWORD(...)`) and stored in
  a rect; world coordinates must stay below 32768.
- No rounding, no `+0.5`, no float anywhere on the path.

### 4.2 `terrainHeight(x, y)` — `0x00524C10`

Signature (regparm): `int terrainHeight(int y /*eax*/, Terrain *t /*ecx*/, int x /*stack*/)`.
`t` is passed as `(uint8_t*)*(dword_8F3768 + 0x110) + 0x834` by all callers.

```c
if ((x & 31) == 0 && (y & 31) == 0)
    return (data[(x>>7) + stride*(y>>5)] >> (8*((x>>5)&3))) & 0xFF;

// otherwise: bilinear over the 32x32 cell, sampling the 4 corner bytes
h00 = byte(x,       y)
h10 = byte(x + 32,  y)
h01 = byte(x,       y + 32)
h11 = byte(x + 32,  y + 32)
a = h00 + ((x & 31) * (h10 - h00)) / 32;
b = h01 + ((x & 31) * (h11 - h01)) / 32;
return a + ((y & 31) * (b - a)) / 32;
```

`byte(x,y) = (data[(x>>7) + stride*(y>>5)] >> (8*((x>>5)&3))) & 0xFF`, with
`data = *(void**)(t+0x83C)`, `stride = *(int*)(t+0x84C)`,
`nCols = *(int*)(t+0x850)`, `nRows = *(int*)(t+0x854)`. Out-of-range samples are
clamped to the last cell (`0x00524C10`, guard at `if (v8 >= a2[7])` / `if (v7 < a2[8])`).

Script-level equivalent: `GetTerrainHeight(x, y)` (`0x00505E70`).

---

## 5. Inverse: client pixel → world

`0x005E8630` (`View_HitTest`) and `0x005E9B60` (`View_ScreenToWorldPoint`) do it:

```c
// 1. client -> S
S.x = client.x - view.x1 + cam.x1;
S.y = client.y - view.y1 + cam.y1;

// 2. S -> world; x is exact, y needs the height field
W.x = S.x;
// 0x005E9B60 walks W.y in 32-unit steps until (181*W.y>>8) - h(W.x,W.y) > S.y,
// then interpolates between the two bracketing samples:
W.y = 32*(S.y - hLow) / (hHigh - hLow) + yLow;
```

`0x005E5FC0` uses the coarse grid form
`W.y = ((362 * S.y) >> 8) & ~31` (`362/256 = 1.41421 = 256/181`, i.e. the exact
inverse of the Y compression), then snaps to a 32-unit cell. That is the
inverse used by fog-of-war and is accurate to ±1 cell on flat ground.

Mouse picking (`0x005B7B90`, `0x005DABF0`) does exactly
`S = client + cam.topLeft` before calling the above — this is the cleanest
in-game confirmation that `client = S - cam` with no scale factor.

---

## 6. Camera state: position, target, zoom, angle

| Property | Where | Value |
|---|---|---|
| Position (top-left of the visible S region) | `dword_903A84+0x4C4` (x), `+0x4C8` (y) | runtime |
| Target (centre of the screen, S space) | `((cam.x1+cam.x2)/2, (cam.y1+cam.y2)/2)` | derived |
| Size | `cam.x2-cam.x1 = view.x2-view.x1`, `cam.y2-cam.y1 = view.y2-view.y1` | 1023 × 581 in a match |
| Zoom | — | always 1 (rect size == view size, `0x005B5270`) |
| Angle | — | fixed dimetric, X 1:1 / Y 181:256; no variable |
| Clamp | `+0x4D4..+0x4E0` | `x1≥mapX1`, `x2≤mapX2-32`, `y1≥(181*mapY1)>>8`, `y2≤((181*mapY2)>>8)-255-32` (`0x005E8110`) |

Because the camera Y is stored in **S space**, the world-space camera centre is
`(cx, cy*256/181)` only approximately — the exact world point under the screen
centre depends on the height field. `0x005E8970` (`View_CenterOn`) is the game's
own "centre on this world point" routine; use it as the definition of target.

Camera scroll: `0x00598A20` loads `[Scroll] ScrollSpeed / ScrollStepMax /
ScrollRefresh / BorderWidth / ScrollDelay / StepAlignment` from the config,
then registers `0x005985F0` as a per-frame handler that nudges
`cam.x1..cam.y2` by up to `ScrollStepMax`, clamped to `+0x4D4..+0x4E0`.
Keyboard arrows and edge scrolling both go through it.

### 6.1 Main-view screen rect

The world view is **not** the full client during a match.

`0x00508BB0` builds the view widget from the app client rect
(`dword_903B04+0x10` / `+0x14`) with:

```c
if ( editor_mode /* byte_9141D0 */ )      { view.y1 += 80; view.y2 -= 54; }
else if ( byte_903829 == 0 )              { view.y2 -= 186; }
```

`byte_903829` is cleared to 0 by `CVXGame_LoadMapAndResetMatch`
(`0x0050A05C`, `xor ebx,ebx`) — so in a normal match:

```
view = (0, 0, 1023, 581)      // 1024 x 582, bottom 186 px reserved for UI
client = 1024 x 768
```

When something sets `byte_903829 = 1` (`0x005B5270`, called from `0x004BE650`),
the next screen build gives `view = (0, 0, 1023, 767)`.

The screenshot `shots/8p_match_P1.png` (1024×768 BMP source) is consistent: the
opaque command-bar frame starts at y≈545 and the paper panel fills everything
below ~y=582, but that is not proof — **read the rect live** (§11) rather than
assuming either value.

---

## 7. Height / z handling

Three separate things, do not conflate them:

1. **Terrain height** — `terrainHeight(W.x, W.y)`, a byte 0..255, is subtracted
   from `S.y` **after** the `181/256` Y compression. `1 height unit = 1 pixel`.
   This is the only term the main-view placement paths use. A unit standing on
   ground of height 40 draws 40 px higher than the same unit on height 0.
2. **Object z** — `CVXSlot` keeps world `(x,y)` at `+0x24`/`+0x28`;
   `CVXScriptObj` has `m_fPosY` at `0x40` and `m_fPosZ` at `0x44`
   (`SDK/Engine_Classes.h`); `0x3C` is almost certainly `m_fPosX` but the dump
   labels it `pClassDef` — treat the x field as UNVERIFIED until read live.
   `Flying::z` (`0x00505D60` → `0x00505230`) returns an absolute height stored
   at `+0x3A8`, and `Flying::SetZ` (`0x00505DB0`) writes it.
3. **Sprite anchor** — the sprite's own rect (`0x005EFA60`, `v4[20..23]`) is
   added to the ground point, so boxes must be anchored at the unit's feet, not
   its centre. The sign of the offsets was not proven; only the ground point is.

**UNVERIFIED**: none of `0x005EFA60`, `0x005D23E0`, `0x005D2500`, `0x005201D0`
adds an object z term — they use `terrainHeight` only. Whether the sprite
renderer lifts airborne units by `(+0x3A8 - terrainHeight)` somewhere else was
not found. If a flying unit's box sits low, this is the first place to look.
For ground units the formula is complete.

---

## 8. World scale / units

- **32 world units = 1 terrain cell** (`0x00524C10` interpolates with `& 31`,
  `/ 32`; `0x005E9760` buckets with `>> 4` for the visibility grid).
- Terrain grid files are organised in 64×64-cell blocks (`SDK/docs/map_loading.md`),
  so a 64×64-cell map is 2048×2048 world units — drawn 2048 px wide and
  `2048*181/256 = 1448` px tall. The per-map cell count is derived, not read.
- Heightmap bytes are 0..255 → 0..255 px of vertical offset.
- The camera rect is in S units: `cam.x` is world-scale, `cam.y` is
  0.707×world-scale. Do not mix them.
- `MapSize` (`0x00506D40`) returns `*(dword_8F3768+0xF8)` — the map's world
  width in these units.

---

## 9. Worked example (numbers are synthetic but self-consistent)

Assume a 2048×2048 map, camera at the origin, default 1024×582 view.

```
view = (x1=0, y1=0, x2=1023, y2=581)
cam  = (x1=0, y1=0, x2=1023, y2=581)

Building at W = (1000, 800), terrainHeight(1000,800) = 40

S.x = 1000
S.y = (181 * 800) >> 8 - 40
    = (144800 >> 8) - 40
    = 565 - 40
    = 525

client = (1000 - 0 + 0, 525 - 0 + 0) = (1000, 525)   -> visible, 99 px above the
                                                       bottom of the view

Player scrolls right 500, down 300:
cam  = (500, 300, 1523, 881)

client = (1000 - 500, 525 - 300) = (500, 225)
```

Cross-check against the cull test in `0x005201D0`: `S=(1000,525)` lies inside
`[0..1023] × [0..581]` before the scroll and inside `[500..1523] × [300..881]`
after it. Both agree.

---

## 10. Evidence chain (why the formula is trusted)

Six independent code paths produce the same expression, and the inverse appears
twice more:

| # | VA | What it proves |
|---|---|---|
| 1 | `0x005D23E0` | object → S placement for floating text |
| 2 | `0x005201D0` | slot cull test uses `S` against the camera rect |
| 3 | `0x005EFA60` | sprite bbox built from `S` |
| 4 | `0x005E8110` | camera bounds computed from map extents with `181/256` on Y only, X unscaled |
| 5 | `0x005E5FC0`, `0x005E4AC0` | inverse `362/256 = 256/181` used to walk back from S to world for fog |
| 6 | `0x005B7B90`, `0x005DABF0` | mouse/pick does `S = client + cam` with **no scale factor** on either axis |
| 7 | `0x005B5270` | camera rect rebuilt as `view + cam` → proves `client = S - cam` and that the camera rect size equals the view size (no zoom) |
| 8 | `0x00598A20` / `0x005985F0` | scroll handler moves exactly this rect, clamped by `+0x4D4..+0x4E0` |

What is still **not** proven:

- The literal runtime values of `view`, `cam`, map extents (read them, do not
  assume `1024×582`).
- Whether airborne units get an extra z lift (§7).
- Whether `+0xF0..0xFC` and `+0x100..0x10C` are always equal.
- That the overlay's chosen anchor (feet vs sprite centre) matches the game's
  (the game anchors at the *ground point*; sprite pixels extend upward).

---

## 11. Live verification (read-only, no instance launch)

Run against a live match. Nothing below writes to the process.

```powershell
# 1. find the game
$p = Get-Process RK -ErrorAction Stop | Select-Object -First 1
"pid=$($p.Id)  1024x768 client expected"

# 2. read-only memory reader (Add-Type once per session)
Add-Type @"
using System; using System.Runtime.InteropServices;
public static class R {
  [DllImport("kernel32.dll", SetLastError=true)]
  public static extern IntPtr OpenProcess(int a, bool i, int pid);
  [DllImport("kernel32.dll", SetLastError=true)]
  public static extern bool ReadProcessMemory(IntPtr h, IntPtr a, byte[] b, int n, out IntPtr r);
}
"@
$h = [R]::OpenProcess(0x0010, $false, $p.Id)      # PROCESS_VM_READ
function RD([int]$a,[int]$n){ $b=New-Object byte[] $n; $r=[IntPtr]::Zero
  if(-not [R]::ReadProcessMemory($h,[IntPtr]$a,$b,$n,[ref]$r)){ throw "read $('{0:X}' -f $a) failed" }
  ,$b }
function U32([int]$a){ [BitConverter]::ToUInt32((RD $a 4),0) }
function I32([int]$a){ [BitConverter]::ToInt32((RD $a 4),0) }
function I16([int]$a){ [BitConverter]::ToInt16((RD $a 2),0) }

# 3. view widget + camera
$vw = U32 0x8F372C ; $pr = U32 0x903A84 ; $map = U32 0x8F3768
"view widget = 0x{0:X}   proj = 0x{1:X}   map = 0x{2:X}" -f $vw,$pr,$map
"view rect   = ({0},{1}) - ({2},{3})" -f (I16 ($vw+0x10)),(I16 ($vw+0x12)),(I16 ($vw+0x14)),(I16 ($vw+0x16))
"camera rect = ({0},{1}) - ({2},{3})" -f (I32 ($pr+0x4C4)),(I32 ($pr+0x4C8)),(I32 ($pr+0x4CC)),(I32 ($pr+0x4D0))
"cam bounds  = ({0},{1}) - ({2},{3})" -f (I32 ($pr+0x4D4)),(I32 ($pr+0x4D8)),(I32 ($pr+0x4DC)),(I32 ($pr+0x4E0))
"map extents = ({0},{1}) - ({2},{3})" -f (I32 ($map+0xF0)),(I32 ($map+0xF4)),(I32 ($map+0xF8)),(I32 ($map+0xFC))
"map size    = {0}" -f (I32 ($map+0xF8))
"view.proj   = 0x{0:X}  (normally == proj)" -f (U32 ($vw+0x34))
```

Expected: `view rect = (0,0,1023,581)` and `cam.x2-cam.x1 = view.x2-view.x1`,
`cam.y2-cam.y1 = view.y2-view.y1`. If `view.y2` is 767 the command bar is
hidden — still use the value you read.

**Pixel check.** Pick a unit you can see, read its world `(x,y)` from the object
list (subagent A's `object_probe`), then fill the placeholders in this template:

```powershell
# template - replace the <...> placeholders
$x = <world x>; $y = <world y>; $hgt = <terrainHeight(x,y) from 0x524C10's table>
$sx = $x
$sy = ((181 * $y) -shr 8) - $hgt
$clientX = $sx - (I32 ($pr+0x4C4)) + (I16 ($vw+0x10))
$clientY = $sy - (I32 ($pr+0x4C8)) + (I16 ($vw+0x12))
"projected = ($clientX,$clientY)"
```

Then crop the 1024×768 capture around `($clientX,$clientY)` (the unit's **feet**)
and confirm the model sits above that point.

`-shr` on a negative int is arithmetic in PowerShell, matching `sar`.

Two cheap sanity checks that need no object data:

```powershell
# a) camera size must equal view size (no zoom)
(I32 ($pr+0x4CC)) - (I32 ($pr+0x4C4))    # expect 1023
(I32 ($pr+0x4D0)) - (I32 ($pr+0x4C8))    # expect 581

# b) scroll the view with the arrow keys and re-read: cam.x1/y1 change by
#    ScrollStepMax multiples, cam.x2/y2 follow by the same delta, view rect constant.
```

**Terrain-height check**: pick a flat area; if `terrainHeight` reads 0 there,
projected `clientY` should be `(181*y)>>8 - cam.y1`, and a manually sampled
pixel on the object's base should match within a few px.

---

## 12. What the overlay should read (minimum)

```text
view_widget = u32(0x008F372C)          ; re-read on every screen change
view        = i16[4] at view_widget+0x10
proj        = u32(0x00903A84)          ; == u32(view_widget+0x34)
cam         = i32[4] at proj+0x4C4
terrain     = u32(u32(0x008F3768)+0x110) + 0x834
              data   = u32(terrain+0x08)
              stride = i32(terrain+0x18)
```

`client = (W.x - cam.x1 + view.x1, ((181*W.y)>>8) - h(W.x,W.y) - cam.y1 + view.y1)`.

Guards: bail out if `view_widget == 0` or `proj == 0` (screens without a world
view), and if `cam.x2 <= cam.x1` (camera not yet initialised).

One caveat: eight other call sites pass their own rect to `0x005E8A10`
(`0x00464900`, `0x004864A0`, `0x004BB9F0`, `0x004FC2E0`, `0x005088E0`,
`0x005985F0`, `0x005B5270`, `0x005E8970`); most pass the current rect back
unchanged, but the UI ones temporarily install a differently-sized rect while
they draw. The *gameplay* camera is the one whose size equals the view widget —
if `cam` size ≠ `view` size, skip that sample and read again on the next frame.

---

## 13. Verification commands used

```
graphify query "camera position target zoom and world to screen projection of the main view" \
  --graph D:\Dev\RK\ReverseEngineering\graphify-out\graph.json        # no camera nodes; static RE needed

IDA (read-only, no renames/saves):
  decompile 0x005E8A10, 0x005E8110, 0x005E8970, 0x005E8630, 0x005E9B60,
            0x005E4AC0, 0x005E5FC0, 0x005E7FB0, 0x005EAF30, 0x00598A20,
            0x005985F0, 0x005B5270, 0x005B7B90, 0x005D23E0, 0x005D2500,
            0x005D1DF0, 0x005EFA60, 0x005201D0, 0x00524C10, 0x00505E70,
            0x00505230, 0x00505DB0, 0x00508BB0
  xrefs     0x00903A84 (284), 0x008F372C, 0x008F3768, 0x00524C10 (159)
```

`tools.ida.list_databases` showed a single `idat` instance on
`D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`; it was left untouched (no save, no rename).
