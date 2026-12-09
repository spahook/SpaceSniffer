# SpaceSniffer 2.2.0.27 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2.2.0.27-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-2.9_MB_ZIP_archive-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

**SpaceSniffer** draws a treemap of a drive or folder: every file and directory becomes a rectangle whose area matches its size, so the space hogs are visible before a single report is opened.

<p align="center">
  <a href="https://www.uderzo.it/main_products/space_sniffer/files/spacesniffer_2_2_0_27_x64.zip" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-SpaceSniffer_2.2.0.27_%C2%B7_2.9_MB_ZIP_archive-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download SpaceSniffer">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.2.0.27 (x64 build, 25 March 2026) |
| **OS** | Windows 11, Windows 10, Windows 8.1, Windows 7 (64-bit) |
| **License** | Freeware (donationware) |
| **Size** | 2.9 MB (ZIP archive) |
| **SHA-256** | published in the release assets |

## Description

The window opens empty and asks for a path. Point it at `C:\` or at a single folder, and the scan fills the canvas with nested rectangles. Colour separates folders from files and marks compressed and sparse entries; the status bar keeps a running total of scanned bytes and free space. Double-click a rectangle to zoom into that branch, right-click for the context menu, press Backspace to climb out. Nothing is cached between runs, so a second scan after a cleanup reflects the disk as it is now.

Zooming is the part that sells the tool. On a volume with two million files the canvas stays readable because detail is drawn only for the area in view, and the eye lands on the one rectangle that takes a third of the screen. That rectangle is usually a folder nobody remembered: an old `Windows.old`, a VM image, a hibernation file, a cache directory belonging to a browser profile that has not been used since spring.

Filters narrow the picture without rescanning. The syntax is a semicolon list, where a leading `>` or `<` sets a size bound and a wildcard matches names or extensions:

```
;*.iso; >500mb
;*.log; <1kb
;node_modules
```

The first line keeps ISO images above 500 MB, the second finds log litter under a kilobyte, the third collapses every `node_modules` folder. Filters apply to the current scan, so switching between them costs a repaint rather than another pass over the disk.

The 2.x line added a 64-bit executable, and 2.2 detects per volume whether alternate data streams are supported; where they are not, the ADS option greys out. Network shares and mapped drives still go through an ordinary directory walk: they work, they are just slower and depend on what the share exposes.

Everything ships in one archive with no installer. Copy the folder to a USB stick, run it on a machine that has never seen the tool, delete the folder afterwards. No registry keys, no services, no background process.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10, Windows 8.1, Windows 7 |
| Architecture | x64 (a 32-bit build of the same version is offered separately) |
| RAM | 128 MB free for local scans; large volumes use more |
| Disk | none beyond the 2.9 MB archive |
| File systems | NTFS, ReFS, FAT32, exFAT; network shares over SMB |
| Rights | Administrator for full coverage of protected folders |

## Install

1. Download `spacesniffer_2_2_0_27_x64.zip` and unpack it into a folder you can write to, for example `C:\Tools\SpaceSniffer`.
2. Run `SpaceSniffer.exe`. The archive holds the executable and its licence text, nothing else.
3. In the dialog, pick a drive or drag a folder onto the window.
4. For a system volume, close the app and start it again with **Run as administrator**; otherwise `System Volume Information` and parts of `Users` come back as inaccessible.

## Silent install

There is no installer to run silently. The unattended equivalent is an unpack and a launch, which is what a deployment script does:

```powershell
Expand-Archive .\spacesniffer_2_2_0_27_x64.zip -DestinationPath C:\Tools\SpaceSniffer -Force
Start-Process C:\Tools\SpaceSniffer\SpaceSniffer.exe
```

For a fleet, copy the unpacked folder to a share and point a shortcut or a scheduled task at the exe. Updates are a folder replacement; there is no upgrade path to preserve because the program keeps no state outside its own directory.

## Verify the download

```powershell
Get-FileHash .\spacesniffer_2_2_0_27_x64.zip -Algorithm SHA256
```

The value must match the line for `spacesniffer_2_2_0_27_x64.zip` in `SHA256SUMS.txt` from the release assets. `certutil -hashfile spacesniffer_2_2_0_27_x64.zip SHA256` gives the same digest on a machine without PowerShell 7. A mismatch means the archive was altered in transit or repacked by a third party; download it again from the release page.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Canvas stays blank after choosing a drive | The path is a shortcut or a library, not a file-system folder | Drag the drive letter itself, or paste `D:\` into the path box |
| Large parts of `C:\` show as inaccessible | The process runs unelevated | Restart with **Run as administrator** |
| Scan of a mapped drive takes minutes | SMB walk, no file-table access | Scan from the file server itself, or accept the slower pass |
| ADS checkbox is greyed out | The volume does not support alternate data streams | Expected on FAT32 and exFAT; nothing to fix |
| Tooltip is clipped at the screen edge | Fixed in 2.2.0.27 for scaling above 100% | Update from an older 2.0 build |
| SmartScreen blocks the exe | The binary is not code-signed | Choose **More info → Run anyway**, or verify the hash first |

## FAQ

**Does SpaceSniffer delete anything on its own?** No. Deletion is a manual action from the context menu, and the file goes to the Recycle Bin unless it is too large for it.

**Is it really portable?** Yes. The archive contains the executable; settings live in a file next to it, and removing the folder removes the tool.

**Can it scan a NAS or a phone?** A share mounted as a drive letter or reached by UNC path is scanned through the ordinary directory walk. MTP devices do not appear as file-system paths and are not supported.

**Why does the map show a folder larger than the drive?** Hard links and reparse points can be counted more than once. The 2.2 line detects reparse points to avoid loops; junction-heavy volumes still overstate totals.

Unpack the archive into `C:\Tools`, start the executable as administrator, and the first scan of the system drive shows which three folders hold most of the volume.
