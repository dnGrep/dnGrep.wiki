The "Search in archives" option uses the 7-Zip engine to search inside many compressed formats (for example: `7z`, `zip`, `jar`, `rar`). dnGrep searches the file hierarchy inside archives and will also search archives nested inside other archives (recursive search).

How files are handled
- When showing files in the Search Results panel, dnGrep extracts files into memory (not to disk).
- To display a file in the Preview window, dnGrep extracts the file to a temporary folder on disk.

Performance notes
- Solid-compressed archives (for example, some 7z and RAR archives) can be much slower to search — often orders of magnitude slower. If you create archives that you plan to search frequently, disable the solid option or use a non-solid compression format. For a large solid archive with many files, it may be worth extracting and recompressing it in a non-solid format for faster repeated searches.
- When searching large or solid archives, use a file type filter and keep `Include binary files` enabled. If you disable `Include binary files`, dnGrep must extract each file in the archive into memory to determine whether it is binary, which can greatly increase work. A file filter reduces the number of files that must be extracted and checked.

Limitations and behavior
- The `Include subfolders` and `Max depth` filters do not apply inside archives — dnGrep searches the entire archive.
- dnGrep treats archives as read-only and does not support modifying files inside archives.

Searching for archive files themselves
dnGrep normally treats archives like folders, not standalone files. To find archive files as files (for example, to list all `.zip` files on disk):
1. In the Options dialog, remove the file extension (for example, `zip`) from the list of archive file types.
2. Add the extension (for example, `*.zip`) to the file filter.
3. Clear the search text (so you search by file rather than file contents).

See the [[Options|Archive-and-Plugin-Options]] page for details on configuring archive file types.

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-in-panel.png)
