The Archive and Plugin options modify the file associations and enable or disable plugins.

## Archive files

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-archive.png" width="800"/>

The list of extensions are file types to be treated as archives, and dnGrep will search for individual files inside the archive.

When matches are found in files inside archives, and you want to open the file, dnGrep will extract the file into a temporary folder, then show the file.

However, for some archive types, you may want to open the archive itself in the associated application - for example, epub files can be open as a book in the associated e-book reader.

## Plug-ins

In dnGrep, plug-ins are used to search binary document files.  These include Word, Excel, PowerPoint, and PDF files. dnGrep cannot search these files directly, so it runs some process to extract text from the document, and then search the text.  The tools for extracting text have some options to control how the text is extracted.

See also: [[Plugin Cache|Plugin-cache]]

### Word (docx) documents

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-word.png" width="800"/>

* Extract footnotes - this option will enable extracting footnotes and endnotes.  Footnotes and endnotes are placed at the end of the document text (not by page since the text version of the document is not paginated). The footnote/endnote reference number or symbol may also be added inline in the document text in different formats. Note that including the footnote/endnote reference may affect searching across multiple words.
    * Not shown
    * Superscript - this option uses Unicode superscript characters which may not be supported in all fonts.
    * Full size character - this option will show the reference number/character as a full-size character, which may be not obvious or confusing in line with the document text.
    * Full size character with parenthesis - adding parenthesis around the reference makes them stand out more.
	
    Currently dnGrep supports the six numbering formats for footnotes and endnotes found in the US English version of Word: numbers, upper- and lower-case letters, upper- and lower-case Roman numerals and Chicago style, but more can be added.

* Extract comments - this option will enable extracting comments. The comments are also placed at the end of the document text. Comment reference numbers may also be added inline in the document text, but they are always numbers, starting at zero. The numbers may be shown in these formats:
    * Not shown
    * Subscript - this option uses Unicode subscript characters which may not be supported in all fonts.
    * Full size character with parenthesis
	
* Extract headers - this option will extract the header text, once for each header format. 

* Extract footers - this o will extract the footer text, once for each footer format.

* Extracted header and footer position - header and footer text may be extracted at the start of each document section where the header or footer changes, or all headers and footers at the end of the document.

### PDF Files

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-plugins.png" width="800"/>

#### PDF to Text  
PdfToText is an application used to convert PDF files to plain text so dnGrep can search them (it can't search PDF files directly).  This option allows users to fine tune the command line arguments to the PdfToText application to meet their needs. To adjust the PdfToText command line options, first run PdfToText.exe in C:\Program Files\dnGREP\Plugins\PdfSearch with the -h or -? argument to see the list of available command line arguments.  Then modify the command line arguments in the dnGrep Options dialog. The default options will preserve the document layout, and output the text using UTF-8 character encoding with a byte order mark.


**tl;dr:** In PDF files you will have the best chance of success if you search for a single word or shortest possible pattern. PDF files are by far the hardest to search accurately and reliably because they do not contain text. PDF files were designed to be visually the same when printed with any printer or viewed on any operating system. A PDF file contains a set of pages, and each page has a set of characters. Each character has a character id, font, size, color, orientation, and location to print the character. There are no words or sentences, and the letters are not written to the file in reading order. To extract text from the document, each letter is associated with its nearest neighbors, and words are formed by using the distance between characters (character and word spacing is not fixed and uniform). There is some degree of error in this process. Given a set of words, the software attempts to join them in lines or blocks of text to either mimic the layout or try to determine the reading order. There are endless different document layouts: single column, multicolumn, brochures, user guides, academic/scientific/engineering journals. A lot of research and development has been spent on solving this problem. There are commercial and open-source tools and libraries, but none that I've found available to dnGrep that does a better job than the existing PDFtoText. You can find something that works well for one document, but not for all. PDFtoText has six different options for extracting text - see the documentation under the XPDF folder in the Plugins\PDFSearch directory. If you want to experiment, you can select a different option by modifying the PDFtoText command line in this section of the Options dialog.

##### Multiline Search
When the text in PDF files wraps to a new line, dnGrep is not able to easily match a search pattern that spans the two lines (it is possible using the multiline option with regular expressions). What was text wrapped to a new line in the original source document is actually separate lines of text when extracted from a PDF. There is an option for "Multiline search" in the **PDF to text** section (this is separate and different from the multiline option on the main window). When checked, the lines of extracted text from the PDF file will be merged into a single line for searching, but then displayed in the original format in the results (because of this, the reported number of lines with matches will be incorrect). This option will only work on simple PDF files exported as a single column of text.

##### PDF Number Style
When searching PDF text, the results may be shown by line number (of the extracted text file) or by page number (corresponding to the page in the PDF document).

## Plug-in options

Enable "Show plain text in preview" to show the text as extracted from the document file. This will create a temporary file to display in the Preview Window.  This temporary file is always created for PDF files but is only created if this option is enabled for Word, Excel and PowerPoint files.

You may modify the file extensions associated with each plugin.  Note that the old-style Word .doc files need a different plugin from the new .docx file type.

The plugins may also be disabled from this section.

