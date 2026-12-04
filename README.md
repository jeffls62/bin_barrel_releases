# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.21** (2026-12-04) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.21)

**Rearrange taps** (your request and answers, Dec 4): a **Rearrange taps…** button on the tap wall opens one window with every tap and its keg; pick each keg's new tap - trades and loops in one go, **To the cooler (part-full)**, **Comes off** (with why), and kegs in the cooler or finished in the last 14 days back on. Two kegs on one tap shows a red box and blocks the button; nothing changes until **Rearrange**, and one Undo puts everything back. **A part-full keg back in the cooler** (your answer: still inventory, not waste, written off later if it doesn't go back on): it is "in the cooler" (tap 0), Month-End counts what is left as inventory, the Cooler window lists it, Move puts it back on, Write it off finishes it then. **A keg that came off by mistake** goes back on a tap or **in the cooler** from its keg editor in the Keg ledger (Came off and why cleared). **A single Move no longer finishes a keg** (your answer (a)): a keg already on that tap trades places. Engine: `rearrange_taps`, `undo_rearrange` (`/api/rearrange_taps`, `/api/undo_rearrange`, API 8), `tap_rearrangements`, `put_back_on_tap` to tap 0. test_rearrange, and Rearrange checks in test_editing.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
