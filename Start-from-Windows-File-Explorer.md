Run dnGrep from the Start button, or from a right-click menu on Windows File Explorer. 

The original Windows File Explorer menu runs on Windows 10, or on the secondary context menu on Windows 11. 

![](https://github.com/dnGrep/dnGrep/wiki/Images/shell-menu.png)

The new Windows File Explorer menu runs only on Windows 11 and appears on the main context menu.

![](https://github.com/dnGrep/dnGrep/wiki/Images/shell-menu-new.png)


To enable this option, check the desired menu under "Show dnGrep in the right-click menu of Windows Explorer" in the [[Options]] window.


<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-general.png" width="800"/>


*Note*: in order to enable or disable the original context menu, dnGrep has to be run as the Administrator user - right click on application icon and select "Run As Administrator". Once application has been registered, the application can continue to run under default privileges.

For the new Windows 11 context menu, dnGrep must _not_ be running as Administrator, it can only be registered under an individual user. If the computer and dnGrep are shared by multiple users, each user must register the context menu. The dnGrep installer will only register the context menu for the user running the installation.

With the Windows 11 context menu, you can select one or more folders or files to search from Windows Explorer.  

With the original context menu, selecting multiple folders will start an instance of dnGrep for each unless the 'Reuse existing window (single instance)' option is set. When the single instance option is set, you can select multiple folders in Windows Explorer and start a single dnGrep window with those folders as the search path.

If the reuse existing window (single instance) option is set, then only one instance of dnGrep will run. If you try to start a second window from the Start Menu or Windows Explorer, the running window will be brought to the front.

If the Forward search folder to existing window options is set, then when starting a second dnGrep from Windows Explorer, the search path in the running dnGrep window will be changed to the selected folder or folders.