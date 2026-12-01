# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.10** (2026-12-01) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.10)

**Unassigned pours: Why it isn't counted** (your request, Dec 1): a new column says, for a run next to a keg of the same beer (that tap or the same controller, within 3 days), why its pours don't count - the keg was tapped after the run's first pour, came off before its last pour, or covers those times under another PLU - with one button for the fix (move Tapped / Came off, or give the keg this PLU; for a PLU mismatch also Add a past keg). Each fix asks first and is refused with the clash message if another keg was on that tap. **Combine two kegs that were one** (your request, Dec 1: kegs 19 and 38): keg editor → Combine with another keg (same tap and PLU) → the kept keg covers both times with both kegs' pours and keeps its own cost and details; the other is removed (new request `/api/combine_kegs`; refused for a moved keg or the other keg's credit). Nothing counts differently. test_kegfix covers both; user guide: Unassigned Pours, Combining Two Kegs.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
