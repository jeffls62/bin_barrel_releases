# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.20** (2026-12-04) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.20)

**Put back on a tap** (your report, Dec 4: while rearranging taps, a Move onto a tap that had a keg finished that keg, and it then couldn't go on another tap). A finished keg's editor has **Put back on a tap**: pick an empty tap (and Back on at, blank = when it came off, or when that tap's last keg left); it goes back on with the same keg number, cost, size and pours so far, off tap only in between. **Undo the last move** makes it finished again. Engine: `put_back_on_tap`, `/api/put_back_on_tap` (API 7), `keg_moves.left_at`. test_put_back, and a check in test_editing.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
