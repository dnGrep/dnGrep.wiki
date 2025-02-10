The Directories section allows you to move the settings and log files to different directories. 

The main reasons for moving the settings and log files are:
- Allow users of the zip file installation to move the settings and log directories out of the application directories.
- Move the settings to a location where they can be backed up, such as a git repo or cloud drive.

It could also be used to share configuration on different computers, but there is no provision for local overrides.

There are two paths, one for all the settings files and a second for log files. The 'Application configuration and data' path is used for the settings file, bookmarks file, theme files (.xaml), syntax highlight files (.xshd), script files, and filter files.  

It is recommended to create directories exclusively for dnGrep files and avoid mixing them with other data.

If you choose to move either directory, dnGrep will create a file "dnGrep.config.xml" in the default directory that contains the paths to the new directories.

When changing the directories:
- If the new directory already contains dnGrep files, they will be backed up in a zip file before the current instance of dnGrep starts using it. 
- The application will ask if you want to copy the existing files to the new location. If you choose Yes, the application will ask which file to keep for each file with conflicts.
- Files will be left in the old directory. This and the zip backup allow you to merge changes within conflicting files. You can delete them when no longer needed.
- dnGrep will reload all settings from the new configuration directory to synchronize with the new configuration.

