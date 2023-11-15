On the dnGrep main window are three input inputs to exclude or ignore files in the search: the 'Patterns to exclude', the `Filter` selector, and 'Use .gitignore'. There is a fourth option: add a `dnGrep.ignore` file to the root of the search path.

If the search is in a git repository and `Use .gitignore` is checked, then dnGrep will skip all the files and folders excluded in .gitignore.

The 'Patterns to exclude', filter files set in the `Filter` selector, and 'dnGrep.ignore' all use the same syntax to specify files and folders to exclude. To use filter files:

1) Add a file named 'dnGrep.ignore' to the starting folder of your search.  The filters in this file will be applied to that folder and its subfolders.
2) Create one or more filter files with the .ignore extension and put them in dnGrep "Filters" folder: C:\Users\\_username_\AppData\Roaming\dnGREP\Filters for the installed version, or the Filters subfolder under the dnGrep application folder for the portable zip version. Select a filter file to apply to the search with the selector on the dnGrep main window. The filters in this file will be applied to all folders in the search and will be saved in the dnGrep settings and bookmarks.  It will be reused on all searches until it is unselected.

When multiple filters are used, all of the filters all will be combined.

The filter file may contain regular expressions, or wildcard expressions, or both. The filter expressions are the same as you would put in the 'Patterns to exclude' box: regular expressions or wildcard expressions that match files or folders to exclude.
 
The syntax of the filter files:
- The `#` symbol identifies a comment. It may be used at the start of the line or after a filter expression.
- A line starting with `[regex]` or `[regular expression]` identifies that the following lines are regular expressions.
- A line starting with `[wildcard]` or `[asterisk]` identifies that the following lines are wildcard expressions. This is the default if the expression type is not specified.
- Put one expression on each line of the file.
- You may switch expression types as many times as you want.

For example, this filter file will exclude the 'obj' and 'bin' folders and their subfolders:
```
# filter obj and bin folders
[wildcard]
\obj\*
\bin\*
```
