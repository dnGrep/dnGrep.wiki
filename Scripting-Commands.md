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

| Command | Target | Value |
| --- | --- | --- |
| set | folder | *path or file* |


<img src="https://user-images.githubusercontent.com/17227248/204103377-fcb65680-fea4-459a-a63f-b607897ef589.png" width="400"/>


