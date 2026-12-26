<p align="center"><img src="assets/banner.svg" width="100%" alt="Sortriq — See where your space goes. Windows 10 and 11, x64."></p>

<p align="center"><strong>Explore your drives, compare files and free up space on Windows.</strong><br>
Free to use · No ads · No Sortriq account required</p>

<p align="center"><a href="https://github.com/BerlinTechSolutions/Sortriq-Releases/releases"><img src="assets/windows.svg" width="292" alt="View Windows releases"></a></p>

<p align="center"><a href="https://apps.microsoft.com/detail/9p52s10kh06g">Get Sortriq on Microsoft Store</a> · <a href="https://github.com/BerlinTechSolutions/Sortriq-Releases/releases/tag/v1.0.0">GitHub release 1.0.0</a></p>

<p align="center"><a href="#tour">Screenshots</a> · <a href="#install">Installation</a> · <a href="#faq">FAQ</a> · <a href="PRIVACY.md">Privacy</a> · <a href="TERMS.md">Terms</a> · <a href="#support">Support</a></p>

<a id="tour"></a>
## Where did the space go?

The **Dashboard** shows how much space is free and which file categories take up the most room. Select a category to inspect the files behind the total.

[![Sortriq Dashboard with a drive usage dial, cleanup tools and file categories](assets/dashboard.png)](assets/dashboard.png)

### Private Vault

[![Private Vault unlock screen with password and recovery key options](assets/private-vault.png)](assets/private-vault.png)

Sortriq creates two encrypted copies in folders you choose. The original files remain readable in their current locations.

### All drives

[![All drives showing four volumes and a low-space alert](assets/all-drives.png)](assets/all-drives.png)

Compare free space across connected drives and see which volume needs attention.

### Smart Organization

[![Smart Organization filtered to images with file sizes and modification dates](assets/smart-organization.png)](assets/smart-organization.png)

Filter by category, age or size, then preview the destination folders before moving files.

*Select a screenshot to see it at full size.*

| Task | Tools to try |
| --- | --- |
| Decide what to keep | Preview photos, videos, audio, PDFs and spreadsheets. Compare exact duplicates separately from similar photos. |
| Clean up | Review cache files, old downloads and large files. Check selected paths before confirming. |
| Make room on C: | Preview a transfer to another drive in Free Up C: Wizard. Review the result in Undo History. |
| Organize a collection | Preview proposed folders in Smart Organization before moving files. |
| Protect important folders | Add protected paths, check scan exclusions and keep independent backups. |

> [!WARNING]
> Back up important files first. Save the recovery key separately. Two folders on one drive cannot protect against failure of that drive.

<a id="install"></a>
## Windows installation

**Requirements** · Windows 10 or 11 on an x64 PC, Microsoft Edge WebView2 Runtime and space for a local index. Private Vault needs room for two encrypted copies, preferably on separate physical drives.

Install from [Microsoft Store](https://apps.microsoft.com/detail/9p52s10kh06g) or follow these steps for GitHub.

1. Open [official Windows releases](https://github.com/BerlinTechSolutions/Sortriq-Releases/releases). Read the release notes and download the x64 setup **.exe** and its matching **.sha256** file. GitHub’s automatic ZIP and tar archives contain this page’s materials.
2. In PowerShell, type `Get-FileHash -Algorithm SHA256 ` followed by the quoted path to the installer. Compare the result with the checksum. Stop if they differ. A matching checksum alone cannot verify the publisher.
3. Close Sortriq, run setup under your usual Windows account and follow the prompts. Keep Windows security protections enabled.
4. Open Dashboard, allow the initial scan to finish and try a few disposable files before any bulk action.

## Release history and updates

| Version | Availability | Highlights |
| --- | --- | --- |
| 1.0.0 | Microsoft Store and GitHub | First public release for Windows x64 |
| 0.1.9 | Private test build | File search under Explore, vault lock shortcut and updated English guide |

[Release history](https://github.com/BerlinTechSolutions/Sortriq-Releases/releases) is the official channel for installers and update instructions. Version 0.1.9 requires a manual upgrade. The Store edition receives updates through Microsoft Store.

<a id="faq"></a>
## Frequently asked questions

**Do my files leave my PC?**  
Scanning and indexing run locally. The index can contain filenames and paths. External links, optional payments and email use third-party services. See the [Privacy Policy](PRIVACY.md).

**Why hasn’t free space increased after cleanup?**  
Recycled files still occupy disk space. Inspect the Recycle Bin and restore anything you need before permanently deleting items.

**Can the developer unlock my vault?**  
No. Keep your recovery key offline. Optional local recovery requires prior enrollment, the same Windows profile, your registered email address and both vault copies. No email is sent. Anyone with access to that unlocked profile and the address could reset access.

**Can I undo every change?**  
No. Check Undo History for supported moves. Permanent deletion and loss of recovery credentials can be irreversible.

<a id="support"></a>
## Help and optional support

[Email the developer](mailto:mrberlinofficial44@gmail.com) with the Sortriq version, Windows version and steps to reproduce a problem. Remove personal paths and names from screenshots. Never send vault files, passwords, recovery keys or payment credentials.

**100% free with zero ads. Supporting is completely optional.** Use Support Dev in the app for India UPI options or choose a Buy Me a Coffee link below.

[Coffee · $3](https://buymeacoffee.com/sortriq/e/613791)  ·  [Burger · $7](https://buymeacoffee.com/sortriq/e/613794)  ·  [Pizza · $15](https://buymeacoffee.com/sortriq/e/613795)  ·  [Meal · $25](https://buymeacoffee.com/sortriq/e/613796)

---

© 2026 Sortriq. All rights reserved. Sortriq is proprietary software available free of charge. This repository hosts public documentation and release materials. The application source is private. Third-party components retain their respective licenses.

[Privacy Policy](PRIVACY.md) · [Terms & Conditions](TERMS.md) · [Official releases](https://github.com/BerlinTechSolutions/Sortriq-Releases/releases)
