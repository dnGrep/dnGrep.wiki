dnGrep provides four options for excluding files and folders from a search. Three are available on the main window: the **Patterns to exclude** field, the **Filter** selector, and **Use .gitignore**. The fourth option is to add a `dnGrep.ignore` file to the root of the search path.

### Use .gitignore

If the search is in a Git repository and **Use .gitignore** is checked, dnGrep will skip all files and folders listed in `.gitignore`.

### Filter Files

The **Patterns to exclude** field, the **Filter** selector, and `dnGrep.ignore` all use the same syntax to specify files and folders to exclude.

There are two ways to use filter files:

1. **dnGrep.ignore** — Add a file named `dnGrep.ignore` to the starting folder of your search. The filters in this file are applied to that folder and all of its subfolders.

2. **Named filter files** — Create one or more filter files with the `.ignore` extension and place them in the dnGrep **Filters** folder:
   - Installed version: `C:\Users\<username>\AppData\Roaming\dnGREP\Filters`
   - Portable version: the `Filters` subfolder under the dnGrep application folder

   Select a filter file using the **Filter** selector on the main window. The filters are applied to all folders in the search, and the selection is saved in the dnGrep settings and bookmarks — it remains active for all searches until deselected.

When multiple filters are active, they are all combined.

### Filter Syntax

Filter files may contain regular expressions, wildcard expressions, or both. The expressions work the same as those entered in the **Patterns to exclude** field — they match the files or folders to exclude.

Syntax rules:

- `#` marks a comment. It may appear at the start of a line or after a filter expression.
- A line starting with `[regex]` or `[regular expression]` indicates that the lines that follow are regular expressions.
- A line starting with `[wildcard]` or `[asterisk]` indicates that the lines that follow are wildcard expressions. Wildcard is the default if no type is specified.
- Place one expression per line.
- You may switch between expression types as many times as needed.

For example, the following filter file excludes the `obj` and `bin` folders and their subfolders:

```
# filter obj and bin folders
[wildcard]
\obj\*
\bin\*
```
