<h1 align="center">Kontakt Library Manager</h1>

<p align="center">Browse your Kontakt 8 collection, restore missing artwork and see how much space each library uses.</p>

<p align="center">
  <a href="https://github.com/DavidPankov-Dev/Kontakt-Library-Manager/releases/latest"><img src="https://img.shields.io/github/v/release/DavidPankov-Dev/Kontakt-Library-Manager?label=release&amp;color=86d7bd&amp;labelColor=30363d" alt="Release"></a>
  <img src="https://img.shields.io/github/downloads/DavidPankov-Dev/Kontakt-Library-Manager/total?color=91bdff&amp;labelColor=30363d" alt="Downloads">
  <img src="https://img.shields.io/badge/Windows-x64-91bdff?labelColor=30363d" alt="Windows x64">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a>　 /　 <a href="https://github.com/DavidPankov-Dev/Kontakt-Library-Manager/releases/latest"><b>Download for Windows</b></a></p>

![Collection sorted by size with library details and a video preview](docs/screenshots/collection-en.png)

## First launch

1. Open the [latest release](https://github.com/DavidPankov-Dev/Kontakt-Library-Manager/releases/latest). Under **Assets**, download `Kontakt-Library-Manager-v1.5.0.zip` for this release. The source archives contain developer files.
2. Extract the entire folder to a writable location on 64-bit Windows. Keep `image`, `Runtime` and the DLLs beside `Kontakt Library Manager.exe`.
3. Run the EXE, choose English or Russian and add the parent folder containing your libraries. Add more folders for other drives, then click **Scan**.
4. If the index is missing, open Kontakt 8 standalone, close it and press **F5** in the manager.

Scanning reads the collection locally. You can search by instrument, developer, tag or SNPID, sort by size and mark favorites. Press **Ctrl+F** to search, **Ctrl+1** or **Ctrl+2** to toggle a side panel and **F1** for the guide.

## Restore artwork

The Windows archive includes **303 covers, 292 banners and 17 Classic wallpapers**. The manager offers matches for review. It does not install all images on startup.

| Where | What to do |
| --- | --- |
| **Find missing artwork** above the collection | Check the previews, select the correct libraries and apply. |
| **Artwork** on the right | Pick a file or bundled banner. Adjust horizontal position, vertical position and zoom separately for each image. |
| **Classic** above the collection | Review blank side panels. Check the narrow preview before saving. |
| **Artwork → Classic side pane** | Reframe one existing wallpaper or select **Bundled** when available. Choose **Center in pane** if the title is cut off. |

![Typewriter cover and banner controls in the artwork editor](docs/screenshots/artwork-en.png)

Classic writes `wallpaper.png` beside the library’s NICNT file. Bulk mode skips existing wallpapers and detected wide images inside NICNT files. Detection is approximate. Check the library path separately if Kontakt says “Library not found”.

## Websites and demos

The offline catalog contains 48 library entries. **Find links** at the bottom left offers to fill missing websites and videos. Online searches send the library name and publisher to DuckDuckGo or to Brave Search if you enter an optional API key. Check matches before saving. Embedded YouTube playback uses WebView2. You can also open a video in your browser.

## Keep your collection safe

- Close Kontakt and your DAW before applying changes. Review paths before adding or removing entries. The manager can help separate eligible libraries grouped under the generic Kontakt bank.
- **Backups** covers NI Resources artwork. Back up your instrument folders, samples and Classic wallpapers separately. **Undo edit** reverses one supported change at a time.
- **Remove from Kontakt** keeps library files. **Delete from disk** permanently deletes the selected folder and bypasses the Recycle Bin. Hold the confirmation button for 1.2 seconds to proceed.
- To upgrade, extract the new release separately. Copy `Artwork Backups` and any personal additions to `image` without overwriting newer files. Preferences and favorites stay in your Windows profile.

Kontakt and licensed libraries are supplied separately. Use Native Access or the developer’s installer for commercial products. Artwork belongs to its respective owners.

[Release history](CHANGELOG.md) · [Report an issue](https://github.com/DavidPankov-Dev/Kontakt-Library-Manager/issues) · [Telegram](https://t.me/davidpankov)

Independent project by [David Pankov](https://github.com/DavidPankov-Dev). Not affiliated with Native Instruments.
