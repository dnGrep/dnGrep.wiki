The Search window is the main application window.

The menu at the top of the window includes "[[Undo]]" button (enabled after replace is performed), "[[Options]]" button, [[Bookmarks]] button, and "About" button.

![](https://github.com/dnGrep/dnGrep/wiki/Images/top-menu.png)

## Where to search

"Search in" section specifies the folder, file, or multiple folders/files that will be searched. \
Use browse ("…") button to select a folder or files, or type the path in the text field.  \
To search multiple folders or files, separate the paths with a comma or semi-colon. 

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-in-panel.png)

***Tip***:  When "search in" field is empty and directory path is in the clipboard, directory in the clipboard would be selected when browse ("…") button is clicked.

***Tip***:  You can use Windows wildcards (* and ?) in the "Folder" field to filter sub-folders or files (in the last path segment only).  For example, c:\results\log* will search only sub-folders with a name starting with "log".

File and folder name filters - when "Paths to match" pattern is empty all files are included in search. \
Use a filter pattern to select one or more file types to search.  \
When "Paths to ignore" is not empty files or folders matching the pattern are ignored. 

The pattern can be provided as either a Windosw-style asterisk pattern or [[regular expression|Regular-Expressions]] (e.g. `te[a-z]t-fil?.*`). Switch between asterisk patterns or regex patter using the selector in the file filters panel. \
 Multiple patterns can be provided, separated by semicolon or comma; [[shebang|http://en.wikipedia.org/wiki/Shebang_(Unix)]] style filter can be provided when search unix scripts (e.g. `#!python;#!sh`)

*Note*: When one or multiple files are selected for search in the "Folder" field, the "Paths to match" field will be ignored.

"Search in archives" - select to search inside archive files (ZIP, RAR, 7z, and more).

## Filter files

Click the "More…" button to show more file filters, in addition to the path and file extension filters.

![](https://github.com/dnGrep/dnGrep/wiki/Images/file-filter.png)

Filter panel contains file-based filters including:
  * File size - limits files including in search by filesize
  * Subfolders - when selected files in subfolders are included in search
  * Max Depth - the maximum depth of folders to search
  * Hidden folders - when selected files in hidden subfolders are included in search
  * Binary files - when selected binary files are included in the search
  * Follow symbolic links - when selected, the file search will follow the links to additional directories
  * Date and time range - by file creation time or last modified time
  * Use .gitignore (shown if [[git|https://git-scm.com/]] is installed) - excludes files and folders as specified in .gitignore
  * Encoding - can be used to specify file encoding; default value is "Auto detection"
  * Patten type - Regex, Asterisk pattern, or Everything (shown if [[Everything|https://www.voidtools.com/]] is installed) applies to the "Paths to match" and "Paths to ignore" fields.
  * Search parallel - enables or disables multi-threaded searches.

## What to search for

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-panel.png)

Search panel contains primary search criteria including search type:
  * Regex - [[Regular expression|Regular-Expressions]] search
  * XPath - [[XPath]] search (XML files only)
  * Text - Plain text search
  * [[Phonetic]] - approximate text search


"Bookmarks" buttons are used to create a new bookmark or associate the current search folder with a bookmark (see [[Bookmarks]] section for more details) 
  
"Search for" - enter text, regular expressions, or XPath queries

"Replace with" - enter the text to use in the replace operation

Search panel contains options to modify the search:
  * Case sensitive options enables to select whether case sensitive matching should be used when searching in plain text as well as regex mode. 
  * Whole word option will limit matches to whole words.
  * Multiline option allows to match multiple lines in the search pattern. When enabled with regex mode, Multiline option will be used in [[regular expressions|Regular-Expressions]] engine.
  * Match dot as newline option is the same as "Singleline" option in regex. If set dot (.) will match any character including new line.
  * [[Boolean operators|Boolean-operators]] option will combine multiple search patterns for Regex and Text searches. 
  * [[Capture group search|Capture-Group-Search]] option allows using part of the file name in the search pattern.

***Tip***:  if you leave the "Search for" field empty, dnGrep will find and list all the files that match the file filter criteria. \
There is an [[option|Result-Panel-Customization]] to enable/disable this feature.

## Search Results

"Search" button starts search process. Search can be stopped at any time by clicking on "Cancel" button. \
Once a search has been run, a "Search in results" check box becomes available to limit the next search to just those result files.

The results are shown in a tree - expand the file node to see the results in context (context lines are grayed). \
The line numbers are shown on the left, and breaks in the line numbering are separated with a horizontal line.  

The __F3__ and __F4__ keys will move to the next and previous matches in the results.

If the "Preview file" option is enabled, selecting a file or line from a file will open the file in the [[Preview Window|Preview-Window]].

![](https://github.com/dnGrep/dnGrep/wiki/Images/search-results.png)


"Replace" button starts replace process (see [[Search/Replace|Search-and-Replace]] section for more details). \
"Undo" can be used once replace is complete to rollback any changes (see [[Undo]] section for more details).


<img src="https://github.com/dnGrep/dnGrep/wiki/Images/sort-results.png" width="380">

Once a search is complete, sort the results using the "Sort" button. \
The split "Sort" button provides several options for sorting the results.

![](https://github.com/dnGrep/dnGrep/wiki/Images/other-actions.png)

The "More" button contains a number of additional actions including "Copy files", "Move files", "Delete files", "File names to clipboard", and "Save results"  (see [[Custom Actions section|Custom-Actions]] for more details).


![](https://github.com/dnGrep/dnGrep/wiki/Images/results-tree-options.png)

Below the results panel there is an expandable panel to customize the results. \
Click the expander button to hide or show the panel.  Options include:
  * Highlight matches - enable or disable highlighting the match text background.
  * Show context lines - enable or disable showing extra lines before and after the matched line. Changes to this option will be applied in the next search.
  * Zoom - adjust the text size in the results panel.

Status bar indicates search/replace progress as well as the number of files matched and the time it took to perform the search/replace.
  
