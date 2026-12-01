This page describes techniques you can use to optimize search performance in dnGrep.

dnGrep does not build indexes of files or file contents, but you can use Everything to index files — see [Using Everything](#using-everything) below.

## Use File Filters to Reduce Scope

The single most important thing you can do is use file filters to reduce the number of files dnGrep has to search.

Here is a practical example. When searching the dnGrep source code on a development machine, the git repository contains intermediate build files and build output — about 15,500 files in total. But only 513 `*.cs` source files are actually relevant. By filtering on file type and excluding directories such as `.git`, `bin`, and `obj`, dnGrep finds and searches all 513 files in under 2 seconds.

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/search-filters.png" width="900"/>

Practical tips for filtering:

- **Filter by file type** using **Patterns to match** rather than searching all files.
- If you must search all file types, use **Patterns to exclude** to exclude known-unwanted types.
- **Exclude directories** explicitly (as in the example above) to avoid walking directory trees you know won't contain relevant files. See [File Filters](https://github.com/dnGrep/dnGrep/wiki/File-Filters) for all available exclusion options.
- **Search multiple specific folders** by entering them in the **Folders** field, separated by a comma or semicolon. This lets you target several subdirectories directly rather than starting from a higher-level directory that contains many irrelevant paths. See the [[Search Window|Search-Window]] page for details.
- Avoid starting searches from a drive root or a very broad directory — for example, searching for all `*.txt` files on `C:\`. For wide searches like this, use [Everything](https://www.voidtools.com/). Everything indexes your files, and dnGrep can query that index to locate files across many directories almost instantly. The benefit is most pronounced in wide, drive-level searches; for more targeted directory trees, dnGrep alone is nearly as fast.

## Using Everything

To use Everything, install version 1.4 or 1.5a and select the **Everything** radio button in dnGrep to change the search type. Note that you will need to use [Everything search syntax](https://www.voidtools.com/support/everything/searching/) in the search field. Everything version 1.5 can also create [file content indexes](https://www.voidtools.com/forum/viewtopic.php?f=12&t=9793), but that feature is not currently supported in dnGrep.

## Parallel Search

Enable **Search parallel** to process multiple files on separate threads simultaneously. Windows will use as many threads as possible while keeping some free for other processes. If parallel searching causes your machine to slow down, you can reduce the number of threads in the Options dialog — though you cannot increase beyond the system default.
Enable **Search parallel** to process multiple files on separate threads simultaneously. Windows will use as many threads as possible while keeping some free for other processes. If parallel searching slows your machine, you can lower the number of threads in the Options dialog, but you cannot raise it above the system default. See [[Search Options|Search-Options]].

### Memory use

When searching very large files in parallel, dnGrep holds back large files until others finish, so they are not all loaded at once. To use less memory, lower the **Memory limit for files searched in parallel** in the Options dialog. Searches of very large files may then be slower. To use more memory for speed, raise the limit or select **No fixed limit**. See [[Search Options|Search-Options]].

## Filter Efficiency

Most filters retrieve file metadata without opening the files themselves, but a few must read part of the file to evaluate the filter condition:

- **Include binary files** (unchecked) — When this option is disabled, dnGrep opens every file to test whether it is binary. If you are already filtering by specific file types in **Patterns to match**, you can leave this enabled — you already know whether those types are binary.
- **Encoding: Auto detection** — Reads part of each file to detect the encoding. If you know the encoding of the files you are searching, selecting it explicitly saves a small amount of time per file. However, it is easy to get wrong when files use mixed encodings, so leaving this set to **Auto detection** is recommended in most cases.
- **Use .gitignore** — Useful for excluding files, but slower than explicit directory exclusions. dnGrep must locate the `.gitignore` file and build an exclusion list from it. This works best when searching from the root of a single git repository, and can be slow when searching across multiple repositories.
- **Skip remote cloud storage files** — If left unchecked when searching a cloud-backed drive such as OneDrive, performance can be severely impacted. OneDrive replaces many local files with placeholders; searching them forces each file to be downloaded from the cloud before it can be read.

## Archives

When searching inside archives, avoid [solid](https://en.wikipedia.org/wiki/Solid_compression) archives (some `.7z` and `.rar` archives are created solid). Extracting files from a solid archive is very slow. If you need to search a solid archive repeatedly, it is worth extracting all its files to a folder and searching those directly, or re-archiving in a non-solid format.

Files in archives are extracted to memory when they are small enough, and to a temporary file when they are larger. Raise **Extract archive files to memory up to (MB)** in the Options dialog for faster searches if you have plenty of memory, or lower it to use less. See [[Search Options|Search-Options]].

## Document Plugins (PDF, Word, Excel, etc.)

Searches across document formats such as PDF, Word, Excel, and OpenDocument are slower because dnGrep must extract plain text from each document before searching it. Enable the [[Plugin Cache|Plugin-Cache]] to avoid re-extracting text on every search.

## Global Flag

If you only need to know which files contain a match — rather than finding every match within each file — uncheck the **Global** flag below the search pattern. This tells dnGrep to stop searching each file after the first match is found, which can significantly speed up searches, especially in large files.