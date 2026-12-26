# Epi Text Area

The area including the text of an inscription, whether it has been prepared for this purpose, or it was just used without preparation. For instance, this corresponds to Italian terms like campo and specchio, with their various sub-types (campo aperto, specchio, specchio di corredo, specchio aggiunto, specchio rupestre, and the like).

- `eid` (`string`): the optional entity ID for this area.
- `type`\* (`string`): the area type.
- `layout` (`string`): the layout (e.g. 2-columns, sparse lines, etc.).
- `size` (🧱 [`PhysicalSize`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md)): the area size.
- `features` (`string[]`): the area features.
- `frameType` (`string`): the type of the frame, when there is any.
- `frameDescription` (`string`): the frame description.
- `note` (`string`): an optional short note about the area.
