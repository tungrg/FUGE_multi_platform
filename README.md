# FuGrade for multiple platforms

[Open FuGrade Web](https://tungrg.github.io/fugrade/).

FuGrade Web is a browser editor for unprotected FuGrade gradebooks. It opens
`.fg` and XML files, edits grades and comments, and downloads a new `.fg`.
Use **Try an example** to explore the editor with fictional students.

Open a single class to import or export CSV and Excel. Spreadsheet import
updates matching roll numbers and adds new students while preserving rows
and columns absent from the spreadsheet. A blank grade cell clears that mark.
Use `Roll` and `Student` as the first two column headers.

The web editor runs locally in the browser. Serve only the files in [docs](docs/)
when deploying it. The site does not use the Windows binaries or the XML files
in the repository root.

## Compatibility

The editor validates the `TeacherGrade` XML structure and accepts the legacy
web editor's unprotected `.fg` representation. It preserves the loaded XML
tree, including unrecognized elements, and uses XML nil values for cleared
grades. Password-protected gradebooks are unsupported in the web editor.
The browser round trip has been checked with synthetic gradebooks.
Compatibility with the original Windows application still needs an
unprotected file exported by that application.

For local development, serve the web directory with
`python3 -m http.server --directory docs` and open
[localhost:8000](http://localhost:8000/).
