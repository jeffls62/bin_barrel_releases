# Bin & Barrel releases

What installed copies of **Bin & Barrel** read to update themselves: `latest.json` names the newest version and its
installers: in `files/<version>/` here, or on this repository's [Releases page](https://github.com/jeffls62/bin_barrel_releases/releases). Laptops and bar desktops update when the app starts; the PMB server (Bin & Barrel Server)
right after its nightly import and database copy. Never any data here.

**Current version: 1.0.22** (2026-12-05) - [release page](https://github.com/jeffls62/bin_barrel_releases/releases/tag/v1.0.22)

**Wall pricing** (your request and answers, Dec 5): **Reports → Wall pricing** lists every keg on tap - Tap, Beverage, **Type** (Beer, Cider, Cocktail, Wine, Non-Alcoholic), **Style** (PourMyBev's), Brewery, Keg size, Keg cost, **Cost / oz** (over the ounces it can sell after line cleaning; point at it for the workings), **Price for margin**, **Price now** (PourMyBev's, red when below) and **Margin now**. **Gross margin wanted** at the top re-prices every keg as you type (only this report; **Make N% my target margin** saves it to Settings); Show one type; Save for Excel… (CSV) and Print…. **Line cleaning in the price for your margin is now one cleaning every two weeks** (your answers: everywhere, part of two weeks rounded up): cleanings = the days the keg should last ÷ 14, rounded up (at least one) × Settings' beer lost per line each cleaning - in Wall pricing, the keg windows, Cooler and Keg ledger (before: cleaning ounces per day from the data). With an older server engine the app falls back to the old sum. test_wall_pricing, and Wall pricing checks in test_kegfix.

Made by `tools/publish_release.py` in the Bin & Barrel repository (docs/RELEASING.md).
