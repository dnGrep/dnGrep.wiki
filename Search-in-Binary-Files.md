# Searching text in binary files

dnGrep can find text inside binary files such as `.dll`, `.exe`, `.pdb`, `.dat` and `.bin`, even when you do not know which encoding the text uses. dnGrep reads the raw bytes of the file, extracts the readable text strings, and searches those strings with the search type you selected. Each match shows its **byte offset** in the file, so you can find it in a hex editor.

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Reading the results](#reading-the-results)
- [Options](#options)
- [Choosing an ANSI code page](#choosing-an-ansi-code-page)
- [Windows and .NET programs](#windows-and-net-programs)
- [Binary files in archives](#binary-files-in-archives)
- [The extracted text cache](#the-extracted-text-cache)
- [How this interacts with other features](#how-this-interacts-with-other-features)
- [Limitations](#limitations)
- [Troubleshooting and FAQ](#troubleshooting-and-faq)

## Quick start

1. In the main window, check **Include binary files** in the file filters.
2. Enter the folder, a file pattern such as `*.dll`, and your search text.
3. Choose a search type (plain text, regex, or fuzzy) and click **Search**.
4. Matches appear in the results tree. A hexadecimal byte offset is shown where the line number would normally be.

> [!NOTE]
> The feature is on by default. If binary files are not searched this way, check **Options > Search options > Search for text strings in binary files, detecting the encoding automatically**.

## How it works

For each binary file, dnGrep:

1. **Scans the bytes** and collects runs of readable text in several encodings: UTF-8 (this includes plain ASCII), UTF-16 little endian and big endian, and optionally one single-byte ANSI code page that you choose.
2. **Keeps the best interpretation.** The same bytes can often be read in more than one encoding. dnGrep scores each candidate, keeps the best one, and drops the overlapping alternatives. Strings in one file can use different encodings.
3. **Discards pure binary data.** A string must be at least the minimum length (5 characters by default), contain letters or digits, and look like real text rather than random bytes.
4. **Writes the strings to a cache file**, one string per line, and remembers the byte offset of every line.
5. **Searches the cache file** with the normal search engine, so all the usual search options work: case sensitivity, whole word, regex, multiline and so on.
6. **Reports each match** with the byte offset in the original file.

The cache is reused, so searching the same file again is fast. See [The extracted text cache](#the-extracted-text-cache).

### What is recognized as a string

| Encoding | Typical source | Found by default |
|---|---|---|
| ASCII and UTF-8 | Most compiler output, configuration, log and protocol text | Yes |
| UTF-16 little endian | Windows programs, .NET string literals and resources | Yes (can be turned off) |
| UTF-16 big endian | Java class files, network and mainframe formats | Yes (can be turned off) |
| One ANSI code page | Older programs, for example Windows-1251 for Cyrillic or Windows-1252 for Western European text | Only when you choose a code page |

UTF-16 text can start on an odd or an even byte. dnGrep checks both alignments.

UTF-32 and EBCDIC are not supported.

## Reading the results

Binary file results look like text file results, with these differences:

- **Hexadecimal byte offset instead of a line number.** The offset is the position in the file of the first character on that line. It has 8 hex digits (for example `0001A2F0`), or 16 digits for offsets above 4 GB.
- **A line is one extracted string.** A string that contains line breaks, such as a multi-line message in a resource, is split into one line per physical line, and each line has its own offset.
- **Context lines** are the neighboring strings in the file, not the neighboring lines of text. Each one has its own offset.
- **Opening a result** opens the binary file itself in your configured editor or associated program. dnGrep can't jump to the offset in the editor. Use the offset in a hex editor to go to the match.
- **The preview** shows the extracted text, not the raw file.
- **Reports and copied results** include the hex offset in place of the line number.

> [!TIP]
> The offset is a **byte** offset, not a character offset. For UTF-16 text, one character takes two bytes, and the offset is the position of the first byte of the matching line. The offset of a match in the middle of a line isn't shown separately.

## Options

Open the Options window and look for the binary file entries in the **Search options** group.

| Option | Default | Description |
|---|---|---|
| **Search for text strings in binary files, detecting the encoding automatically** | On | Turns the feature on or off. When off, binary files are handled as before: they're searched only if you pick an encoding in the main window, or, with a Hex search, as bytes. |
| **Include UTF-16 strings** | On | Also extracts UTF-16 text. Turn this off if you only want ASCII, UTF-8 and the ANSI code page, which makes the search a little faster and removes a few false hits. |
| **ANSI code page for binary file strings** | None | A single-byte code page used for older text such as Windows-1251 or Windows-1252. See [Choosing an ANSI code page](#choosing-an-ansi-code-page). |
| **Minimum string length in characters** | 5 | The shortest string that is reported, from 3 to 100. Lower values find more short words but add noise. Higher values give cleaner results. |
| **Minimum length of non-Latin strings in characters** | 10 | A stricter minimum for text that is mostly not Latin script, such as Cyrillic, Greek, Hebrew, Arabic or CJK. From 3 to 100. If it's lower than the general minimum, the general minimum is used. |
| **Reset** | | Restores the four options above (the minimum lengths, UTF-16 and the code page) to their defaults. It doesn't change the on/off setting. |

The related option **Ignore control characters when detecting binary files** decides which files are treated as binary in the first place.

### Why a separate minimum for non-Latin text?

Random binary data decodes into plausible-looking non-Latin characters much more often than into readable Latin text. A short run of Cyrillic or CJK characters is therefore far more likely to be noise. The stricter default of 10 removes most of that noise. If you search for short words in a non-Latin script, lower this value, for example to 5. You will see more false hits in binary data.

## Choosing an ANSI code page

Old programs and data files often store text in a single-byte "ANSI" code page whose characters depend on the language of the system that created the file. dnGrep can't detect this reliably, so you choose one.

- The default, **None (UTF-8 and UTF-16 only)**, finds ASCII, UTF-8 and UTF-16 text only. Text that is plain ASCII is found with the default setting, whatever the code page is.
- Choose a code page when you search for **accented or non-Latin text** in files that are not UTF-8 or UTF-16. For example, choose **Windows-1251** for Cyrillic text or **Windows-1252** for Western European text.
- Only **one** code page is used per search. If your files use different code pages, search once for each.
- The list contains only single-byte code pages in which letters, digits and spaces keep their ASCII values. EBCDIC code pages are not offered.

> [!NOTE]
> Valid UTF-8 text is always found as UTF-8, even when a code page is selected, so UTF-8 text isn't misread as ANSI.

## Windows and .NET programs

For `.exe`, `.dll`, `.sys` and similar program files, dnGrep also reads the program's own tables of text. This gives exact string boundaries, which a plain scan can't. Without it, adjacent strings can be glued together, or a string can lose its first character or gain a stray one.

| Source | What dnGrep reads |
|---|---|
| **Windows string tables** (`RT_STRING`) | The user interface text of native Windows programs. |
| **Windows message tables** (`RT_MESSAGETABLE`) | Error and event messages, including multi-line messages. |
| **.NET embedded resources** (`.resources`) | The names and the text values of resources such as the strings of a localized assembly. |
| **.NET string literals** | Every string literal in the program code. |

These strings are reported with their exact offsets. Text outside these tables is found by the normal scan.

> [!NOTE]
> Programs in which the text is in separate resource files, such as the `.mui` files used by many Windows system DLLs, show little text in the main file. Search the `.mui` files as well.

## Binary files in archives

Binary files inside archives (zip, 7z, jar, cab and the other supported formats) are searched the same way as binary files on disk. Check **Include binary files** and **Search in archives**. The result shows the path of the file inside the archive, and the byte offset is relative to the start of the extracted file.

## The extracted text cache

The extracted strings are saved in the dnGrep cache folder, in a folder named `dnGREP-BinaryStrings`. The cache location is the same one used for other extracted files, and you can change it in the Options window. By default it is `dnGrep-files` in your Temp folder.

For every binary file, there are two files:

- A **text file** (`.txt`) with the extracted strings, one per line. You can open it in any text editor to see exactly what dnGrep searched.
- An **index file** (`.idx`) with the byte offset and encoding of every line. It is a binary file for dnGrep's own use.

The cache is reused when:

- the binary file is unchanged, as decided by the **cache file hash** setting (file size and timestamp, or a hash of the file contents), and
- the extraction settings haven't changed. Changing the minimum lengths, UTF-16, the code page or the program version causes the file to be extracted again.

A cache that is incomplete or damaged is ignored and rebuilt. You can delete the cache folder at any time. It's rebuilt as needed.

## How this interacts with other features

| Feature | Behavior |
|---|---|
| **Include binary files** | Must be checked in the main window for binary files to be searched at all. |
| **Encoding in the main window** | Not used for binary files. The encoding selected in the main window is applied to the text files only; binary files use the options described above, including their own ANSI code page. To get the old behavior, turn off the binary string option. |
| **Hex search** | Unchanged. A Hex search finds byte patterns, and the strings are not extracted. |
| **Plugins** (PDF, Word, Excel, OpenXml and others) | Files handled by a plugin are processed by that plugin, not by string extraction. |
| **Replace** | Not supported for binary files. Binary files are search only. |
| **Search in archives** | Supported. See [Binary files in archives](#binary-files-in-archives). |
| **Regular expressions, whole word, case, multiline** | Work as for text files. The search is done on the extracted strings, one string per line. |
| **Text files** | Unaffected. Files that are not binary are searched as before. |

> [!WARNING]
> Because the search runs on extracted strings and not on the raw bytes, a pattern can match only inside one string. A regex can't span two strings, and it can't match across binary data between them.

## Limitations

- **Text must be stored as plain text.** Compressed, encrypted or encoded data (for example a compressed resource, an embedded zip, base64, or text in an image) is not searched, except for archives that dnGrep opens. Extract or decode the data first.
- **Very short strings are skipped.** A word shorter than the minimum length is not reported unless it is part of a longer string.
- **Very long strings are split.** A run of text that is longer than 4096 characters is split into pieces. A match that spans the split is missed.
- **One ANSI code page per search.** Files that mix several code pages need one search for each.
- **Some binary data looks like text.** You will see occasional odd-looking matches, especially for very short strings. Raise the minimum length to reduce them.
- **A stray character can appear at the edge of a UTF-16 string** when the byte next to the string, together with a padding byte, forms a valid character. This is rare, and it doesn't happen in the Windows and .NET tables described above.
- **No UTF-32 and no EBCDIC.**
- **Byte offsets are per string line.** The offset of the line, not of the match within the line, is shown.

## Troubleshooting and FAQ

**My binary file is not searched at all.**
Check that **Include binary files** is checked in the main window, that the file name matches the file pattern, and that **Search for text strings in binary files** is on in Options. To search a binary file as text in a specific encoding, as in earlier versions, turn that option off and select the encoding in the main window.

**I can see the text in a hex editor, but dnGrep doesn't find it.**
- The text may be shorter than the minimum length. Lower **Minimum string length**.
- If the text is not English, choose the matching **ANSI code page**, or lower the **non-Latin minimum** for Cyrillic, Greek, Arabic or CJK text.
- If the text is UTF-16, check that **Include UTF-16 strings** is on.
- The text may be compressed or encrypted. See [Limitations](#limitations).
- The text may be UTF-32 or EBCDIC, which are not supported.

**I get a lot of meaningless matches.**
Raise the **Minimum string length**, raise the **non-Latin minimum**, or turn off a code page you don't need. A longer, more specific search pattern also helps.

**Accented or Cyrillic text appears as garbage in the results.**
The file uses a different code page than the one selected. Pick the correct one and search again. The cache is rebuilt for the new setting.

**How do I find a match in the file?**
Note the hex offset of the result and use **Go to offset** in a hex editor. Or open the cache text file to see the extracted strings.

**Does it change my files?**
No. Binary files are only read, never modified. The only files written are the cache files in the cache folder.

**Can I see what was extracted?**
Yes. Open the `.txt` file in the `dnGREP-BinaryStrings` folder of the cache location. It lists every extracted string, one per line.

**Why is the first search of a large file slower than the next one?**
The first search extracts the strings and writes the cache. Later searches use the cache, as long as the file and the extraction settings are unchanged.

## See also

- [Searching with regular expressions](Regular-Expressions)
- [Hex search](Byte-Search-and-Binary-Files)
- [Searching in archives](Archive-Search)
- [Cache settings](Plugin-Cache)
