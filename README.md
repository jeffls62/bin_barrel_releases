# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.11** (2026-12-02) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.11)

**Imports are all or nothing, with an undo point** (your question, Dec 1): before each import the database is copied next to it (`master_beer.before-import-YYYYMMDD-HHMMSS.sqlite3`, checked; the last 3 kept: restore one to take back a bad import), the import runs on a working copy, and only when all of it succeeded does the working copy go in place, in one step SQLite makes all-or-nothing - a failure or a crash part-way leaves the database exactly as it was (before, an import saved in several steps). Saves from any window, and delivery files, wait for an import in progress instead of running alongside (`DB_WRITE_LOCK`), so none is lost. New test desktop/tests/test_safe_import.py (run by run_all.sh). **Daytime imports** (your request, Dec 1: PourMyBev writes a backup 4-6 times a day): every hour at :30 Bin & Barrel Server imports PourMyBev's newest backup if it is new and at least 10 minutes old, so the tap wall follows busy days (levels, run-out colours, keg swaps from the PMB Wall). Not in the nightly import's hour; only the import - the database copy, the zip for Google Drive and the update check stay once a night, so laptops' own data still refreshes daily. **Settings → Updates** (server part): "Import new PourMyBev backups during the day", on to start, with the last daytime import. The catch-up at start and the daytime imports share one check (`import_if_new`). Nothing counts differently. test_catchup.py covers when it runs, the switch and that no copy is made.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
