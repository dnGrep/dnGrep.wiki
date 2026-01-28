dnGrep searches plain text files - it cannot directly search binary file formats like PDF, Word, and Excel.  That's where plugins come in - plugins extract plain text from the document files into the format that dnGrep can search. 

dnGrep ships with plugins for Word, Excel, PowerPoint and PDF.  But what about other document formats?  There are applications written in Java, Python, JavaScript and other languages that can extract text from document files, but they often require installation and configuration beyond what can be delivered with the dnGrep installer - [Apache Tika](https://tika.apache.org/) is a good example.

**See the links at the bottom of this page for applications that can be used as plugins with dnGrep.** 

If you find other applications that are useful for extracting text, please let other users know by creating an issue or discussion on the dnGrep github page and it can be linked here. 

After you install an application like Tika on your computer, you can add a simple configuration file to the dnGrep installation to tell dnGrep how to call it and which file types it can handle. The configuration file must have a `.plugin` extension and be put in the `Plugins` folder or a new folder under the `Plugins` folder, such as `C:\Program Files\dnGrep\Plugins\Tika`. This file location will depend on where you installed dnGrep from the msi or zip download.

Here is an example plugin file named `dnGrep.Tika.plugin`:

```
Name=Tika
Application=java.exe
Arguments=-jar tika-app-3.0.0-BETA.jar --text "{inputFile}"
WorkingDirectory=C:\Apps\apache-tika
Extensions=odt, ods, odp, odf, epub, doc, htm, html
```

The parts of the file are:

**Name** - a name to refer to the plugin. The name is required, and it must be unique (Word, PDF, and OpenXML are already used by the standard plugins)

**Application** - the name of the application to run, with extension. It must not include any arguments. The application is required, and must be on the system path, in the working directory, or include a full path to the application on this line. 

**Arguments** - arguments to pass to the application when it is called - include all the arguments you need. There are two substitution strings that dnGrep will fill in with appropriate values: `{inputFile}` (required) and `{outputFile}` (optional). They should be quoted in the Arguments string as shown above. If the `{outputFile}` is not included in the Arguments, dnGrep will assume the application writes the extracted text to standard output and dnGrep will read it there. 

dnGrep puts the extracted text files in a temporary so they can be removed easily. The `{outputFile}` will be the full path and file name of the temporary file. When searching a file named "OriginalFile.odt", the temp file will be like this, with unique characters added in case the same file name appears in more than on search directory:
```
C:\Users\user\AppData\Local\Temp\dnGrep-temp-Ujvs0ddVIHTR\dnGREP-Tika\OriginalFile_dv35dzex.txt
```

**WorkingDirectory** - the folder where the application will be run. This is optional and will default to the folder where the .plugin file is located. It is not required, but you can put the application file, jar files, script files and any other files you need in the working directory.

**Extensions** - a comma separated list of file extensions to associate with this plugin.  These are not required (but recommended) to be included in the .plugin file.  You can edit the active set of file extensions in the dnGrep Options dialog once the plugin has been loaded.   

* It is recommended that you first get your application running from a command line or Windows Run dialog before trying to configure it as a plugin.

* Be careful not use shell commands or directives such as `>` to redirect output unless you configure the plugin's Application to be the shell itself. 

* When your application configuration is ready, put the .plugin file in the Plugins folder or subfolder and start dnGrep. 

* Check the dnGrep's Grep_Error_Log.xml file for error messages until you get the plugin working.  There is a link to the log file directory on the dnGrep "About" menu: "Application data and logs".

 
### Important note about extensions and plugins 

A file extension should be associated with only one active plugin or archive, otherwise the behavior will be unpredictable.  For example, epub is one of the standard archive extensions in dnGrep - to use Tika with epub files, the epub extension must be removed from the list of Archive extensions in the dnGrep Options dialog.  Similarly, Tika can extract text from the old-style Word .doc files, but to use Tika on these files the standard Word plugin should be disabled in the dnGrep Options dialog.  



### Plugins you can configure

Using [Tika with dnGrep](https://github.com/dnGrep/dnGrep/discussions/1049) discussion page.

Using [Xdoc2txt with dnGrep](https://github.com/dnGrep/dnGrep/discussions/1425) discussion page.

Using [Msg2txt with dnGrep](https://github.com/dnGrep/dnGrep/discussions/1112) discussion page.

Using [ExifTool with dnGrep](https://github.com/dnGrep/dnGrep/discussions/1124) discussion page.
