# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.18** (2026-12-04) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.18)

**A moved keg's old tap stays empty** (your report, Dec 4: Miller Lite moved from tap 9 to tap 1 still showed on tap 9). The Move worked, but until PourMyBev is updated with Configure Valves its backups still show the beer on the old line, and each hourly import put that beer's name back on the old tap (no keg behind it; the keg, its pours and costs were on the new tap all along). The import now keeps the old tap empty until PourMyBev shows something new there. test_move_sync.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
