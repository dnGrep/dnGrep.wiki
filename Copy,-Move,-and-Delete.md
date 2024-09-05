These options control how the Copy, Move and Delete commands work from the main window or when called from a script.

Copy, Move, and Delete for files in archives: these options to choose what happens to files in archives on Copy, Move, and Delete commands. Previously when the user selects one of these commands, for a file in an archive dnGrep will Copy, Move, or Delete the entire archive. Those options are still available, but no longer the default options. For the Copy and Move commands, dnGrep will extract and copy the files with matches to the new location. For the Delete command, dnGrep will do nothing with the file or the archive.

Note that dnGrep will extract files from archives, but it does not modify or rewrite archives.

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-files.png" width="800"/>
