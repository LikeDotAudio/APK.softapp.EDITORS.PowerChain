# Architecture — EDITORS.PowerChain

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/app.js` | screen and inspector |
| `js/powerChainModel.js` | circuits, loads, audit, sample |
| `js/powerRollup.js` | load, heat and weight rules |
| `js/powerChainSvg.js` | the single-line drawing |
| `js/partTypes.js`, `js/bimLibraryPicker.js` | BIM parts |
| `js/ifc/` | IFC writer and reader |
| `js/softappLink.js` | CAD bridge and Discovered table |

## Flow

A block gives circuits and loads. The part types come from the BIM API. The roll-up derives the figures on each redraw.

## Tests

`npm test` runs node's test runner. Tests in `test/` with real part files in `test/fixtures/parts/`.
