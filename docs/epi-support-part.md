# Epi Support Part

Epigraphic support.

🔑 `it.vedph.epigraphy.support`

- `material`\* (`string`): the support's material.
- `objectType` (`string`): the type of the support object (e.g. column, frame, window, etc.).
- `features` (`string[]`): the support features, like in situ, indoor, damnatio, etc.
- `size` (🧱 [`PhysicalSize`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md)): the support's size.
- `textAreas` (🧱 [`EpiTextArea[]`](epi-text-area.md)): the text areas present in the support.
- `counts` (🧱 [`DecoratedCount[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/decorated-count.md)): decorated counts for this support. These can be used to provide counts for support-related things like rows, columns, etc.
- `note` (`string`): a generic note about the support.

## Thesauri

- `material`: 📚 `epi-support-materials`
- `objectType`: 📚 `epi-support-object-types`
- `features`: 📚 `epi-support-features`
- `size.tag`: 📚 `physical-size-tags`
- `size.w.unit`: 📚 `physical-size-units`
- `size.w.tag`: 📚 `physical-size-dim-tags`
- `size.h.unit`: 📚 `physical-size-units`
- `size.h.tag`: 📚 `physical-size-dim-tags`
- `size.d.unit`: 📚 `physical-size-units`
- `size.d.tag`: 📚 `physical-size-dim-tags`
- `textAreas.type`: 📚 `epi-support-text-area-types`
- `textAreas.layout`: 📚 `epi-support-text-area-layouts`
- `textAreas.features`: 📚 `epi-support-text-area-features`
- `textAreas.frameType`: 📚 `epi-support-text-area-frame-types`
- `textAreas.size.tag`: 📚 `physical-size-tags`
- `textAreas.size.w.unit`: 📚 `physical-size-units`
- `textAreas.size.w.tag`: 📚 `physical-size-dim-tags`
- `textAreas.size.h.unit`: 📚 `physical-size-units`
- `textAreas.size.h.tag`: 📚 `physical-size-dim-tags`
- `textAreas.size.d.unit`: 📚 `physical-size-units`
- `textAreas.size.d.tag`: 📚 `physical-size-dim-tags`
- `counts.id`: 📚 `epi-support-count-types`
- `counts.tag`: 📚 `epi-support-count-tags`

## Model History

### Old Model 2 (v5)

- material\* (`string` 📚 `epi-support-materials`)
- originalFn (`string` 📚 `epi-support-functions`)
- currentFn (`string` 📚 `epi-support-functions`)
- originalType (`string` 📚 `epi-support-types`)
- currentType (`string` 📚 `epi-support-types`)
- objectType (`string` 📚 `epi-support-object-types`)
- inSitu (`boolean`)
- indoor (`boolean`)
- supportSize (🧱 [PhysicalSize](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md)):
  - tag (string 📚 `physical-size-tags`)
  - w (🧱 [PhysicalDimension](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-dimension.md)):
    - value\* (number)
    - unit\* (string 📚 `physical-size-units`)
    - tag (string 📚 `physical-size-dim-tags`)
  - h (🧱 [PhysicalDimension](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-dimension.md))
  - d (🧱 [PhysicalDimension](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-dimension.md))
  - note (`string`)
- hasField (`boolean`)
- fieldSize (🧱 [PhysicalSize](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md))
- hasMirror (`boolean`)
- mirrorSize (🧱 [PhysicalSize](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md))
- hasFrame (`boolean`)
- frame (`string`)
- counts (🧱 [DecoratedCount[]](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/decorated-count.md), 📚 `epi-support-count-types`): e.g. rows, columns, etc.
- features (📚 `epi-support-features`): e.g. ruling, etc.
- hasDamnatio (`boolean`)
- note (`string`, 5000)

👉 Migration from old model 2 (v5) to current model (v6):

- `inSitu`, `indoor`, `hasDamnatio` => `features` (must be in thesaurus)
- `hasFrame`: remove
- `hasField`: remove
- `fieldSize`: add `EpiTextArea`:
  - `type`=corresponding to campo
  - `size`=`fieldSize`
- `hasMirror`: remove
- `mirrorSize`: add `EpiTextArea`:
  - `type`=corresponding to specchio
  - `size`=`mirrorSize`
  - `frameType`=`frame` if single word, else `frameDescription`=`frame`
- `supportSize`: rename in `size`.

### Old Model 1

🔑 `it.vedph.epigraphy.support.old`.

- material\* (`string` 📚 `epi-support-materials`)
- originalFn (`string` 📚 `epi-support-functions`)
- currentFn (`string` 📚 `epi-support-functions`)
- objectType (`string` 📚 `epi-support-object-types`)
- supportType (`string` 📚 `epi-support-types`)
- indoor (`boolean`)
- size (`PhysicalSize`):
  - tag (string 📚 `physical-size-tags`)
  - w (`PhysicalDimension`):
    - value\* (number)
    - unit\* (string 📚 `physical-size-units`)
    - tag (string 📚 `physical-size-dim-tags`)
  - h (`PhysicalDimension`)
  - d (`PhysicalDimension`)
  - note (`string`)
- state (`string` 📚 `epi-support-states`)
- lastSeen (`date`)
