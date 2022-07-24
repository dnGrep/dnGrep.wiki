The Archive and Plugin options modify the file associations, and enable or disable plugins.

The PDF to Text option:  PdfToText is an application used to convert PDF files to plain text so dnGrep can search them (it can't search PDF files directly).  This option allows users to fine tune the command line arguments to the PdfToText application to meet their needs. To adjust the PdfToText command line options, first run PdfToText.exe in C:\Program Files\dnGREP\Plugins\PdfSearch with the -h or -? argument to see the list of available command line arguments.  Then modify the command line arguments in the dnGrep Options dialog. The default options will preserve the document layout, and output the text using UTF-8 character encoding with a byte order mark.

Enable "Show plain text in preview" to show the text as extracted from the document file. This will create a temporary file to display in the Preview Window.  This temporary file is always created for PDF file, but is only create if this option is enabled for Word, Excel and PowerPoint files.

The default file extensions associated with archives or plugins are shown.  To modify the file associations, add file extensions to the "Add" or "Remove" fields.

The plugins may also be disabled from this section.

![](https://github.com/dnGrep/dnGrep/wiki/Images/options-plugins.png)
