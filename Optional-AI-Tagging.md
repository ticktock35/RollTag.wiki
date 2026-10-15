# Optional AI tagging

Import **never** runs AI automatically. You can browse, play, search, and hand-tag without any setup or API key.

When you do want AI to help tag large batches of footage and photos, RollTag prioritises **on-device local AI** so your media never leaves your Mac. Cloud models are optional fallbacks.

Suggestions can sometimes be imperfect (place, mood, accessories, or specific people). Review AI tags after batch runs. People, client names, and specific project codes should still be tagged by hand.

---

## 1. Local on-device AI (Default & Private)

Under **Settings → AI (⌘,)**, on-device AI is enabled by default. Frames are processed entirely on your Apple Silicon / Mac hardware. Nothing is uploaded to any server.

RollTag offers three local vision engines:

| Engine | Download Size | Best For |
|---|---|---|
| **Apple Vision** (Default) | **0 MB** (built into macOS) | Zero storage impact, instant start. Detects human presence, age demographics (adult, child, senior), framing (portrait, waist-up, wide), accessories (sunglasses, eyewear, beanies), OCR text, scenes, and animals. |
| **MS Florence-2 Base** | **~370 MB** | Detailed visual descriptions, dense scene captions, and context-rich keyword tags. |
| **RAM++** (Recognize Anything Plus) | **~2.8 GB** | Massive open-vocabulary tagging across thousands of fine-grained categories and objects. |

### Download on demand
- You do **not** need to download models in advance.
- When you first run AI tagging or select a model in Settings, RollTag prompts you with the exact download size before downloading.
- You can confirm the download, switch to the built-in Apple Vision engine (0 MB), or fall back to cloud keys.
- You can delete installed models anytime in **Settings → AI** to free up disk space.

---

## 2. Cloud AI fallbacks (Optional)

If you turn off local AI or want external model opinions, you can configure cloud API keys in **Settings → AI (⌘,)**:

- **Google Gemini:** create a key in [Google AI Studio](https://aistudio.google.com/api-keys)
- **OpenAI:** create a secret key in [OpenAI API keys](https://platform.openai.com/api-keys)

Usage is billed by those providers. API keys are stored only in `~/rolltag/config.json` on this Mac.

---

## How to run AI tagging

AI works on both **photos and videos** (decoded keyframe). Audio-only files, tiny thumbnails, and unreadable files are skipped.

### Single file / Selected files
1. Select one or more files in the grid.
2. Click **AI tag** in the right inspector or press **⌥⌘T**.
3. When suggestions return:
   - Press **Done** or **Return** to keep the tags.
   - Press **Cancel** or **Esc** to discard them.

### Batch tagging
- Right-click **Untagged** in the sidebar, or select multiple files in the grid and right-click → **AI batch tag**.
- Files are processed one by one and saved immediately — **no confirm dialog per file**. Check the results afterwards.
- **Untagged** in the sidebar only processes items with **zero tags**. To overwrite tags on previously tagged files, select them in the grid and run batch tag again.
- A new AI pass **replaces previous AI tags**, but **keeps your hand tags**.
- For batches larger than 10 files, a **Stop** button is available in the progress bar. Finished files retain their tags, and remaining files are safely skipped.

---

## Smart helpers during tagging

- **GPS reverse geocoding:** When a photo or video contains GPS coordinates (from camera EXIF or applied GPX tracks), RollTag reverse-geocodes the location into city, region, and country tags. Coordinates within ~1 km are cached locally (`~/rolltag/geocode-cache.json`) to minimise network lookups.
- **Vision people gate:** Before assigning people or portrait tags, the on-device Apple Vision detector checks for real human bodies and faces. If no people are detected, hallucinated portrait or person tags are discarded.
- **Bilingual tags:** Non-English tags automatically map to corresponding English keywords, ensuring your library is searchable in both Traditional Chinese and English.
