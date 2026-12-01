# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.4** (2026-12-01) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.4)

**The dock** (your choice, tried on the ui/docked-menus branch, Nov 30): the buttons along the top of the tap wall are replaced by a dock floating at the bottom centre, as on Fedora: coloured icons (Fluent Emoji Flat, MIT, bundled in desktop/ui/src/icons) for Receive kegs, Cooler, Keg ledger, Ordering · What-if planner, Planning, Sales trends, Supplier costs, Waste watch, Month-End · Settings, and **⋯ More** for the other windows, Refresh from the backup, Connect to…, Legend, User guide, About and **Exit Bin & Barrel**. Pointing at an icon gives its name; a dot under it means that window is open. Windows still open separately. **What-if prices preview live on the tap wall**: while a What-if window changes a beer's price, that tap is outlined dashed with its best-by and run-out colours at the new pace (the scenario's Ounces fall assumption, else 1% more ounces for each 1% off) and a line saying what changes; Reset or closing the window ends it; nothing real changes. **Show: All taps / Needing attention** on the tap wall: only taps whose bar or best-by pill is red or yellow, and empty taps (kept per computer). **Exiting**: closing the tap wall, More → Exit Bin & Barrel, or Ctrl+Q in any window closes every window and exits (before, each window had to be closed). New test test_quit.mjs. User guide: The Dock, The ⋯ More Menu and Previewing on the Tap Wall.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
