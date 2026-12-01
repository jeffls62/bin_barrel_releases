# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.9** (2026-12-01) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.9)

**Bin & Barrel Server's self-update fixed** (your report, Dec 1: "stopped with code 2" on the PMB server). The server ran the Windows installer from inside its own Python, so the installer couldn't replace that Python and its files while they ran, and gave up (nothing was changed; the server kept running). Now the server checks the download, copies the database and keeps its engine for a roll-back as before, then hands over to a script that runs on its own (outside the server task, or as the one-time task "Bin and Barrel Update" where Windows doesn't allow that): it stops the task "Bin and Barrel Server", waits for this installation's programs to stop (and closes an open Bin & Barrel window), runs the installer silently, notes that the new version must prove it starts, and starts the server task again - also when something failed. Every step goes into `C:\ProgramData\BinBarrel\server_update.log`. The PMB server needs one install by hand to get this version (its 1.0.5 has the old way). New: desktop/tests/test_server_update.py (run by run_all.sh) and the workflow **Server update check** (build-desktop.yml, which replaces the old preview build), which runs the whole update on a GitHub Windows machine.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
