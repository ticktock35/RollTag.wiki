> 🌐 **Language / 語言**: **English** · [繁體中文](GPX-Tracks-and-Geotagging-zh-Hant)

# GPX tracks and geotagging

Many mirrorless and cinema cameras (Sony, Canon, Nikon, Fujifilm, RED, Blackmagic) do not have built-in GPS to preserve battery.

If you record a track with a smartphone app, Garmin, Apple Watch, or outdoor GPS handheld, RollTag can import that `.gpx` file and interpolate geographical coordinates onto your footage and stills.

**Important:** RollTag stores coordinates inside the local warehouse index (`<warehouse>/.rolltag/`). **Your original media files and camera EXIF are never modified or rewritten.**

---

## 1. Import a GPX track

1. Ensure the destination warehouse drive is connected.
2. Go to **Warehouse → Import GPX…** in the top menu bar, or right-click any folder or warehouse in the sidebar and choose **Import GPX…**.
3. Select your `.gpx` track file.
4. The track appears in the left sidebar under the **GPX** section.
5. Importing creates a local copy inside `<warehouse>/.rolltag/` so the track stays with the disk even when unplugged.

---

## 2. Apply a track to a folder

Importing alone does not assign coordinates yet. To link a track with your photos and videos:

1. In the sidebar folder tree, right-click the warehouse root or a specific shoot folder (e.g., `2024-Helsinki`).
2. Choose **Apply GPX**, then click the imported track name.
3. RollTag scans all media within that folder and subfolders:
   - Any photo or clip whose capture timestamp falls within the GPX track duration is linked.
   - Files without GPS receive interpolated latitude, longitude, and elevation.
   - Files that already had camera GPS keep their original coordinates, but still appear under that GPX item for easy browsing.
4. Clicking that GPX track in the sidebar lists all photos and videos taken along the journey.

---

## 3. Camera clock offset (Time correction)

Camera clocks often drift by a few seconds or minutes compared to atomic GPS satellite time, or you may have forgotten to change time zones when traveling.

To adjust the time offset:

1. Right-click the folder with the applied GPX track.
2. Select **Camera Clock Offset…**
3. Enter the time difference in minutes (positive if the camera is ahead of GPS, negative if it is behind).
4. RollTag recalculates the interpolation matching the corrected timestamp.

---

## 4. More details

- **Nested folders:** If a child folder applies a different GPX track, the child folder's assignment takes precedence over parent folders.
- **Reverse geocoding:** When running AI tagging or searching, coordinates assigned via GPX automatically benefit from local reverse-geocoding into city, region, and country tags.
- **Audio files:** Audio-only files do not receive geotags.
- **Removing a track:** Right-click the folder and choose **Remove GPX** to unbind the track from that directory.
