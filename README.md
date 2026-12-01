# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.5** (2026-12-01) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.5)

**Tap wall colours** (your choice, Dec 1, after 28 of 29 taps showed as needing attention on your data): the best-by pill is **red only once the keg is past its best-by date**; still fresh but it won't sell out in time at its recent pace (it was red), only just (at risk), or not pouring lately is **yellow**; green unchanged. **An empty keg has no best-by pill** (its bar already says Empty in red; an empty keg left on a tap counted hundreds of days past best-by). **Needing attention** shows only taps with a red bar (empties within Plan for, or empty), a red pill (past best-by) or no keg; yellow shows under All taps, and a line under the cards says how many taps are not shown, with Show all taps. A tap's window: "Won't sell out in time" and its suggested sale price are now on yellow; an empty keg gives only why its bar is red. **The Ordering… button under the run-out strip is gone** (the dock's cart opens Ordering). **The dock is a strip along the bottom of the tap wall** (your choice, Dec 1) instead of floating over the last row of taps. Nothing counts differently: only colours and which taps the switch shows.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
