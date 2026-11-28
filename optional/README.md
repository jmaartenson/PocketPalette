# Update the PocketPalette dye list

Use the updater to copy new dyes and updated colours from your installed game into PocketPalette. You need Python 3.8 or later.

1. Select `sync_shipped_csv.py` in this folder on GitHub, then click **Download raw file**. Save it beside `PocketPalette.csv` in your installed `Interface\AddOns\PocketPalette` folder.
2. Open a terminal in that folder. Run the command for your system, replacing the example path with the game folder that contains `data.myp`.
3. Check the reported additions and updates. To write them to `PocketPalette.csv`, run the same command again without `--dry-run`. Reload the UI with `/reloadui` to load the new colours.

**Windows (PowerShell)**

```powershell
py -3 .\sync_shipped_csv.py --game-dir "C:\Return of Reckoning" --dry-run
```

**Linux, macOS or WSL**

```sh
python3 ./sync_shipped_csv.py --game-dir "/path/to/Return of Reckoning" --dry-run
```

To save a separate copy, replace `--dry-run` with `--output PocketPalette.updated.csv`.
