# Windows Smart App Control Compatibility Notice

## Overview

dnGrep may be blocked from running if **Windows Smart App Control (SAC)** is enabled on your system. SAC is a Windows 11 security feature that blocks applications that don't meet its trust requirements. While dnGrep itself is code-signed, some of the third-party libraries it bundles (for PDF, Office document, archive support, and other application features) are not individually signed, which can trigger SAC.

> **Note:** SAC is a Windows 11-only feature. Windows 10 and earlier are not affected.

For more information, see the [Windows Smart App Control FAQ](https://support.microsoft.com/en-us/windows/smart-app-control-frequently-asked-questions-285ea03d-fa88-4d56-882e-6698afdb7003).

## Solution: Disable Windows Smart App Control

Unlike Windows SmartScreen, SAC does **not** offer a "Run anyway" bypass option — if SAC blocks an application, the only solution is to disable SAC.

> !! **Important:** Once SAC is turned off, it cannot be re-enabled without reinstalling Windows. Consider this before making the change.

> !! **Important:** Disabling SAC will affect all applications, not just dnGrep.

### Steps to Disable SAC

1. Open **Windows Security** (search for it in the Start menu)
2. Click **App & browser control**
3. Click **Smart App Control settings**
4. Select **Off**

SAC has three modes:

| Mode | Behavior |
|---|---|
| **On** | Blocks apps that don't meet trust requirements |
| **Evaluation** | Silently monitors apps to determine if SAC is suitable for your usage |
| **Off** | Disabled — all apps are allowed to run |

### Check Current SAC Status

If you're unsure whether SAC is enabled, follow steps 1–3 above and check the current setting before making any changes.

## Code Signing

dnGrep is code-signed via [SignPath](https://signpath.io). For details, see the [dnGrep Code Signing Policy](README.md#code-signing-policy).

## Still Having Issues?

If dnGrep still doesn't run after disabling SAC:

1. Try running dnGrep as Administrator (right-click the executable > **Run as administrator**)
2. Ensure Windows is fully up to date
3. Report the issue on the [dnGrep GitHub Issues page](https://github.com/dnGrep/dnGrep/issues)

Only download dnGrep from the official website: [dngrep.github.io](http://dngrep.github.io/) or via [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/): winget install -e \--id dnGrep.dnGrep
