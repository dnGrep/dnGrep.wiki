## Search Options

### Enable autocomplete in text input boxes
Autocomplete can sometimes get in the way. Clear this option to turn it off.

### Ignore control characters when detecting binary files
When this option is set, dnGrep ignores control characters when determining whether a file is binary. This can be useful when searching files that contain control characters but are not actually binary files.

### Search for text strings in binary files, detecting the encoding automatically
When this option is set, dnGrep will search for text strings in binary files. This can be useful when searching for text that may be embedded in binary files. See [Search in binary files](Search-in-Binary-Files) for more information.

### Number of matches to auto stop search
The Search button on the main window has an option to stop the search after the number of matches set here.

### Number of matches to auto pause search
The Search button on the main window has an option to pause the search after the number of matches set here.

### Maximum number of parallel searches
By default, dnGrep uses as many threads as the system scheduler provides (**No fixed limit**). To set a fixed limit on the number of concurrent searches, clear **No fixed limit** and move the slider. You can only lower the number, never raise it above the default. Use this option if dnGrep is slowing other applications. The dnGrep log file records how many parallel tasks each search used.

### Memory limit for files searched in parallel
When **Search parallel** is on, dnGrep estimates how much memory each file needs and holds back large files until other files finish. This keeps many large files from being loaded at once. The limit is set as a percent of the installed memory, from 1% to 75%. The default is 25%. The box shows the number of MB the percentage works out to.

- A lower limit uses less memory, but very large files may be searched more slowly because fewer run at the same time.
- A file larger than the limit is always searched. It runs on its own.
- The limit is an estimate, so actual memory use can be somewhat higher.
- Select **No fixed limit** to turn the limit off. Files then start as soon as a thread is free.
- The limit mainly affects very large files, files with very long lines, multiline searches and archives. Ordinary text files use little memory and are not affected.
- The setting applies to the next search.

### Extract archive files to memory up to (MB)
This option is in the **Archive options** group. When dnGrep searches inside an archive, each file is extracted before it is searched. Files up to this size are extracted to memory, which is faster. Larger files are extracted to a temporary file on disk, which is deleted when the search is done.

- The default is 64 MB. The range is 0 to 2047.
- Use **0** to always extract to disk. This uses the least memory.
- Use **2047** to extract nearly everything to memory. Files larger than about 2 GB are always extracted to disk.
- When searching in parallel, several files can be extracted at the same time, so a high value can use a lot of memory.

### After searching set the input focus
Choose where the keyboard focus goes: the **Results Tree** or the **Search for** input box.

### Everything instance name
Sets the Everything service instance name if you are not using the default instance. For more information on instance names, see the [Everything documentation](https://www.voidtools.com/support/everything/multiple_instances/) and the Everything [forum](https://www.voidtools.com/forum/viewtopic.php?t=9641)

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-search-options.png" width="800"/>