# Everything Configuration

[Everything](https://www.voidtools.com/) is a file indexing application that can dramatically improve search performance in dnGrep. Instead of recursively scanning directories and applying file filters, dnGrep can use Everything's index to instantly look up matching files.

> **When is Everything most useful?**
> You will see the biggest benefit when searching from the root of a drive or deep directory trees — for example, finding all `*.txt` files on `C:\`. For smaller directory trees, dnGrep's built-in search is nearly as fast.

## Prerequisites

- **Everything** must be installed separately. dnGrep works with either **Everything 1.4.1** or **1.5a**.
- **Everything SDK** — the correct version must be placed in the dnGrep application directory (see steps below).

## Setup Steps

### Step 1: Install Everything

Download and install Everything from [voidtools.com](https://www.voidtools.com/).

### Step 2: Install the Everything SDK

Choose the SDK that matches your installed Everything version:

| Everything Version | SDK Download | DLL to Extract |
|---|---|---|
| 1.4.1 | [Everything SDK](https://www.voidtools.com/downloads/#sdk) | `Everything32.dll` or `Everything64.dll` |
| 1.5a | [Everything SDK 3](https://github.com/voidtools/everything_sdk3/releases) | `Everything3_x86.dll`, `Everything3_x64.dll`, or `Everything3_ARM64.dll` |

Extract the DLL matching your dnGrep installation (32-bit, 64-bit, or ARM64) and copy it into the **dnGrep application directory**.

### Step 3: Restart dnGrep

dnGrep detects the SDK at startup. It tries to load the Everything 1.5a SDK first; if not found, it falls back to the 1.4.1 SDK.

Once detected, an **Everything** radio button appears in the file filters panel. Selecting it changes the top panel to an Everything search bar.

![dnGrep file filter panel showing the Everything option](https://github.com/dnGrep/dnGrep/wiki/Images/file-filter.png)

For search syntax details, see the [Everything search syntax documentation](https://www.voidtools.com/support/everything/searching/).

## Notes

- **dnGrep 4.4 and earlier** included the Everything SDK DLLs in the installer and portable zip. Starting with **dnGrep 4.5**, you must copy the SDK DLLs manually.
- Everything 1.5a supports [file content indexing](https://www.voidtools.com/forum/viewtopic.php?f=12&t=9793), but this feature is not available through the Everything SDK in dnGrep.



