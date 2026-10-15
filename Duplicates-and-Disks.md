> 🌐 **Language / 語言**: **English** · [繁體中文](Duplicates-and-Disks-zh-Hant)

# Duplicates, missing files, and disks

## Duplicate copies

Camera JPEG + RAW, a phone backup, and a folder you copied “just in case” often mean three files of the same picture.

Open **Duplicates** in the sidebar or press **⌘⇧D**. Compare side by side, then:

| Keep | Default key |
|---|---|
| Left file | **A** |
| Right file | **D** |
| All of them | **S** |
| Confirm: send the others to Trash | **Enter** after you chose a keeper |

**P** full-screens the selected copy; **P** or **Esc** returns to the comparison. Review before confirming — Trash is the real macOS Trash.

This is one of the fastest ways to get space back on a travel disk.

## Missing files

If a file was renamed, moved, or deleted outside RollTag, it shows up under **Missing**. It is not silently dropped. When the original path is gone, cached thumbnails for that file are removed too.

## Unplug and plug again

Warehouses are allowed to go **offline**. Unplug the drive:

- Search will not list those files while the disk is away.
- Tags and the index stay **on the disk** (`.rolltag/` next to your media).

Plug it back in and RollTag reads that data again. You do not start from zero.

Rescan online warehouses with **⌘R** after you dump a new card into the same folder.

## Where data lives

| What | Where |
|---|---|
| App settings, warehouse list, optional API keys, shortcuts | `~/rolltag/config.json` on this Mac — do not share this file |
| Downloaded on-device AI models | `~/rolltag/models/` (Florence-2, RAM++) |
| Place-name cache from GPS | `~/rolltag/geocode-cache.json` |
| Tags, index, thumbnails, GPX tracks & folder clock offsets | `<warehouse>/.rolltag/` on the **disk that holds the files** |

Deleting a warehouse in the app only removes the registration. **It does not delete photos or videos.**

## Trim (optional, video only)

If you only need a few seconds from a clip: select **one** video, click **Edit** on the right, set in/out, export with the system save panel. Saving **inside** the warehouse records the new file; saving **outside** only writes a movie. Photos cannot be trimmed here.
