# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.8** (2026-12-01) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.8)

**Month-End reads when a backup was taken from its name** (your report, Dec 1: November's workbook still said "INCOMPLETE MONTH" in 1.0.7): data imported before 1.0.6, or by Keg Inventory Manager, has no recorded backup time, so Month-End now reads it from the name of the last backup imported (`sync_state.last_backup_source`, e.g. `2026-12-01_00-44 (folder)`); a month is complete when that is after the month ended. A name without a date changes nothing. test_catchup.py covers both.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
