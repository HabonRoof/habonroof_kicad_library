# HabonRoof KiCad libraries

Standalone repository: https://github.com/HabonRoof/habonroof_kicad_library

These libraries are maintained separately from the nixietube_clock project.

Imported from the current user's OneDrive `habonroof_kicad_library` and
`KiCad_Library` folders. The two sources remain separate because identically
named assets can differ. Original source folders are unchanged.

## Formats and Git storage

- Symbols (`.kicad_sym`) and footprints (`.pretty/*.kicad_mod`) are saved by
  KiCad 9.0.7 in its native format and stored in ordinary Git.
- Legacy KiCad `.mod` footprint libraries are converted to `.pretty` libraries.
  Legacy `.lib` symbol libraries are converted only when there is no existing
  `.kicad_sym` counterpart; the modern counterpart takes precedence.
- STEP and VRML 3D models (`.step`, `.stp`, `.wrl`) are stored with Git LFS.
  These are model interchange formats usable by KiCad, not EDA library formats.
- Eagle/other EDA files, AutoCAD drawings, archives, backups, presentation files,
  and nested Git metadata are excluded. Model attribution files are retained.
- Standalone footprints are grouped into `footprints.pretty` under their original
  directory. KiCad 9 conversion was verified locally; KiCad 10 was not tested.

## Checkout

Install Git LFS before cloning. For an existing checkout:

```sh
git lfs install --local
git lfs pull
```

LFS objects are uploaded by the pre-push hook when commits are pushed. The import
itself does not publish files or rewrite repository history. Identical model
contents share LFS objects even when retained at multiple paths.

## KiCad configuration

The `nixietube_clock` repository supplies project-specific library tables that
reference this repository as a sibling checkout. Open the clock `.kicad_pro`
files to use those tables; no global table changes are needed. Other projects
can register the desired `.kicad_sym` files and `.pretty` directories in KiCad's
Manage Symbol/Footprint Libraries.
Keep the original library nicknames used by existing designs. In particular,
`habonroof_kicad_library` and `KiCad_Library` point to their respective
`footprints.pretty` directories; the legacy `mynixies`, `nixiemisc`, and
`nixies-us` footprint nicknames now point to converted `.pretty` directories
inside `Eagle-and-KiCAD-Nixie-Libs-master`.

See `import-report.json` for source counts and conversions, and
`validation-report.json` for final format counts and unresolved 3D references.

## Import validation

The imported copy contains 13 symbol libraries, 787 footprints, and 4,002 model
files. Every model was SHA-256 compared with its source. The models occupy
1,577,159,934 bytes at their retained paths; their 1,980 unique contents total
784,758,403 bytes before any server-side accounting.

375 footprint files used the legacy `${KISYS3DMOD}` variable; these references
now use `${KICAD9_3DMODEL_DIR}` and resolve against the installed KiCad 9 standard
3D model directory. Keep that variable configured when using a different KiCad
installation.

Known issue: both copies of `LED_5730` reference
`${KIPRJMOD}/lib/3d/LED_5730.wrl`, which is absent from the source libraries and
this project. The footprints remain usable, but that model cannot be displayed
until the missing file is supplied or its model reference is replaced.

## Shared clock-project symbols

`habonroof_kicad_library/Johnson_Symbol_Lib.kicad_sym` also contains
`DFPlayer_Mini`, recovered from the embedded `Johnson:DFPlayer_Mini` symbol in
`nixietube_clock/hardware/main_board_v092/main_board.kicad_sch`. Its default
footprint is `johnson:DFPlayer_mini`. The clock projects map the legacy `Johnson`
symbol nickname to this same library and `johnson` to
`KiCad_Library/footprints.pretty`. The import reports above describe the initial
import; subsequent edits are tracked in Git history.

## U8 / L2 footprint origins

The shared `VSON-10-HR-DLA` (clock U8) and `Murata_201612E` (clock L2)
footprint origins are at the center of their F.Fab body outlines. Geometry was
translated uniformly; pad numbers, sizes, orientations, layers, and relative
spacing are unchanged. KiCad 9.0.7 loaded both corrected footprints and verified
all 12 pads.

| Footprint | Old body center, front-side local coordinates (mm) | New body center |
| --- | --- | --- |
| `VSON-10-HR-DLA` | `(0.02, -2.002949)` | `(0, 0)` |
| `Murata_201612E` | `(0, -1.3)` | `(0, 0)` |

Existing boards with the old origin need placement compensation when updating
these footprints from the library. Account for footprint rotation and board
side, preserve absolute pad coordinates, and check routing/DRC afterward.
This library edit does not update or move components on existing boards.
