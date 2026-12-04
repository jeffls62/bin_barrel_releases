# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.19** (2026-12-04) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.19)

**Cider and Cocktail categories, matching PourMyBev** (your answers, Dec 4). The categories are now **Beer, Cider, Cocktail, Wine and Non-Alcoholic**, the same as PourMyBev's product types (Kombucha and Coffee count as Non-Alcoholic); every drop-down that picks a category has the same list. **Liquor is now Cocktail**: on first start every keg, bottle and product marked Liquor becomes Cocktail (one line in the edit log), and the 354 oz size is named Cocktail. The **Brief Report** has Cider and Cocktail sections (Beer, Cider, Cocktail, Wine, Non Alcoholic Bev). A product whose **PourMyBev type** is set or changed (other than Beer) gets a line in the edit log and a note after the import, e.g. "PourMyBev type 3 (Cocktail) on 'House Margarita' - counted as Cocktail", so the type numbers can be checked; an unknown number says so.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
