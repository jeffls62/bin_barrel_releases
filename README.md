# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.1** (2026-11-30) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.1)

**Linux: the AppImage installs itself as an app** - at its first start a downloaded AppImage offers to install itself in ~/Applications (a fixed name, so updates replace it), with an app-menu entry, its icon and a desktop icon; About shows where it is installed and can uninstall it (your data stays). The Windows build no longer prints Node's warning. This is the first version that reaches computers by automatic update.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
