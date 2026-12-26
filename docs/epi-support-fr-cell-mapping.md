# Epi Support Fr Cell Mapping

Mapping between some cells of an [`EpiSupportFr`](epi-support-fr.md) and the corresponding text in the inscribed surface.

- `location`\* (`string`): the location of the mapped text in the ideal grid of the inscribed surface. This is one or more spreadsheet-like coordinates, as for the `location` of [[`EpiSupportFr`](epi-support-fr.md)](epi-support-fr.md).
- `headText` (`string`): the initial portion of the text covered by this fragment, used for a more human-friendly reference (e.g. `dis manibus`...).
- `headTextLoc` (`string`): the location of the first character of the text covered by this fragment with reference to the inscription. This is typically a Cadmus location, e.g. `1.3@4` meaning line 1, token 3, 4th character; but it could be anything, or just omitted, especially when you have no text in the database.
- `tailText` (`string`): the final portion of the text covered by this fragment, used for a more human-friendly reference (e.g. ...`vale`).
- `tailTextLoc` (`string`): the location of the last character of the text covered by this fragment with reference to the inscription. This is typically a Cadmus location, e.g. `2.4@2` meaning line 2, token 4, 2nd character; but it could be anything, or just omitted, especially when you have no text in the database.
