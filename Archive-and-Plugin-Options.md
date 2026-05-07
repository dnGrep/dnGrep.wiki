The Archive and Plugin options control file type associations and allow you to enable or disable plugins.

## Archive Files

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-archive.png" width="800"/>

The extensions listed here are treated as archives — dnGrep will search inside them for individual files rather than treating them as standalone files.

When a match is found inside an archive and you open the file, dnGrep extracts it to a temporary folder and then displays it.

For some archive types, you may prefer to open the archive itself in its associated application. For example, EPUB files can be opened as a book in an e-book reader rather than searched as an archive.

### Searching for archive files themselves

By default, dnGrep treats archives like folders rather than files. To find archive files as files — for example, to list all `.zip` files on disk — follow these steps:

1. In the Options dialog, remove the file extension (for example, `zip`) from the list of archive file types.
2. Add the extension as a file filter (for example, `*.zip`).
3. Clear the search text so that dnGrep searches by filename rather than file contents.

## Plugins

Plugins allow dnGrep to search binary document formats such as Word, Excel, PowerPoint, and PDF files. Because dnGrep cannot read these formats directly, each plugin extracts the text content from the document first, and then dnGrep searches that text. The options in this section control how text is extracted.

See also: [[Plugin Cache|Plugin-cache]]

### Word (docx) Documents

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-word.png" width="800"/>

**Extract footnotes** — Extracts footnotes and endnotes, appending them at the end of the document text. Because the text version of the document is not paginated, footnotes and endnotes are not placed by page. The reference marker (number or symbol) can optionally be inserted inline in the document text in the following formats:

- **Not shown** — No inline reference marker is inserted.
- **Superscript** — Uses Unicode superscript characters. Note that not all fonts support these characters.
- **Full size character** — Shows the reference as a normal-size character, which may blend in with surrounding text.
- **Full size character with parentheses** — Wraps the reference in parentheses to make it stand out.

> **Note:** Including inline reference markers may interfere with searches that span multiple words.

dnGrep currently supports the six footnote/endnote numbering formats used in the US English version of Word: numbers, upper- and lower-case letters, upper- and lower-case Roman numerals, and Chicago style. Additional formats can be added in future versions.

---

**Extract comments** — Extracts comments and appends them at the end of the document text. Comment reference numbers (always starting at zero) can optionally be inserted inline in the following formats:

- **Not shown**
- **Subscript** — Uses Unicode subscript characters. Not all fonts support these characters.
- **Full size character with parentheses**

---

**Extract headers** — Extracts header text once for each distinct header format in the document.

**Extract footers** — Extracts footer text once for each distinct footer format in the document.

**Header and footer position** — Header and footer text can be extracted either at the start of each document section where the header or footer changes, or collected together at the end of the document.

### PDF Files

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-plugins.png" width="800"/>

#### PDF to Text

PdfToText converts PDF files to plain text so that dnGrep can search them. This option lets you fine-tune the command-line arguments passed to the PdfToText application.

To see the available arguments, run `PdfToText.exe` from `C:\Program Files\dnGREP\Plugins\PdfSearch` with the `-h` or `-?` flag. Then update the command-line arguments in the dnGrep Options dialog. The default arguments preserve the document layout and output text in UTF-8 encoding with a byte order mark.

> **Tip for best results:** When searching PDF files, use a single word or the shortest possible search pattern. PDF files are the most difficult format to search accurately and reliably — here's why:
>
> PDF files were designed purely for visual reproduction — to look identical on any printer or operating system. A PDF page contains individual characters, each with a character ID, font, size, color, orientation, and position. There are no words, sentences, or reading-order guarantees; letters are not stored sequentially in the file.
>
> To extract text, the software infers words by measuring the spacing between adjacent characters, then attempts to group words into lines and paragraphs — either following the visual layout or inferring reading order. This process is inherently imprecise, and results vary widely across document layouts (single column, multi-column, brochures, journals, etc.).
>
> PdfToText offers six different extraction modes — see the documentation in the XPDF folder under `Plugins\PDFSearch`. You can experiment by modifying the PdfToText command line in this section of the Options dialog.

##### Multiline Search

When PDF text is extracted, lines that wrapped in the original document become separate lines of text. This makes it difficult to match a search pattern that spans a line break (though it is possible using the multiline regular expression option).

The **Multiline search** option in the PDF to Text section (separate from the multiline option on the main window) addresses this by merging all extracted lines into a single line before searching. Results are still displayed in the original multi-line format.

> **Note:** Because lines are merged for searching, the reported number of matching lines will be inaccurate. This option works reliably only with simple, single-column PDF files.

##### PDF Number Style

Search results for PDF files can be displayed by **line number** (relative to the extracted text) or by **page number** (corresponding to the actual page in the PDF document).

## General Plugin Options

**Show plain text in preview** — When enabled, the Preview Window displays the plain text extracted from the document rather than the original file. This creates a temporary file for the preview. For PDF files, this temporary file is always created regardless of this setting; for Word, Excel, and PowerPoint files, it is only created when this option is enabled.

You can modify the file extensions associated with each plugin. Note that legacy Word `.doc` files require a different plugin from the newer `.docx` format.

Plugins can also be individually disabled from this section.

