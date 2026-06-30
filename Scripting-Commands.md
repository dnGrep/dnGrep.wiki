Scripting automates most actions available on the dnGrep main window. Scripts can be run from the **Scripts** menu, from the Script Editor, or as a command-line argument.

## About Scripts

Scripts are plain text files with a `.gsc` file extension that use a set of keywords.

Script files are stored in the `Scripts` subfolder of the application data folder:
- Installed version (Program Files): `C:\Users\<username>\AppData\Roaming\dnGREP\Scripts`
- Portable version: the `Scripts` subfolder in the same directory as `dnGREP.exe`

To open the application data folder from within dnGrep, go to **About** > **Application data and logs**.

Save your scripts with the `.gsc` extension in the `Scripts` folder or a subfolder beneath it. The **Scripts** menu on the main window mirrors the subfolder structure you create. Subfolders are included in the script file key, so scripts with the same name can exist in different subfolders. For example, if `testscript.gsc` is in the `Scripts\cpp` folder, its script file key is `cpp\testscript`.

## Creating Scripts

<img src="https://user-images.githubusercontent.com/17227248/204102232-a2025011-1431-4e2b-b911-6052e693a032.png" width="400"/>

To create a new script, go to **Scripts** > **New Script** to open the Script Editor.

Enter commands in the editor. As you type, the editor suggests keywords based on the current context. Keywords must be entered exactly as suggested in the editor and as shown in the tables below. Tooltips in the editor explain how each command or property is used in the application.

- **Ctrl+Space** — Open the command suggestions.
- **Space**, **Enter**, or **Tab** — Accept the suggestion.
- **Esc** — Clear the tooltips.

You may include comments and blank lines in the script. Comment lines begin with `//`.

To include spaces in a command value, enclose the value in double quotes: `set searchfor "apples "`

## Running Scripts

While a script is running, the dnGrep main window remains active. Use the **Cancel** button or the **Cancel script** menu item to stop the script.

If the script contains errors, the script messages window will open automatically.

To confirm that a script has finished, include the `messages` command in your script.

**Run options:**

1. **Scripts menu** — On the main window, open the **Scripts** menu and click a script name below the separator, or browse the submenus.

2. **Run without saving** — Create a new script, enter the commands, then use **Tools** > **Run** in the Script Editor. Close the editor without saving.

3. **Command line** — Use the `/sc`, `-sc`, or `-script` flag followed by the script file key:

   `dnGrep.exe -sc testscript`

   This runs `C:\Users\<username>\AppData\Roaming\dnGREP\Scripts\testscript.gsc`. Any additional command-line arguments are applied before the script runs.

## Command Reference

Script commands take one of three forms:

- **command target value** — for example, `set folder c:\testfiles`
- **command value** — for example, `copyfiles c:\newfolder`
- **command** — for example, `search`

### Commands

| Command | Target | Value | Description |
| --- | :---: | :---: | --- |
| set | X | X | Set a property with a value |
| search | | | Start the search |
| replace | | | Replace matches |
| sort | | | Sort the results with the current sort options |
| report | X | X | Write a report |
| run | X | X | Run an external command |
| include | X | X | Include another script file |
| bookmark | X | X | Use, add, or remove bookmarks |
| resetfilters | | | Reset file filters to their default values |
| undo | | | Undo the last replace operation |
| copyfilenames | | | Copy the file names of the results to the clipboard |
| copyresults | | | Copy the result tree text to the clipboard |
| copyfiles | | X | Copy result files to a new location |
| movefiles | | X | Move result files to a new location |
| deletefiles | | | Delete the result files |
| copy | | X | Copy result files with rename for backup (see notes below) |
| expandfilefilters | | X | Expand or collapse the file filters panel |
| maximizeresults | | X | Maximize or restore the results panel |
| expandresultoptions | | X | Expand or collapse the result options panel |
| messages | | | Show the script messages window when the script finishes |
| exit | | | Close all windows and exit dnGrep |

### Notes

At the start of a script run, the current settings on the main window are the initial conditions. The script must set any properties required for the run. A named bookmark can be used to initialize properties, or you can create a dedicated initialization script and include it in multiple script files.

The `replace` command replaces all matches in all writable files. There is no option for selecting individual matches. In script mode, all message boxes that would appear during a normal run are automatically accepted.

The `movefiles` and `copyfiles` commands stop if they encounter an existing file in the destination directory.

The `deletefiles` command moves files to the Recycle Bin or deletes them permanently, depending on the setting in the Options dialog.

The `copy` command uses a different format from the other commands, with four optional arguments:

`copy -match [pattern] -rename [pattern] -overwrite [True/False] -out [destination]`

The `copy` command is intended for creating file backups before modification, but it can also be used to copy files anywhere with optional renaming. It operates on all files in the current result set.

The `-match` and `-rename` arguments are regular expressions. The match pattern should contain a capture group referenced in the rename pattern, providing flexible renaming options.

The default for `-overwrite` is `false`. The default output directory (`-out`) is the same directory as the source file. The path may be relative or fully qualified.

If the `copy` command cannot copy all files successfully, script execution stops.

### Set Command Properties

| Command | Target | Value | Field name |
| --- | --- | --- | --- |
| set | folder | *path or file* | Folder |
| set | pathtomatch | *pattern* | Patterns to match |
| set | pathtoignore | *pattern* | Patterns to ignore |
| set | searchinarchives | True / False | Search in archives |
| set | patterntype | Regex / Asterisk / Everything | File pattern: Regular expression, Wildcard, Everything |
| set | searchparallel | True / False | Search parallel |
| set | usegitignore | True / False | Use .gitignore |
| set | skipremotecloudstoragefiles | True / False | Skip remote cloud storage files |
| set | encoding | *number* | Encoding: the code page number (see note below) |
| set | filterbyfilesize | No / Yes | All sizes or size range |
| set | sizefrom | *number* | Size lower limit |
| set | sizeto | *number* | Size upper limit |
| set | includesubfolder | True / False | Include subfolders |
| set | maxsubfolderdepth | *number* | Max depth |
| set | includehidden | True / False | Include hidden folders |
| set | includebinary | True / False | Include binary files |
| set | followsymlinks | True / False | Follow symbolic links |
| set | filedatefilter | All / Modified / Created | All dates, Modified, Created |
| set | filetimerange | All / Dates / Minutes / Hours / Days / Weeks / Months / Years | Date from / to, or Past time range |
| set | startdate | *date time* | From date as a string (see note below) |
| set | enddate | *date time* | To date as a string (see note below) |
| set | timerangefrom | *number* | Past lower limit |
| set | timerangeto | *number* | Past upper limit |
| set | hoursfrom | *number* | deprecated, use timerangefrom |
| set | hoursto | *number* | deprecated, use timerangeto |
| set | searchtype | Regex / XPath / PlainText / Fuzzy / Hex | Regular expression, XPath, Text, Fuzzy, Byte |
| set | searchfor | *pattern* | Search for |
| set | replacewith | *text* | Replace with |
| set | global | True / False | Global |
| set | casesensitive | True / False | Case sensitive |
| set | wholeword | True / False | Whole word |
| set | multiline | True / False | Multiline |
| set | dotasnewline | True / False | Dot as newline |
| set | booleanoperators | True / False | Boolean operators |
| set | capturegroupsearch | True / False | Capture group search |
| set | searchinresults | True / False | Search in results |
| set | previewfile | True / False | Preview file |
| set | stopafterfirstmatch | True / False | Stop after first match |
| set | highlightmatches | True / False | Highlight matches |
| set | highlightgroups | True / False | Highlight groups |
| set | showcontextlines | True / False | Show context lines |
| set | contextlinesbefore | *number* | Lines before |
| set | contextlinesafter | *number* | Lines after |
| set | wraptext | True / False | Wrap text |
| set | resultszoom | *number* | Zoom |
| set | sorttype | FileNameDepthFirst | Path and filename, depth first |
| set | sorttype | FileNameBreadthFirst | Path and filename, breadth first |
| set | sorttype | FileNameOnly | File name only |
| set | sorttype | FileTypeAndName | File type and name |
| set | sorttype | Size | File size |
| set | sorttype | Date | Last write time |
| set | sorttype | MatchCount | Match count |
| set | sortdirection | Ascending / Descending | |
| set | reportmode | FullLine / Matches / Groups | Full lines, Matches only, Capture groups only |
| set | fileinformation | True / False | Include file and line information |
| set | trimwhitespace | True / False | Trim whitespace |
| set | uniquevalues | True / False | Filter unique values |
| set | uniquescope | Global / PerFile | Global, Per file |
| set | separatelines | True / False | Show each match or group on a separate line |
| set | listitemseparator | *text* | Separator for multiple matches or groups on a line |

**Encoding**

Set encoding using the [code page](https://en.wikipedia.org/wiki/Code_page) number. Use `65001` for UTF-8, or `-1` for Auto detection. The code page is shown in the file information tooltip on the results tree: `Encoding: Unicode (UTF-8) cp65001`.

**Date and time**

Date time values should use [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatting, though some locale-specific formats may also work:

```text
  YYYY-MM-DD
  YYYY-MM-DDThh:mm:ssZ
  YYYY-MM-DDThh:mm:ss±hh:mm

where:
     YYYY = four-digit year
     MM   = two-digit month (01=January, etc.)
     DD   = two-digit day of month (01 through 31)
     T    = literal "T" to indicate start of the time element
     hh   = two digits of hour (00 through 23) (am/pm NOT allowed)
     mm   = two digits of minute (00 through 59)
     ss   = two digits of second (00 through 59)
     TZD  = time zone designator (Z or +hh:mm or -hh:mm)
```

### run Command

| Command | Target | Value | Description |
| --- | --- | --- | --- |
| run | powershell | *path and file name* | Run a PowerShell script (*.ps1) |
| run | cmd | *path and file name* | Run a batch file (*.bat or *.cmd) |

### include Command

| Command | Target | Value | Description |
| --- | --- | --- | --- |
| include | script | *script key* | Include another script in this script |

The script key is the file name without extension. If the script file is in a subfolder of the `Scripts` folder, include the folder path below `Scripts` in the key. For example, if `testscript.gsc` is in the `Scripts\cpp` folder, the key is `cpp\testscript`.

### report Command

| Command | Target | Value | Description |
| --- | --- | --- | --- |
| report | full | *path and file name* | The full report including the search parameters |
| report | text | *path and file name* | The customizable text-only report |
| report | csv | *path and file name* | The customizable CSV report |

### bookmark Command

| Command | Target | Value | Description |
| --- | --- | --- | --- |
| bookmark | use | *bookmark name* | Apply the named bookmark settings |
| bookmark | add | *bookmark name or empty* | Create a new bookmark with optional name |
| bookmark | addfolder | *bookmark name or empty* | Create a new folder-linked bookmark with optional name |
| bookmark | remove | *bookmark name or empty* | Remove the named bookmark, or the current bookmark if empty |
| bookmark | removefolder | *bookmark name or empty* | Remove the named folder-linked bookmark, or disassociate the folder if empty |

## Validation

In the Script Editor, use **Tools** > **Validate** to check the script. Validation also runs automatically when saving.

<img src="https://user-images.githubusercontent.com/17227248/204103377-fcb65680-fea4-459a-a63f-b607897ef589.png" width="400"/>


