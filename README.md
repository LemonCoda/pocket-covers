# PocketCovers

## Quick install

**Requires:** Your own artwork (use [Mini Scraper ↗](https://github.com/tzubertowski/mini-scraper-cfw), [LaunchBox ↗](https://www.launchbox-app.com/) or a similar tool)

1. Open the [web app](https://lemoncoda.github.io/pocket-covers/) in desktop **Chrome or Edge**.  
   (or [Download ZIP](https://github.com/LemonCoda/pocket-covers/releases/download/v0.6.27/PocketCovers-0.6.27.zip) → extract → open **PocketCovers.html**)
2. **Choose SD card → select the root of the SD card itself (the root folder contains Assets etc.) → allow read/write access → Install Core.**
3. Put all of your Artwork into the Imgs folder of each system `Assets\<system>\common\Imgs`. **You'll need to supply your own artwork** (see section "Artwork" below).
4. Then **Build Covers**.
5. Safely eject the card. On your Pocket, open **openFPGA → Pocket Covers → Run**.

**Artwork:**  
**You'll need to supply your own cover art.** Use scraping tools like [Mini Scraper ↗](https://github.com/tzubertowski/mini-scraper-cfw) or [LaunchBox ↗](https://www.launchbox-app.com/).  
Create an `Imgs` folder for each system at `Assets\<system>\common\Imgs` and put your scraped artwork in there. Image filenames must match ROM names, example: `Assets\GB\common\Imgs\GBgame.png` → `Assets\GB\common\GB roms 1\GBgame.gb`  
Your subfolder structure for your ROM files can stay as it is.

## In action

<img src="preview.webp" width="640" alt="PocketCovers systems menu, Game Boy and Game Boy Advance artwork views">

## Key Features

- Display mini cover art.
- View full screen cover art in higher resolution.
- Move across pages using ↑/↓ for continuous scrolling.
- Fast, easy and performant.
- Super easy and low weight installer. Only using a single .html file for installation. Working fully offline too.

## Supported Systems

**Game Boy** · **Game Boy Color** · **Game Boy Advance** · **Nintendo Entertainment System** · **Super Nintendo** · **Game Gear** · **Master System** · **Mega Drive / Genesis** · **PC Engine** · **Atari Lynx**

## Further notice

This is a cover art viewer for the Analogue Pocket. As of now Analogue doesn't allow starting other cores from an already running core, therefore it is not possible to start games within this cover art viewer.
