## Search Options

### Enable autocomplete in text input boxes
The autocomplete feature sometimes gets in the way. You can disable it here.

### Number of matches to auto stop search
The main window Search button has an option to stop after the number of matches set here. 

### Number of matches to auto pause search
The main window Search button has an option to pause the search after the number of matches set here. 

### Maximum number of parallel searches
﻿The default number of parallel searches is set to utilize however many threads the underlying scheduler provides. This option is used to set a fixed limit on how many concurrent tasks will be used. This means you can decrease the number, but default (No fixed limit) will always use a many as can be scheduled. Use this option if dnGrep is impacting the performance of other applications. If you are interested, a log message has been added to the dnGrep log file to record how many parallel tasks were used in the search. 

### After searching set the input focus
Two options, the keyboard focus goes to the Results Tree or the "Search for" input text box.

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-results.png" width="800"/>

## Search results

### Enable sticky scroll in the Results tree
If a file has many lines with matches, the file node in the tree will scroll off the top as you scroll or step through the matches in the file and you lose visibility of the file context. With this option enabled, a copy of the file node will stick to the top of the results tree so it remains visible. The copy of the file node isn't collapsible and has a limited context menu. This is like sticky scrolling in Visual Studio and Visual Studio Code.

### Sort results automatically when search completes
When checked, dnGrep will automatically sort the results when the search completes. The default is off, and the results are sorted only when the Sort button is clicked, or the sort options are changed.

### Maximize results panel on search
When set, this option will expand the results panel and hide the file filters panel to show the greatest number of files in the results. 

### Show files with search errors in the results
When search files dnGrep may not be able to read all files in the search paths due to permissions, file protections, encryption, locked files, and files with no searchable text. When this option is set, those files will be shown in the search results with the error message. When not set, those errors will be shown in the dnGrep error log.  

### Show file path in results panel
When checked the search results would include folder path along with file name:

![](https://github.com/dnGrep/dnGrep/wiki/Images/results-with-path.png)

### Show result lines in context
When checked the search results would include X lines before and Y lines after matched line to see the context. Black lines are the matched lines and gray lines are the context lines:

![](https://github.com/dnGrep/dnGrep/wiki/Images/context-lines.png)

### List files using the file name pattern when the Search for field is empty
By default, if search pattern is not provided Search and Replace buttons are going to be disabled. When this option is checked, however, the Search button will become enabled even if the search pattern is not provided. When search is performed in this mode with search pattern empty the application will search for file names only and will not search file body.

### Show results tree expanded
When checked search results tree would always be shown in expanded state. This can be very slow for a large number of files, or with large files.

### Show additional details about the matches found
When checked the results will show more details about the number of matches and number of matched lines.  There may be some performance impact depending on file size.

### Show file info tooltips
When checked files in the results panel will display a tooltip with file name, file type, encoding, size and last modified date.

### Byte search result line length
This option sets the number of bytes shown on each line of the results when searching in "byte" mode.

### In the preview window, ask before loading files larger than
Use this option to configure the large file warning in the Preview window. Set the limit of file size in KB that will trigger asking if you want to open the file. Default is 4MB.

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-history.png" width="800"/>

## History Lists
Specify the number of items to retain in the drop-down lists.

### Clear old searches
The system maintains a list of past search patterns as well as past search folders. These lists can be accessed by clicking a drop down arrow next to the appropriate field. Clicking this button clears these lists.
  
