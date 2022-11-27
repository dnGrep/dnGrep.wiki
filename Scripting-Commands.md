Scripting is a way to automate most of the actions on the dnGrep main window.

Scripts may be run from the "Script" menu or from a command line argument.

Scripts are simple text files with a .gsc file extension using a set of keywords.  Script files are stored in the "Scripts" subdirectory of the application data folder.  If dnGrep is installed in the Program Files folder, then the application data folder is C:\Users\_username_\AppData\Roaming\dnGREP.  If dnGrep is installed in another location or run as a portable application, the application data folder is the same directory where dnGREP.exe is located.  When running dnGrep, open the application data folder from the About - Application data and logs menu.

Create a new script using the Scripts - New Script menu item and the Script Editor window will open. Enter commands in the script. The editor will suggest keywords based on the current context.  Comment lines begin with `//` and blank lines are allowed.

<img src="https://user-images.githubusercontent.com/17227248/204102232-a2025011-1431-4e2b-b911-6052e693a032.png" width="400"/>

Script commands take one of three forms:
- **command target value**, for example, `set folder c:\testfiles`
- **command value**, for example, `copyfiles c:\newfolder`
- **command**, for example, `search`

The complete list of dnGrep script commands:

| Command | Target | Value | Description |
| --- | :---: | :---: | --- |
| set | X | X | set a property with a value |
| search | | | start the search |
| replace | | | replace matches |
| sort | | | sort the results with the current sort options |
| report | X | X | write a report |
| run | X | X | run an external command |
| include | | X | include another script file in this script |
| bookmark | X | X | use, add, or remove bookmarks |
| resetfilters | | | change file filters to back to their default values |
| undo | | | undo the last replace operation |
| copyfilenames | | | copy the file names of the results to the clipboard |
| copyresults | | | copy the result tree text to the clipboard |
| copyfiles | | X | copy result files to a new location |
| movefiles | | X | move results files to a new location |
| deletefiles | | | delete the result files |
| expandfilefilters | | X | expand or collapse the file filters panel |
| maximizeresults | | X | maximize or restore the results panel |
| expandresultoptions | | X | expand or collapse the result options panel |
| messages | | | show the script messages window at the conclusion of the script run |
| exit | | | close all windows and exit dnGrep |

Set command targets and values:

| Command | Target | Value | Field Name |
| --- | --- | --- | --- |
| set | folder | *path or file* | Folder |
| set | pathtomatch | *pattern* | Patterns to match |
| set | pathtoignore | *pattern | Patterns to ignore |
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
| set | filetimerange | All / Dates / Hours | Date from / to, or Past hours |
| set | startdate | *date time* | From date as a string (see note below) |
| set | enddate | *date time* | To date as a string (see note below) |
| set | hoursfrom | *number* | Past lower limit |
| set | hoursto | *number* | Past upper limit |
| set | searchtype | Regex / XPath / PlainText / Soundex / Hex | Regular expression, XPath, Text, Phonetic, Byte |
| set | searchfor | *pattern* | Search for |
| set | replacewith | *text* | Replace with |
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
|| sorttype | FileNameBreadthFirst| Path and filename, breadth first |
|| sorttype | FileNameOnly | File name only |
|| sorttype | FileTypeAndName | File type and name |
|| sorttype | Size | File size |
|| sorttype | Date | Last write time |
|| sorttype | MatchCount | Match count |
| set | sortdirection | Ascending / Descending | |
| set | reportmode | FullLine / Matches / Groups | Full lines, Matches only, Capture groups only |
| set | fileinformation | True / False | Include file and line information |
| set | trimwhitespace | True / False | Trim whitespace |
| set | uniquevalues | True / False | Filter unique values |
| set | uniquescope | Global / PerFile | Global, Per file |
| set | separatelines | True / False | Show each match or group on a separate line |
| set | listitemseparator | *text* | Separator for multiple matches or groups on a line |

**Notes:**

Encoding is set using the [Code Page](https://en.wikipedia.org/wiki/Code_page). Set the Encoding value to `65001` for UTF-8, or `-1` for Auto detection. In dnGrep, the code page is shown in the file information tooltip on the results tree: `Encoding: Unicode (UTF-8) cp65001`. 

Date time values should use [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatting, but some date time formats for your locale may also work.  
~~~text
  YYYY-MM-DD
  YYYY-MM-DDThh:mm:ss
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
~~~

<img src="https://user-images.githubusercontent.com/17227248/204103377-fcb65680-fea4-459a-a63f-b607897ef589.png" width="400"/>


