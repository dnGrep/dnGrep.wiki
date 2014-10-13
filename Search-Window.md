Search window is the main application window.

![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/top-menu.png)


The top panel includes "[Undo]" button (enabled after replace is performed), "[Options]" button, and "About" button.

![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/search-in-panel.png)

"Search in" field specifies directory, file, or multiple files that will be searched in. Use browse ("...") button to select directory or files; type the path in the text field or drag directory/files from Windows Explorer.

*Hint*: When "search in" field is empty and directory path is in the clipboard, directory in the clipboard would be selected when browse ("...") button is clicked.

*Note*: When one or multiple files are selected for search "File match pattern" is going to be ignored.

![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/search-panel.png)

Search panel contains primary search criteria including search type:
  * Regex - [RegularЕxpressions Regular expression] search
  * XPath - [XPath] search (XML files only)
  * Text - Plain text search
  * [Phonetic] - approximate text search


"Case sensitive" options enables to select whether case sensitive matching should be used when searching in plain text as well as regex mode. 
Note: Searching would take more time when case sensitive option is disabled.


"Multiline" option allows to match multiple lines in the search pattern. When enabled with regex mode, Multiline option will be used in [RegularЕxpressions regular expressions] engine.


"Whole word" options will limit matches to whole words.


"Match dot as newline" options is the same as "Singleline" options in regex. If set dot (.) will match any character including new line.

![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/file-filter.png)

Filter panel contains file-based filters including:
  * File size - limits files including in search by file size
  * File name pattern - when "Files that match" pattern is empty all files are included in search; when "Files to ignore" is not empty files matching the pattern are ignored; pattern can be provided as either [RegularЕxpressions regular expression] or a "unix-style" asterisk pattern (e.g. `te[a-z]t-fil?.*`); multiple patterns can be provided, separated by semi-colon or comma; [shebang](http://en.wikipedia.org/wiki/Shebang_(Unix)) style filter can be provided when search unix scripts (e.g. `#!python;#!sh`)
  * Subfolders - when selected files in subfolders are included in search
  * Hidden folders - when selected files in hidden subfolders are included in search
  * Binary files - when selected binary files are included in the search
  * Encoding - can be used to specify file encoding; default value is "Auto detection"


![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/search-results.png)


"Bookmarks" button is used to create a new bookmark or open an existing bookmark (see [Bookmarks] section for more details) 


"Search" button starts search process. Search can be stopped at any time by clicking on "Cancel" button. "Search" button contains a nested "Search in results" button which becomes available after an initial search (see [SearchReplace Search/Replace] section for more details).


"Replace" button starts replace process. Replace can be stopped at any time by clicking on "Cancel" button. "Undo" can be used once replace is complete to rollback any changes (see [Undo] section for more details).

![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/other-actions.png)


">>" (custom actions) button contains a number of advance actions including "Copy files", "Move files", "Delete files", "File names to clipboard", and "Save as CSV"  (see Custom Actions section for more details).

![](https://raw.githubusercontent.com/dnGrep/dnGrep/master/Images/status-bar.png)


Status bar indicates search/replace progress as well as the number of files matched and the time it took to perform the search/replace.