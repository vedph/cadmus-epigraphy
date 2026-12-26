# Epi Support Fr

A physical fragment of a broken epigraphic material support.

- `id`\* (`string`): the unique fragment identifier (e.g. `A`). This is unique in the context of its part.
- `shelfmark` (`string`): the shelfmark number for this fragment.
- `isLost` (`boolean`): true if this fragment was lost.
- `size` (🧱 [`PhysicalSize`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md)): the fragment's size.
- `rowCount` (`short`): the count of rows in the ideal grid overlaid as a bounding rectangle over the inscription.
- `columnCount` (`short`): the count of columns of the ideal grid overlaid as a bounding rectangle over the inscription.
- `location` (`string`): the location. This is represented by one or more spreadsheet-like coordinates (e.g. A1) separated by spaces, each corresponding to a grid's cell. Usually their order reflects the reading order of the remnant text.
- `cellMappings` (🧱 [`EpiSupportFrCellMapping[]`](epi-support-fr-cell-mapping.md)): the cell mappings.
- `note` (`string`): a short free text note about this fragment.
