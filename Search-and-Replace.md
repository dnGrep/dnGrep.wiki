# Specifying file criteria
First the directory needs to be selected in the "Search in" field (by clicking browse ["..."] button or utilizing [[shell integration|ShellIntegration]]). 

![](http://dngrep.googlecode.com/hg/Images/search-in-panel.png)


Then file filters need to be set.


![](http://dngrep.googlecode.com/hg/Images/file-filter.png)


Filter panel is accessed by clicking on "filter" icon next by the "search in" path. It contains file-based filters including:
  * File size - limits files including in search by file size
  * File name pattern - when "Files that match" pattern is empty all files are included in search; when "Files to ignore" is not empty files matching the pattern are ignored; pattern can be provided as either [[regular expression|RegularExpressions]] or a "unix-style" asterisk pattern (e.g. `te[a-z]t-fil?.*`); multiple patterns can be provided, separated by semi-colon or comma
  * Subfolder - when selected files in subfolders are included in search
  * Hidden folders - when selected files in hidden subfolders are included in search
  * Binary files - when selected binary files are included in the search
  * Encoding - can be used to specify file encoding; default value is "Auto detection"


Note: If search pattern is not provided and "Allow searching for file name only" is enabled (see [Options]), application will search for file names only and will not search file body.


# Specifying search criteria
Once the file criteria are specified three search methods become available for file search: plain text, regex (regular expressions), and XPath.Each of these methods has its benefits and drawbacks:
  * Plain text: plain text search is the fastest option however it does not provide the flexibility that regular expressions offer.
  * [[Regular Expressions|RegularExpressions]]: regular expression search is not as fast as plain text search, however it allows for the use of patterns and wild-cards
  * [XPath]: xpath is an XML query language; it will not work with regular non-XML files
  * [Phonetic]: phonetic search is an approximate search used when exact spelling of a search term is not know


In additional to the four methods, three additional options are available for plain text, regex, and phonetic searches: case sensitive, multiline, and whole word. Multiline option allows to match multiple lines in the search pattern. When enabled with regex mode, Multiline option will be used in [[regular expressions|RegularExpressions]] engine. Match dot as new line option is also available in regex mode.


Next, enter search pattern in the "Search for" field. 


*Hint*: Use "Test" to test out regular expression patterns.


# Performing search
Initial search is performed by clicking "Search" button.

![](http://dngrep.googlecode.com/hg/Images/search-button.png)

Once the initial search is complete, the search button will change to "Advance Search" allowing to search within results. In this mode, only files returned in the previous search will be used for searching.

![](http://dngrep.googlecode.com/hg/Images/search-in-results.png)

# Performing replace
To perform replace a search has to be performed first. Once the search is complete and the new text is entered in the "Replace with" field, the "Replace" button will become enabled. For regular expression replacement refer to [[Regular Expressions|RegularExpressions]] section. For XPath replacement refer to [XPath] section.


After the replace the results of the replace can be rolled back using "[Undo]" button.


# Working with Search Results


Search result tree will show all matched strings highlighted in yellow. Use "Show results in context" property in [Options] to show several lines above and below the matched line for context. 


*Hint*: Result tree supports dragging file name and matched line directly into a text editor. Dragging file name onto a text editor would open the file and dragging matched line would copy the line.