> 🌐 **Language / 語言**: **English** · [繁體中文](Getting-Started-zh-Hant)

# Getting started

You need a **Mac with macOS 14 or newer**. No Apple Developer account.

## Install

1. Download the latest `.app` zip from [Releases](https://github.com/ticktock35/RollTag/releases).
2. Unzip and **drag RollTag into Applications**. If you leave it in Downloads, Finder’s Applications list will not show it.
3. First launch: if macOS blocks it, in Finder **right-click → Open**, then Open again. The build is signed locally, not from the App Store.
4. On macOS 26, the Apps / Gemini icon grids often hide unsigned local apps. Search in that grid, use Finder → Applications, or put it in the Dock.

Close the last window or press ⌘Q to quit.

To build from source, see the [README](https://github.com/ticktock35/RollTag/blob/main/README.md).

## Add a disk or folder (a warehouse)

Drag the folder or the whole external drive **onto the RollTag window**. You can also press **⌘O** or add a path in Settings.

That path becomes a **warehouse**. RollTag does not copy the files. It reads them in place.

- Scan runs **in the background**. Progress is on the left. A large disk can take a while; the Mac should stay usable.
- Files already known can show up in the grid before the walk is finished.
- Thumbnails are built when a cell actually appears, not for the entire disk at once — so thousands of 4K files should not freeze the machine on import.

> [!NOTE]
> **Initial database creation takes time:**
> When importing a large drive or folder containing thousands of photos and videos, RollTag needs time to scan file metadata (capture time, camera EXIF, GPS coordinates) and build the local index database.
> - Scanning and database indexing run entirely in the background; progress is displayed next to the warehouse name in the sidebar.
> - You **do not need to wait** for the entire database to finish building. Files can be clicked, previewed, played, and tagged as soon as they appear in the grid.
> - Full database creation only happens on the first import. Subsequent app launches or plugging the drive back in will load the index instantly.

You do **not** need to tag anything before you start looking.

## What RollTag recognises

- **Photos:** `heic`, `heif`, `hif`, `jpg`, `jpeg`, `png`, `webp`, `gif`, `tif`, `tiff`, `avif`, plus camera RAW (`arw`, `dng`, `cr2`, `cr3`, `nef`, `raf`, `raw`)
- **Video:** `mov`, `mp4`, `m4v`, `avi`, `mkv`, `mxf`, `webm`, `mpg`, `mpeg`
- **Audio:** `mp3`, `m4a`, `aac`, `wav`

Some containers (often AVI, MKV, WebM, MPEG, or odd HEVC/HDR) still **list** in the grid but may not play. You can still tag them by hand.

## First five minutes

1. Click a few stills and a few clips. The viewer shows the **original file** (not a tiny camera thumbnail).
2. Press **P** for full screen and flip through with **[** / **]**.
3. Tag two files by hand and type those words in the search field, so you know find-later works.
4. Try on-device AI tagging (**⌥⌘T**) — runs locally on your Mac with no cloud keys required.
5. Click the **book icon** at the top right of the toolbar or check the Help menu anytime to read the in-app User Guide.

Rescan disks that are currently online with **⌘R**.

## Removing a warehouse

Deleting a warehouse only **unregisters** the folder. **Files on disk are not deleted.**
