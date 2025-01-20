This page describes a few things you can do to optimize the performance of your searches in dnGrep.

dnGrep does not create indexes of files or indexes of file contents, but you can use Everything to index files (see more below).

Here is an example of searching the dnGrep source code. On a development machine, the source code is in a git repository which also contains intermediate build files and the build output - a total of about 15,500 files.  But you really only want to search the 513 *.cs source code files.  Use filters to both limit which files are searched and importantly, which directories are searched to avoid walking through many directories that you know will not contain the files you want.  As shown in the screen shot, dnGrep found 513 files to search, and searched all 513 files in less than 2 seconds! 

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/search-filters.png" width="900"/>
<p>

The most important thing is to use the file filters to reduce the number of files searched.  Don't search for all files, limit them by file type.  If you must search for all files, try excluding by file type (Patterns to exclude).  As you see in the example, you can also exclude directories (the sample excludes the .git, bin, and obj directories, and this can really help. There are other ways to apply [exclusion filters](https://github.com/dnGrep/dnGrep/wiki/File-Filters).

You can also limit the scope of the search by entering multiple folders in the "Folders" input (separate multiple paths with a comma or semicolon).  So rather than starting from a higher directory, you can search multiple lower directories while avoiding other directories.  See the [Wiki](https://github.com/dnGrep/dnGrep/wiki/Search-Window) pages for more information on this.

Avoid searching from the root of the drive or other deep directories - like trying to find all *.txt files on the c:\ drive.  If you need to do searches like this, use [Everything](https://www.voidtools.com/).  Everything indexes files and dnGrep can use the Everything index to instantly find files across many directories. You will see the most benefit using Everything in these wide searches; when searching a more limited directory tree, dnGrep is nearly as fast.

Install Everything (the latest version 1.4) and click the Everything radio button to change the search type. You will need to use the [Everything Search syntax](https://www.voidtools.com/support/everything/searching/) in dnGrep. Everything version 1.5 can also create [indexes of files](https://www.voidtools.com/forum/viewtopic.php?f=12&t=9793), but that is not available in dnGrep. 
 
Check "Search parallel" to process multiple files on different threads. Windows will use as many threads as it can and still leave some free for other processes. If you find this causes your computer to slow, you can limit the number of parallel processes in the dnGrep Options dialog (you can throttle it down but cannot ask for more).

Some filters are less efficient than others. Most filters can get file data without opening the files, but there are a few that read part of the file to get filter information.

Unchecking the "Include binary files" makes the dnGrep open every file to test if it is binary.  If you filter for specific file types in the "Patterns to match" input, you don't need to exclude binary files, since you already know if they are binary.

The Encoding "Auto detection" also has to read part the file to run the detection code. If you know the file encoding, you can save a small amount of time by selecting the encoding yourself.  But it's easy to get wrong and often there will be a mix of encodings across files, so it is recommended to leave this set to Auto detection.

"Use .gitignore" can be useful to exclude files, but it is slower than using directory exclusions like in the example above.  It takes time to find the .gitignore file and to generate a file and directory exclusion list from it.  It works best when searching from the root of a git repository but can be slow when searching multiple git repositories.

"Skip remote cloud storage files" can be incredibly slow if unchecked and searching a cloud drive like One Drive. One Drive removes the local file for many files, leaving only a placeholder to make it look like file is there. Searching these requires downloading the file to local disk.

If you are searching in Archives, avoid searching [solid](https://en.wikipedia.org/wiki/Solid_compression) archives (some .7z and .rar archives can be created solid).  It is very slow to extract files from solid archives.  You will be better off extracting all the files to a directory and searching the extracted files, or re-archiving them to a non-solid archive.

If you are searching documents like PDF, Word, Excel, and Open Document, these searches are slowed by having to extract text from the document before dnGrep searches the plain text.  Enable the [plugin cache](https://github.com/dnGrep/dnGrep/wiki/Plugin-Cache) to avoid extracting text from the documents on every search.

If you are interested in only finding files that contain the search pattern, and not finding all the matches in each file, then unchecking the "global" flag below the search pattern can significantly speed up searches, especially in large files.  Just don't forget to check it again.