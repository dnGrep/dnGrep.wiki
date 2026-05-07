The **Search in archives** option uses the 7-Zip engine to search inside 7z, zip, jar, rar, and many other archive formats. dnGrep searches the full file hierarchy within an archive and will recursively search archives nested inside other archives.

## How files are extracted

During a search, dnGrep extracts files into memory rather than to disk. However, when you preview a file in the Preview window, it is extracted to a temporary folder on disk.

## Performance: solid vs. non-solid archives

[Solid](https://en.wikipedia.org/wiki/Solid_compression) archives (7z and RAR) can be up to 1000x slower to search than non-solid archives. If you are creating archives that you intend to search:

- Disable the solid option when creating 7z or RAR archives, or use a different compression format.
- If you already have a large solid archive that you will search repeatedly, it is worth the time to expand it and recompress it in a non-solid format.

## Binary file handling in archives

In general, use a file type filter and keep the `Include binary files` option <u>enabled</u> when searching large or solid archives. When binary file exclusion is enabled, dnGrep must extract every file in the archive to memory just to determine whether it is binary — which is costly. Using a file type filter reduces the number of files extracted by skipping known binary file types upfront.

## Folder depth filters

> **Note:** The `Include subfolders` and `Max depth` filters do not apply to archive searches — the entire archive is always searched.

## Archives are read-only

dnGrep treats archives as read-only and does not support modifying files inside an archive.

## Searching for archive files themselves

By default, dnGrep treats archives like folders rather than standalone files. To find archive files as files — for example, to list all `.zip` files on disk — follow these steps:

1. In the Options dialog, remove the file extension (for example, `zip`) from the list of archive file types.
2. Add the extension as a file filter (for example, `*.zip`).
3. Clear the search text so that dnGrep searches by filename rather than file contents.

See the [[Options|Archive-and-Plugin-Options]] section for details on configuring archive file types.

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-in-panel.png)
