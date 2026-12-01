## Specifying File Criteria

First, select the directory to search by clicking the browse (`…`) button in the **Search in** field, dragging and dropping a folder onto the dnGrep window, or [[starting from Windows File Explorer|Start-from-Windows-File-Explorer]].

To search multiple folders at once, separate the paths with a comma or semicolon:
`C:\repos\dnGrep;C:\repos\AvalonEdit`

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-in-panel.png)

Next, set the file filters. The filter panel is accessed by clicking the expander button below the **Folder** path field.

![](https://github.com/dnGrep/dnGrep/wiki/Images/file-filter.png)

The filter panel contains the following file-based filters:

- **File size** — Restricts the search to files within a specified size range.
- **Include subfolders** — When enabled, files in subfolders are included in the search.
- **Max Depth** — Sets the maximum folder depth to search.
- **Include hidden folders** — When enabled, files in hidden subfolders are included.
- **Include binary files** — When enabled, binary files are included in the search.
- **Follow symbolic links** — When enabled, the search follows symbolic links to additional directories.
- **Date and time range** — Filters files by creation time or last-modified time.
- **Pattern type** — Sets whether the **Patterns to match** and **Patterns to exclude** fields use Regular expression, Wildcard pattern, or Everything (the last option is shown only if [[Everything|https://www.voidtools.com/]] is installed).
- **Filter** — Select a [[filter file|File-Filters]] to exclude files by path or pattern.
- **Use .gitignore** (shown only if [[Git|https://git-scm.com/]] is installed) — Excludes files and folders as specified in `.gitignore`.
- **Skip remote cloud storage files** — Skips OneDrive and similar cloud-backed files.
- **Search parallel** — Enables or disables multi-threaded searching. To limit the threads or the memory used by large files, see [[Search Options|Search-Options]].
- **Encoding** — Specifies the file encoding to use. Defaults to "Auto detection".

> **Note:** If no search pattern is provided and **Allow searching for file name only** is enabled (see [[Options]]), dnGrep will search filenames only and will not search file contents.

## Specifying Search Criteria

Five search modes are available:

- **Text** — Plain text search. The fastest option, but without the flexibility of patterns.
- **[[Regular Expressions|Regular-Expressions]]** — Pattern-based search using regex syntax. More flexible than plain text, though slightly slower.
- **[[XPath]]** — An XML query language. Only works with valid XML files.
- **[[Fuzzy|Fuzzy-Search]]** — Approximate string matching useful when the exact spelling of a search term is unknown.
- **[[Byte|Byte-Search-and-Binary-Files]]** — Search for a specific sequence of bytes in binary or text files.

The following additional options modify search behavior for some search types:

- **Global** — When enabled, returns all matches in each file. When disabled, dnGrep stops after the first match in each file, which can significantly speed up searches when you only need to know whether a file contains a match. This option applies to Regular Expression and Text searches; it is not used for XPath, Fuzzy, or Byte searches. (Global search is not a feature of the .NET regular expression engine; dnGrep implements it separately.)
- **Multiline** — Allows the search pattern to span multiple lines. In regex mode, this enables the multiline flag in the [[regular expressions|Regular-Expressions]] engine.
- **Match dot as newline** — Also known as "Singleline", this regex option treats the entire file as a single string, so a dot (`.`) matches any character including newlines.
- **[[Boolean operators|Boolean-operators]]** — Enables searching for multiple patterns simultaneously.
- **[[Capture group search|Capture-Group-Search]]** — Allows part of the filename to be used within the search pattern.

Enter your search pattern in the **Search for** field.

> **Tip:** Use the **Test Expression** button to test and refine regular expression patterns before running a full search.

## Performing a Search

Click the **Search** button to run a full search.

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-button.png)

The drop-down arrow on the **Search** button provides additional modes: stop after the first match, or pause after a configurable number of matches. The pause threshold is set in the Options dialog.

Once an initial search is complete, a **Search in results** checkbox appears. Enabling it restricts the next search to only the files returned by the previous search.

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-in-results.png)

## Working with Search Results

All matched strings are highlighted in the results tree. Use the **Show context lines** option below the results panel, or in [[Options]], to display a configurable number of lines above and below each matched line for context.

**Keyboard navigation:**
- **F3** / **Shift+F3** — Move to the next match / first match in the next file.
- **F4** / **Shift+F4** — Move to the previous match / last match in the previous file.

Use the **Sort** button to sort results, selecting from the options in the drop-down portion of the split button.

> **Tip:** The results tree supports drag and drop into a text editor. Dragging a filename opens the file in the editor; dragging a matched line copies that line into the editor.
