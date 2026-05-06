The Archive and Plugin options modify the file associations and enable or disable plugins.

## Archive files

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-archive.png" width="800"/>

The list of extensions are file types to be treated as archives, and dnGrep will search for individual files inside the archive.

When matches are found in files inside archives and you open one of those files, dnGrep extracts the file into a temporary folder and then shows the file.

However, for some archive types you may prefer to open the archive itself in its associated application—for example, open an EPUB in an e‑book reader.

Search the disk for archive files: dnGrep treats archives as compressed folders, not plain files. To find archive files themselves, remove the file type from the list of archive types in the Options dialog, add the extension to the file filter, and clear the search text. For example, to find all `.zip` files: remove `zip` from the archive types list and add `zip` to the file filter.

## Plugins

In dnGrep, plugins are used to search binary document files such as Word, Excel, PowerPoint, and PDF files. dnGrep cannot search these files directly, so it runs an external process to extract text from the document and then searches that text. The plugins/tools used for extracting text expose options to control how text is extracted.

See also: [[Plugin Cache|Plugin-cache]]

### Word (`.docx`) documents

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-word.png" width="800"/>

* Extract footnotes — Enable extracting footnotes and endnotes. Footnotes and endnotes are placed at the end of the document text (the extracted text is not paginated). The footnote/endnote reference number or symbol may also be added inline in the document text in several formats. Note that including the footnote/endnote reference inline may affect searching across multiple words.
    * Not shown
    * Superscript — uses Unicode superscript characters (may not be supported in all fonts).
    * Full-size character — shows the reference number/character as a full-size character; this may be less obvious or confusing inline.
    * Full-size character with parenthesis — parenthesis make the reference stand out more.

    Currently dnGrep supports the six numbering formats for footnotes and endnotes found in the US English version of Word: numbers, upper- and lower-case letters, upper- and lower-case Roman numerals, and Chicago style. More formats can be added.

* Extract comments — Enable extracting comments. Comments are appended to the end of the document text. Comment reference numbers are always numeric, starting at zero. The reference numbers may be shown in these formats:
    * Not shown
    * Subscript — uses Unicode subscript characters (may not be supported in all fonts).
    * Full-size character with parenthesis

* Extract headers — Extract header text (once for each header format).
* Extract footers — Extract footer text (once for each footer format).
* Extracted header and footer position — Header and footer text may be extracted either at the start of each document section where the header/footer changes or all headers and footers may be appended at the end of the document.

### PDF files

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-plugins.png" width="800"/>

#### PDF to Text
PdfToText is an application used to convert PDF files to plain text so dnGrep can search them (dnGrep cannot search PDF files directly). This option lets you fine-tune the command-line arguments passed to the PdfToText application.

To view available PdfToText command-line arguments, run:

`PdfToText.exe -h` or `PdfToText.exe -?`

For the installed copy, run the executable located in:

`C:\Program Files\dnGREP\Plugins\PdfSearch\PdfToText.exe -h`

Then modify the command-line arguments in the dnGrep Options dialog as needed. The default options preserve document layout and output UTF-8 text with a byte order mark (BOM).

Note: PDF extraction is inherently lossy and unreliable. Search for a single word or the shortest useful pattern for the best chance of success. PDFs are designed for visual fidelity, not stored reading order: a PDF page contains individual characters positioned with font, size, orientation, and coordinates. There are no explicit words or sentences and characters are not necessarily stored in reading order. Extractors reconstruct words and lines by grouping characters based on proximity and spacing; this process can introduce errors. Given the variety of document layouts (single-column, multi-column, brochures, manuals, journals, etc.), no single extractor works perfectly for all PDFs.

PdfToText (Xpdf) exposes multiple extraction modes — there are six different options for extracting text. See the documentation under the `XPDF` folder in the `Plugins\PDFSearch` directory. If you want to experiment, select a different option by modifying the PdfToText command line in the Options dialog.

##### Multiline Search
When text in PDF files wraps to a new line, dnGrep may not match a pattern that spans the wrapped lines (you can match across lines using regular expressions with the multiline option). Text that was wrapped in the original source often becomes separate lines when extracted from a PDF. There is a "Multiline search" option in the **PDF to text** section (this is separate and different from the multiline option on the main window). When enabled, dnGrep merges the lines of extracted PDF text into a single line for searching; results are still displayed in the original layout. Because of this merging, the reported number of lines with matches may be incorrect. This option works best on simple PDFs exported as a single column of text.

##### PDF Number Style
When searching PDF text, you can choose whether results report the match location by line number (the line number in the extracted text file) or by page number (the corresponding page in the PDF document).

## Plugin options

Enable "Show plain text in preview" to show the text as extracted from the document in the Preview Window. This creates a temporary file to display. A temporary file is always created for PDF files; for Word, Excel, and PowerPoint files it is created only if this option is enabled.

You may modify the file extensions associated with each plugin. Note that legacy Word `.doc` files require a different plugin from the newer `.docx` files.

Plugins may be disabled from this section.

