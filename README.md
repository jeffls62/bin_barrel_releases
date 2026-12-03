# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.16** (2026-12-03) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.16)

**A Profit & Loss for the tap wall** (your request and answers, Dec 3): the Month-End box has a third tab, **P&L**, and the Month-End window a Profit & Loss section - Sales − COGS = **Gross profit**; your **overhead** lines; **Total overhead**; the beer poured but not sold, at cost (**comps**, **line cleaning**, **unaccounted / waste** after credits - your answer: taken off as cost lines); **Net profit**, for the month and the **year to date**, each with its % of sales (the spreadsheet's totals are Excel formulas). **Settings → Overhead** (a new tab) is the managed list: + Add a line, Change…, Remove…; three kinds - **Every month** (a dollar amount), **% of sales**, **One month only**; a changed amount applies from a month you choose, so earlier months' P&L stay as they were (Show earlier amounts); Remove… stops a line from a month or deletes it (a mistake). **Business year starts in** (January) sets the year to date. Sales not tied to a keg carry no cost and stay out, as in the keg rows (the P&L says how much). Overhead is Bin & Barrel's own data: on My Bin & Barrel data it is kept across refreshes. API version 6, database schema 4 (overhead_items). test_kegfix adds lines with the form and checks the window's net profit against the engine's own sums.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
