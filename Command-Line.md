It is possible to launch dnGREP search from a command line.

`dnGrep [arguments]`

**Any arguments not specified will default to the last saved user settings.**

There are two formats: the older, simple format without flags, and the new format with flag options.  Do not mix the two formats.  

The old format, which has one or two arguments without flags: the first argument is the folder to search, the second the regular expression to search for.  Example:

`dnGrep [folderPath] [searchFor]`  
`dnGrep "C:\Program Files\dnGrep\" t\\w*t`

The new format, with flags.  When using the flag options, you may use any combination of arguments from the list below. Example:

`dnGrep /f "C:\Program Files\dnGrep\" /pm *.txt;*.xml /s t\w*t /st Regex`  


Arguments:

/sc [scriptName]  
-sc [scriptName]  
-script [scriptName]  
    Runs the script identified by the script name.  The script file must be in the Scripts folder, and the script name is the file name without the .gsc extension. See [[Scripts|Scripting-Commands]] for more information. Do not use the -script argument with other arguments other than -exit.

/f [folderPath]  
-f [folderPath]  
-folder [folderPath]  
    Sets the folder path to search.  May be a comma or semi-colon separated list of folder paths.  

/pm [pattern]  
-pm [pattern]  
-pathToMatch [pattern]  
    Sets the file name pattern to match files in the search path. May be a comma or semi-colon separated list of patterns.  

/pi [pattern]  
-pi [pattern]  
-pathToIgnore [pattern]  
    Sets the file or directory name pattern to exclude files or folders in the search path. May be a comma or semi-colon separated list of patterns.  

/pt [type]  
-pt [type]  
-patternType [type]  
    Sets the type of match and ignore pattern - must be one of: Asterisk, Regex, or Everything (if the Everything search tool is installed).  

/s [searchFor]  
-s [searchFor]  
-searchFor [searchFor]  
    Sets the pattern or text to search for within the set of files.  When this argument is set, the search will be run automatically.  

/st [type]  
-st [type]  
-searchType [type]  
    Sets the type of search - must be one of: PlainText, Regex, XPath, or Soundex.  

/cs [True/False]  
-cs [True/False]  
-caseSensitive [True/False]  
    Sets case sensitive search flag - True or False.  

/ww [True/False]  
-ww [True/False]  
-wholeWord [True/False]  
    Sets the whole word search flag - True or False.  

/ml [True/False]  
-ml [True/False]  
-multiline [True/False]  
    Sets the multiline search flag - True or False.  

/dn [True/False]  
-dn [True/False]  
-dotAsNewline [True/False]  
    Sets the dot as newline search flag - True or False.  

/bo [True/False]  
-bo [True/False]  
-booleanOperators [True/False]  
    Sets the Boolean operators search flag - True or False.  

/rm [mode]  
-rm [mode]  
-reportMode [mode]  
    Sets the report output mode for regular expression reports - must be one of: "FullLine", "Matches", or "Groups".  

/fi [True/False]  
-fi [True/False]  
-fileInformation [True/False]  
    Sets flag to include file and line information in the report output – True or False.  

/trim [True/False]  
-trim [True/False]  
-trimWhitespace [True/False]  
    Sets flag to trim whitespace in the report output – True or False.  

/unique [True/False]  
-unique [True/False]  
-uniqueValues [True/False]  
    Sets flag to output unique match or group values in the regular expression report output – True or False.  

/scope [scope]  
-scope [scope]  
-uniqueScope [scope]  
    Sets flag to set the scope of unique values in the regular expression report output – must be one of: "Global" or "PerFile".  

/sl [True/False]  
-sl [True/False]  
-separateLines [True/False]  
    Sets flag to output each match or group on a separate line in the regular expression report output – True or False.  

/sep [separator character or text]  
-sep [separator character or text]  
-listItemSeparator [separator character or text]  
    Sets the character or string to separate list items on a line in the report output.  

/rpt [filePath]  
-rpt [filePath]  
-report [filePath]  
    Create results file in report format after search is complete.  

/txt [filePath]  
-txt [filePath]  
-text [filePath]  
    Create results file in text format after search is complete.  

/csv [filePath]  
-csv [filePath]  
    Create results file in CSV format after search is complete.  

/x  
-x  
-exit  
    Exit dnGrep after command line operations are complete.  

