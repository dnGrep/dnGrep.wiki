dnGrep has three ways search binary files: extracting text, searching text directly, and searching for byte sequences.

If you want to learn more about text encoding, [What Every Programmer Absolutely, Positively Needs To Know About Encodings And Character Sets To Work With Text](https://kunststube.net/encoding/) is a great place to start.

dnGrep does not support replacing text in binary files.

## Extracting text from binary files
dnGrep scans the binary data and pulls text strings out using the encoding match. Then, the extracted text is search using the normal plain text, regular expression, or fuzzy search. [See Search in binary files](Search-in-Binary-Files)

## Text searching in binary files
The regular expression, text and fuzzy searches may be used on binary files to find text embedded in the binary data. dnGrep does this by reading the binary file as if it were a plain text file, using [character encoding](https://en.wikipedia.org/wiki/Character_encoding). dnGrep cannot determine the character encoding used in binary files so it uses the encoding selected in the filter panel, or the Windows default encoding for your locale if 'Auto Detection' is selected. Binary files may have any amount embedded text, and anything that is not text is converted to unreadable and unsearchable characters.  Binary files may also embed text with different encodings in the same file, so some text may be searchable with one encoding and other text in the same binary file can be found with a different encoding (for example, single byte encoding and multibyte encoding).

## Byte Search
You can search either binary files or text files using the Byte search. When the `Byte` search option is selected, dnGrep reads the input files as binary data and does not convert any of the file content to text. To match patterns in the binary data, the search pattern for Byte searching is a sequence of bytes written as hexadecimal numbers.  Each hexadecimal number may be from 00 to ff, and is separated by a space.  For example, the word 'fox' in hexadecimal is `66 6f 78`. But any sequence of hexadecimal numbers may be used, not just those representing text characters: `bf f0 ff ff`.

### Byte Search Results
The search results for Byte search are shown differently than for text files.  There are no natural line breaks in binary data, so the output is shown in blocks of data as a "line". The default line length is 16 bytes and the length may be adjusted in the Options dialog.

* The shaded number on the left is the offset for this line from the start of the file.
* The content is in the middle as a sequence of hexadecimal numbers.
* The block on the right side of each line is the same set of bytes, but encoded as text using the selected or default encoding. A period (dot) is used as a placeholder for non-printable characters.

Notes:
* The search results contain context lines before and after, as set in the options.
* The match highlight may wrap from one line to the next.
* When doing a Byte search, the file is not shown in the Preview window, even if "Preview file" is checked.
<br>&nbsp;</br>

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/search-byte.png" width="800"/>
