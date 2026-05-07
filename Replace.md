## Performing a Replace

A search must be completed before a replace can be performed. Once the search is complete, enter the replacement text in the **Replace with** field — the **Replace** button will then become enabled.

- For regular expression replacements, see the [[Regular Expressions|Regular-Expressions]] section.
- For XPath replacements, see the [[XPath]] section.

> **Note:** dnGrep does not support replacing in binary file formats such as Word, Excel, PowerPoint, PDF, e-books, files inside archives, images, audio files, or executable files.

### Replace modes

Three replace modes are available. Click the drop-down arrow on the **Replace** button to choose one. The button remembers your last selection.

- **Full Replace dialog** — Opens a dialog showing a file preview for each match, letting you accept or reject each change individually.
- **Files-only Replace dialog** — Opens a dialog listing files only, letting you accept or reject all changes in each file at once. This is faster because it does not load a file preview.
- **Replace from the main window** — Replaces all matches in the files selected in the results tree, with no dialog.

To switch between the first two dialog modes, open the Options dialog, go to the **Layout** section, and under **Replace window layout** choose either *files and individual matches* or *files only*.

### Previewing changes

The Replace dialog offers two ways to preview changes:

- In the full dialog, enable or disable the inline preview using the checkbox just below the preview pane.
- In both dialog modes, click the **Open file compare** button to open the diff in an external comparison application, if one is configured in the Options dialog.

### Special characters

The following escape sequences can be used in the **Replace with** field to insert special characters:

| Sequence | Character     |
|----------|---------------|
| `\\t`    | Tab           |
| `\\r`    | Carriage return |
| `\\n`    | Newline       |
| `\\0`    | Null          |
| `\\a`    | Bell          |
| `\\b`    | Backspace     |
| `\\f`    | Form feed     |
| `\\v`    | Vertical tab  |

### GUIDs

dnGrep can generate and insert GUIDs as part of a replace operation using the following tokens:

- **`$(guid)`** — Inserts a unique lowercase GUID at each match.
- **`$(GUID)`** — Inserts a unique uppercase GUID at each match.
- **`$(guidx)`** — Uses the matched text as a key: each distinct original value gets one new GUID, and repeated occurrences of the same original value receive the same new GUID.

**Example:** To replace all GUIDs in a file — including repeated ones — while preserving uniqueness relationships, use the regular expression:

```
[a-fA-F0-9]{8}[-]?([a-fA-F0-9]{4}[-]?){3}[a-fA-F0-9]{12}
```

with `$(guidx)` as the replacement. Every GUID will be replaced, and any original GUID that appeared more than once will consistently map to the same new value.

## The Replace Dialog

![](https://github.com/dnGrep/dnGrep/wiki/Images/replace-window.png)

Clicking **Replace** opens the Replace dialog, where you can review matches and decide which ones to apply.

The following actions are available:

- **Replace in files** — Marks all matches in all files for replacement and runs the replace immediately.
- **Replace in file** — Marks all matches in the current file for replacement.
- **Replace** — Marks only the currently highlighted match for replacement.

Use the **Next** and **Previous** buttons to move between matches within the current file, or to navigate to another file.

Use the **Undo** buttons to change your selections before the replace is applied.

Click **OK** to close the dialog and begin replacing all marked matches.

After the replace is complete, all changes can be rolled back using the **[[Undo]]** button.
