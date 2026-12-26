# Epi Support Frr Part

Description of the fragments of an epigraphic support.

🔑 `it.vedph.epigraphy.support-frr`

- `fragments`\* (🧱 [`EpiSupportFr[]`](epi-support-fr.md)): the fragments.

## Thesauri

- `fragments.size.tag`: 📚 `physical-size-tags`
- `fragments.size.w.unit`: 📚 `physical-size-units`
- `fragments.size.w.tag`: 📚 `physical-size-dim-tags`
- `fragments.size.h.unit`: 📚 `physical-size-units`
- `fragments.size.h.tag`: 📚 `physical-size-dim-tags`
- `fragments.size.d.unit`: 📚 `physical-size-units`
- `fragments.size.d.tag`: 📚 `physical-size-dim-tags`
- 📚 `physical-grid-presets`: the preset sizes of the grid used to edit `fragments.location`, `fragments.rowCount` and `fragments.columnCount`.

## Location

Apart from generic metadata, the fragment model location is based on an ideal grid overlaid as a bounding rectangle over the reconstructed surface of the material support. This is a traditional approach for representing the approximate location of fragments on the reconstructed support; for instance, Manzella 1987 fig.205 uses a fixed 3x3 grid and names each resulting cell with a letter from A to I: ABC in the first row, DEF in the second, GHI in the third. Once defined these grid coordinates, the fragments layout can be defined with these letters, e.g. AEC means that the fragment covers the first cell of the first row, the second cell of the second row, and the third cell of the first row, assuming that this 3x3 grid is overlaid on top of the integral surface of the inscription.

In our model, we prefer a more flexible approach, where you can freely define the grid size, and then use alphanumeric coordinates to locate each cell, like in a spreadsheet. So, the model has the rows and columns count defining the grid's size, and a location with one or more coordinates.

> 💡 You can refer to the bricks demo page for the physical grid component to play with a UI representing this model at <https://cadmus-bricks-v3.fusi-soft.com/mat/physical-grid>.
