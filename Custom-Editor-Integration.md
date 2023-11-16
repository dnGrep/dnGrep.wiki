When enabled, custom editor can be used to open files returned during search.  The Compare application can be used to compare two or three files from the results window.

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-apps.png" width="800"/>

### Custom editor
This field should contain a full path to a text editor such as Notepad, Notepad++, Vim or VS Code.

#### Arguments
This field should contain any optional command line arguments. Special keywords may be used to pass in the file name and line number.
  * %file - will be replaced with the full path to a matched file
  * %page - will be replaced with the page number (PDF files only!)
  * %line - will be replaced with line number (if applicable)
  * %pattern - will be replaced with search pattern
  * %match - will be replaced with the first matched text on the line
  * %column - will be replaced with the column number of the first matched text on the line

The selector contains preconfigured settings for some popular editors. Some example command lines:

gvim:
+/"%match" +%line %file

notepad++:
-n%line -c%column %file

VSCode:
-r -g %file:%line:%column

#### Escape quotes option
The %match option will be filled with the first matching text on the line. If the matching text contains quotes, the quotes will usually need to be escaped with a backslash like this \" for the custom editor to read the argument. This option is enabled by default but can be disabled in the Options dialog if it is a problem for your custom editor.

### Compare application
This field should contain a full path to a comparison application such as WinMerge, Beyond Compare, or KDiff3. When configured, you can select two or three files in the results list, right click, and then choose "Compare files' from the context menu. dnGrep will start the compare application with the selected files. You can also configure additional arguments - check your compare application documentation for additional command line arguments you may want to use.