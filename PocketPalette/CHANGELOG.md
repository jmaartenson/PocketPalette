# Changelog

## [2.1.6] - 12/18/2026

- Fixed dye swatches that appeared black or showed the wrong colour in the 64-bit client.
- Added Bugman's Amber, Winter Sky Blue, Drunken Gobbo Green, Frosted Silver, and Alehouse Gold from Keg End.

## [2.1.5] - 11/29/2026

- Dye counts include every stack in your bags and bank. Reopening the picker clears counts for dyes you've used up.
- Typing punctuation such as `[` or `%` no longer breaks the dye search.
- The addon version appears in the top-right corner of the picker.
- The RoR addon site and Idrinth now use the same `PocketPalette` install folder.

## [2.1.4] - 11/28/2026

- Added the colours for Corsair Crocus and Dreadtide Teal from the Hanil Khar 2026 event.
- You can now download the optional dye updater separately from the [PocketPalette repository](https://github.com/jmaartenson/PocketPalette).

## [2.1.3] - 10/30/2026

### Main changes
- Added colors for dye IDs 650 to 652 from the Daemon Moon Rising 2026 event: Slaaneshi Porcelain, Obsession Obsidian, and Luscious Lilac.

## [2.1.2] - 04/04/2026

### Main changes
- Added dye IDs 638 to 649 from the Mitterfruhl Easter 2026 event to PocketPalette: Golden Griffon, Deathclaw Brown, Jade Temple Green, Reikwald Green, Hagercrybs Teal, Celestial Blue, Imperial Fleet Blue, Bogenhafen Violet, Carroburg Crimson, Talabec Red, Kindleflame, and Imperial Gold.

## [2.11] - 02/15/2026

### Main changes
- Dye data now loads from 2 places:
  - `PocketPalette.csv` (shipped with addon)
  - `data\\gamedata\\tintpalette_equipment.csv` (live game file)
- New dyes added in game can now show up without updating the addon/CSV.
- All dyes not in the shipped CSV will miss full color/detail data until the shipped CSV is refreshed.
- If a dye exists in both sources, the live game file wins.
- If a dye has no usable name in CSV, the addon now tries `GetDyeNameString(id)`.
- If a dye has no hue/color values at all, the addon now uses a visible fallback color (`127,127,127,255`) instead of leaving it blank.
- Added a simple cross-platform helper script: `sync_shipped_csv.py`.
  - It can pull `tintpalette_equipment.csv` from a user's game install and rewrite `PocketPalette.csv`.
  - It can also write to a temp output path first, so users can compare and only rewrite when needed.
- Shipped `PocketPalette.csv` was updated with new dye rows from current game data.
- Added dye IDs `624` to `637`: Myrmidian Bronze, Estalian Steel, Glowkelp Green, Novareno Blue, Estalian Indigo, Miramar Violet, Irrana Purple, Bilbali Brandy Red, Estalian Red, Fury's Blood-Orange, Obregon Orange, Durango Orange, Estalian Yellow, Estalian Tan.

### Tooltip and UI
- Hovering a dye row now shows a tooltip with:
  - dye ID
  - data source
  - optional `Hue:` line when hue came from a different source
- Dye row tooltip hover handlers were added in `PocketPalette.xml`.
- Tooltip scale is reduced while hovering a dye row and restored on mouse-out.

### Stability improvements
- CSV row parsing is more tolerant of incomplete/odd `BuildTableFromCSV` rows.
- Specular dye detection is more accurate when specular RGB exists but specular intensity is missing.
