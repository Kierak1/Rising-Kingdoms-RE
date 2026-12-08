# Camera zoom RE findings (2026-12-05)

Mod: `D:\Dev\RK\Tools\RK_CameraZoom` (runtime DLL, 1x-3x zoom-in and true 2x
zoom-out). It does not modify `src/`, the claims, or the hybrid executable.

## Named functions

These were applied to the IDA database and the label DB
(`work/decomp/functions.sqlite`, `work/decomp/names.labeled.jsonl`,
`reports/labels/zoom.jsonl`):

| EA | Name | Why |
|---|---|---|
| `0x005EB050` | `View_RenderWorld` | view widget vtable `0x7D0DE8` slot 9; main world render, calls `0x5E9060` |
| `0x005E8A10` | `View_SetCameraRect` | writes camera rect `0x903A84+0x4C4..+0x4D0`, clamps `+0x4D4..`, calls terrain cache update |
| `0x005E41F0` | `Terrain_UpdateCache` | resizes/scrolls/refills the warped terrain cache at `terrain+0x1C` |
| `0x005E4AC0` | `Terrain_RasterCache` | 32-px terrain strip rasteriser from grids/tiles into the cache |
| `0x006AC410` | `CBitmap_Create` | `CBitmap` vtable `0x7DDBF8` +0x0C create/resize; width/height/bpp/pitch |
| `0x006AC8A0` | `CBitmap_Lock` | `CBitmap` vtable +0x30 lock; forwards to `0x6B4800` |
| `0x006B6620` | `CMemoryDC_Init` | `CMemoryDC` vtable `0x7DE290` constructor; target `+0x2C`, pixels `+0x30` |
| `0x00693F90` | `CZoomMap_Draw` | minimap surfaces, icons, unit markers, viewport box |
| `0x005B7B90` | `View_HandleMouse` | command-controller mouse handler; world = camera.topLeft + mouse |
| `0x006A01D0` | `App_InvalidateClient` | app vtable +0x7C full-client invalidate |

`0x006B4800` is identified as the memory-block lock used by `CBitmap_Lock`,
but was kept at medium confidence (evidence is indirect) and is not renamed in
IDA.

## Why the stock terrain cache failed

`Terrain_UpdateCache` calls `CBitmap_Create` and ignores its result.
`CBitmap_Create` frees the old block first, then allocates through the engine
surface manager. The old stable limit was about 4 MiB (1352x768x4 = 4,153,344
B); 1536x768x4 = 4,718,592 B failed and left handle 0, after which the
rasteriser wrote through a null base. The mod replaces `terrain+0x1C` with a
`VirtualAlloc`-backed CBitmap-compatible surface and pre-clamps camera rects to
the map bounds.

## Source naming policy

`src/` files and their `sub_<EA>` names are deliberately unchanged: claims carry
source hashes and the final gate verifies compiled bytes by address. Renaming a
source file/function would invalidate those claims. The names above are
additive labels in the label DB and IDA, and are available via:

```text
python tools/export/query.py label 0x5EB050
python tools/export/query.py info 0x5EB050
```

The mod report and evidence are in
`D:\Dev\RK\Tools\RK_CameraZoom\docs\report.md`.
