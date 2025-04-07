The Keyboard Shortcuts dialog allows you to identify keyboard shortcuts for dnGrep commands and customize those shortcuts. 

Open the Keyboard Shortcuts dialog from the Settings - Keyboard menu.

To set a keyboard shortcut:
- Select the command in the top list
- Click in the Press shortcut keys text box
- Press the key combination you want to use
- Note if the key combination is already used, re-assigning the keys will remove it from the previous command
- Click Assign to apply this key combination to the selected command

To remove a keyboard shortcut:
- Select the command in the top list
- Click Remove to un-assign the key combination

### Key Contexts

You can reuse shortcut keys in different contexts, depending on what window and control has input focus. In dnGrep there are six contexts for keyboard shortcuts:
- Main dnGrep window
- Replace window
- Bookmarks window
- Script editor
- Preview window
- Text input boxes

You can customize the keyboard shortcuts in the first four window contexts, but the Preview window and Text input shortcuts are fixed. 

### Preview window shortcuts

| Command | Shortcut |
| --- | --- |
| Copy | Ctrl+C |
| Find | Ctrl+F |
| Find Next | F3 |
| Find Previous | Shift+F3|
| Close Find | Esc |

### Text input shortcuts
| Command | Shortcut |
| --- | --- |
| Cut| Ctrl+X |
| Copy | Ctrl+C |
| Paste| Ctrl+V |
| Make Uppercase | Ctrl+Shift+U |
| Make Lowercase | Ctrl+U |

### Customizable Contexts and Commands

The table below lists all commands for the four customizable contexts.

The **F1** key is reserved for the Help command.

You can't assign the following keys as part of a keyboard shortcut:

> Enter, Tab, Caps Lock, NumLock,     
> PrntScn, ScrLk, Pause/Break,     
> The Windows logo key, the Application (menu) key,      
> Insert, Backspace, or Clear on the numeric keypad,     
> The Ctrl+Alt+Delete key combination,     
> Key combinations that are defined in the global Windows context.     

These keys cannot be used alone, but can be used in combination with Ctrl, Shift and/or Alt:
> Home, End, PgUp, PgDn, the Arrow keys, the letter keys     

Below are all the dnGrep commands, by context. Most commands are associated with a menu item, context menu item or button, but some are invoked only through the keyboard shortcut.

| Window | Button or Menu Label | Command | Default Key | Notes |
| --- | --- | --- | --- | --- |
| Main | Open | `OpenFiles` |  | Open selected files with their Windows default application |
| Main | Notepad++ | `OpenWith_Notepad++` |  | Sample for 'Open with' custom editor |
| Main | Open containing folder | `OpenContainingFolder` |  |  |
| Main | Rename file | `RenameFile` |  |  |
| Main | Copy files | `CopyFiles` |  |  |
| Main | Move files | `MoveFiles` |  |  |
| Main | Delete files | `DeleteFiles` |  |  |
| Main | Move files to Recycle Bin | `RecycleFiles` |  |  |
| Main | Make writable | `MakeWritable` |  |  |
| Main | Show Explorer Menu | `OpenExplorerMenu` |  |  |
| Main | Show file properties | `ShowFileProperties` |  |  |
| Main | Compare files | `CompareFiles` |  |  |
| Main | Copy file names | `CopyFileNames` |  |  |
| Main | Copy full file paths | `CopyFullFilePaths` |  |  |
| Main | Copy lines of text | `CopyGrepLines` |  |  |
| Main | Exclude from results | `ExcludeFiles` | Delete |  |
| Main | Next match | `NextLine` | F3 |  |
| Main | Next file | `NextFile` | Shift+F3 |  |
| Main | Previous match | `PreviousLine` | F4 |  |
| Main | Previous file | `PreviousFile` | Shift+F4 |  |
| Main | Expand all | `ExpandAll` | F6 |  |
| Main | Collapse all | `CollapseAll` | Shift+F6 |  |
| Main | Reset zoom | `ResetZoom` |  | Reset zoom of the results tree |
| Main |  | `Copy` | Control+C | Calls `CopyGrepLines` or `CopyFileNames` depending on selection context |
| Main |  | `SelectAll` | Control+A | Select all files in results tree |
| Main |  | `SelectToStart` | Control+Home | Select from current position to start in results tree |
| Main |  | `SelectToEnd` | Control+End | Selct from current postion to end in the results tree |
| Main | Reload | `ReloadTheme` | Control+F5 |  |
| Main |  | `ToggleFileOptions` | Alt+E | Opens or closes the file options expanding panel |
| Main |  | `ToggleResultsMaximize` | F7 | Maximizes or restores the results tree |
| Main | Undo | `Undo` |  | Undo the last replace operation |
| Main | Personalize | `Personalization` |  | Toggle personalization settings on or off |
| Main | Options | `Options` | F8 |  |
| Main | Keyboard | `KeyboardOptions` | F9 |  |
| Main | New script | `NewScript` |  |  |
| Main | Edit script | `EditScript` |  |  |
| Main | Cancel script | `CancelScript` |  |  |
| Main | _sample_ | `RunScript_sample` |  | Example for running a script from the Scripts menu |
| Main | Bookmarks | `OpenBookmarksWindow` |  |  |
| Main | Check for updates | `CheckForUpdates` |  |  |
| Main | Application data | `OpenAppData` |  |  |
| Main | Application logs | `OpenAppLogs` |  |  |
| Main | About dnGrep | `About` |  |  |
| Main |  | `BrowseFolder` |  | Open the dialog to set the search folder |
| Main | Search | `Search` |  |  |
| Main | Stop after first match | `SearchAndStop` |  |  |
| Main | Pause after first match | `SearchAndPause` |  |  |
| Main | Replace | `Replace` |  |  |
| Main | Sort | `Sort` |  |  |
| Main | Cancel | `Cancel` | Escape |  |
| Main | Pause | `PauseResume` |  |  |
| Main | Copy file names | `CopyToClipboard` |  |  |
| Main | Copy file names with match count | `CopyFilesWithCounts` |  |  |
| Main | Copy results | `CopyMatchingLines` |  |  |
| Main | Report | `SaveReport` |  |  |
| Main | Text results | `SaveTextResults` |  |  |
| Main | CSV results | `SaveCsvResults` |  |  |
| Main | Report options | `ReportOptions` |  |  |
| Main | Highlight matches | `Highlights` |  |  |
| Main | Test expression | `TestExpression` |  |  |
| Main |  | `BookmarkAdd` |  | Set bookmark from current settings: the **Star** button |
| Main |  | `FolderBookmarkAdd` |  | Associate a folder with a bookmark: the **Plus** button |
| Main | Reset filters | `ResetOptions` |  |  |
| | | | | |
| Replace Text | Replace in all files | `ReplaceAll` | F10 |  |
| Replace Text | Previous file | `PrevFile` | Control+PageUp |  |
| Replace Text | Next file | `NextFile` | Control+PageDown |  |
| Replace Text | Replace in file | `ReplaceAllInFile` | Control+A |  |
| Replace Text | Undo file | `UndoFile` | Control+T |  |
| Replace Text | Previous | `PrevMatch` | Control+Left |  |
| Replace Text | Next | `NextMatch` | Control+Right |  |
| Replace Text | Replace | `ReplaceMatch` | Control+R |  |
| Replace Text | Undo | `UndoMatch` | Control+U |  |
| Replace Text | Open file compare | `ExternalDiff` |  |  |
| | | | | |
| Bookmarks | Add | `Add` |  |  |
| Bookmarks | Edit | `Edit` |  |  |
| Bookmarks | Duplicate | `Duplicate` |  |  |
| Bookmarks | Delete | `Delete` |  |  |
| Bookmarks | Use | `UseBookmark` | Control+B |  |
| Bookmarks | Move to top | `MoveToTop` | Shift+Alt+Up | Move the selected row to the top of the Bookmarks list |
| Bookmarks | Move up | `MoveUp` | Alt+Up | Move the selected row to up in the Bookmarks list |
| Bookmarks | Move down | `MoveDown` | Alt+Down | Move the selected row down in the Bookmarks list |
| Bookmarks | Move to bottom | `MoveToBottom` | Shift+Alt+Down | Move the selected row to the bottom of the Bookmarks list |
| | | | | |
| Script Editor | New | `New` | Control+N |  |
| Script Editor | Save | `Save` | Control+S |  |
| Script Editor | Save as | `SaveAs` | Control+Shift+S |  |
| Script Editor | Close | `Close` | Control+W |  |
| Script Editor | Undo | `Undo` | Control+Z |  |
| Script Editor | Redo | `Redo` | Control+Y |  |
| Script Editor | Cut | `Cut` | Control+X |  |
| Script Editor | Copy | `Copy` | Control+C |  |
| Script Editor | Paste | `Paste` | Control+V |  |
| Script Editor | Delete | `Delete` | Delete |  |
| Script Editor | Delete line | `DeleteLine` | Control+D |  |
| Script Editor | Move selected lines up | `MoveLinesUp` | Alt+Up |  |
| Script Editor | Move selected lines down | `MoveLinesDown` | Alt+Down |  |
| Script Editor | Suggest | `Suggest` | Control+Space |  |
| Script Editor | Validate | `Validate` | Control+L |  |
| Script Editor | Run script | `Run` | Control+R |  |
