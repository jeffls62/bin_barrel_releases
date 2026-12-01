# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.7** (2026-12-01) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.7)

**Add a past keg** (your requests, Dec 1, entering old kegs from Month-End reports): **Find a beer we've had** - type part of a name or a PLU and pick the beer; PLU, name, brewery, category and price fill in from PourMyBev's product list and size, cost and distributor from that beer's most recent keg (shaded until changed), so a keg no longer has to be received first. **Dates you can type** everywhere (dates.ts): every date and date-and-time field is a text box that takes 10/30/2026, 10/30/26 4:15 pm or 2026-10-30 16:15, shows "10/30/2026 4:15 PM", and has a 📅 button for the picker; a form refuses a date it can't read and says which. **A clash with another keg says what to change**: the message names that keg, when it was tapped or came off, and the time to use ("This keg's Came off must be on or before Nov 14, 2026 3:05 PM", or "Tapped must be on or after …"). **Keg editor: Why it came off** appears as soon as Came off has a date and saves with Save details (before, only a keg already saved as finished showed it, so it took a second edit); Ran dry early stays its own step. Nothing counts differently. test_kegfix covers the search, typed dates, the clash message and the reason.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
