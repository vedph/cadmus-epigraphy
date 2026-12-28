# Cadmus Epigraphy

- parts:
  - [EpiScriptsPart](docs/epi-scripts.md)
  - [EpiSupportPart](docs/epi-support.md)
  - [EpiFormulaPatternsPart](docs/epi-formula-patterns.md)
  - [EpiSignsPart](docs/epi-signs.md)
  - [EpiSupportFrrPart](docs/epi-support-frr.md)
  - [EpiTechniquePart](docs/epi-technique.md)
- fragments:
  - [EpiLigaturesLayerFragment](docs/fr.epi-ligatures.md)

These libraries include some essential epigraphic components for Cadmus. The components will be reused in a wider context.

For instance, an inscription item might include parts like:

(a) general:

- `ExternalIdsPart`: all the IDs linked to the item.
- `MetadataPart`: general purpose metadata.
- `AssertedLocationsPart`: geographical location(s).
- `AssertedToponymsPart`: toponym(s).
- `HistoricalDatePart`: date.
- [EpiSupportPart](docs/epi-support.md)
- [EpiSupportFrrPart](docs/epi-support-frr.md)
- [EpiScriptsPart](docs/epi-scripts.md)
- [EpiSignsPart](docs/epi-signs.md)
- [EpiTechniquePart](docs/epi-technique.md)

(b) classification:

- `CategoriesPart`: general thematic tags from some taxonomy.
- `IndexKeywordsPart`: multiple-language keywords which can be grouped under several sections ("indexes").

(c) comment:

- `CommentPart`: generic comment.
- `NotePart`: free text note. Might be useful for redactional purposes.

(d) references:

- `DocReferencesPart`: short documentary references.
- `BibliographyPart`.

(e) text:

- `TokenTextPart`: text or a part of it when required.
- layer of `ApparatusLayerFragment`'s: critical apparatus.
- layer of `OrthographyLayerFragment`'s: annotate and categorize linguistic phenomena reflected in orthography.
- layer of `CommentLayerFragment`'s: comment specific words of the text.
- layer of [EpiLigaturesLayerFragment](./docs/fr.epi-ligatures.md)'s: annotate ligatures across 2 or more letters.
- layer of `ChronologyLayerFragment`'s: annotate dates on specific dateable expressions.

Also, you might want to add epigraphic formula items, having an [EpiFormulaPatternsPart](docs/epi-formula-patterns.md) to describe its patterns, and other generic parts for its metadata, categories, keywords, datation, etc.

🐋 Before creating Docker images, ensure you have a buildx builder instance running that supports multi-arch and that you have run `buildnpub.ps1` publishing NuGet packages:

```sh
docker buildx create --use --name multi-arch-builder || docker buildx use multi-arch-builder
docker buildx inspect --bootstrap
```

Also, be sure to have run `buildnpub.ps1` for both local and remote NuGet feeds, so that the .NET CLI can restore all dependencies.

```sh
docker buildx build --platform linux/amd64,linux/arm64 -t vedph2020/cadmus-epigraphy-api:3.0.0 -t vedph2020/cadmus-epigraphy-api:latest --push .
```
