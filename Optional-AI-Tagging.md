> 🌐 **Language / 語言**: **English** · [繁體中文](Optional-AI-Tagging-zh-Hant)

# Optional AI tagging

Import **never** runs AI automatically. You can browse, play, search, and hand-tag without any setup or API key.

When you do want AI to help tag large batches of footage and photos, RollTag supports both **on-device local AI** (privacy-first, frames never leave your Mac) and **remote cloud LLMs** (encyclopedic landmark and scene knowledge).

Suggestions can sometimes be imperfect (place, mood, accessories, or specific people). Review AI tags after batch runs. People, client names, and specific project codes should still be tagged by hand.

---

## Model Comparison: Choosing the Right Engine

RollTag gives you the choice between three local on-device models and two remote cloud LLM providers:

| Model / Provider | Type | Download / Cost | Best For | Trade-offs |
|---|---|---|---|---|
| **Apple Vision** (Default) | Local | **0 MB** (macOS built-in) | Instant speed, zero disk footprint, rock-solid physical accuracy, people & face detection. | Limited vocabulary (~1,300 broad categories); no detailed object tags. |
| **MS Florence-2 Base** | Local | **~370 MB** (free) | Scene understanding, narrative context, balanced resource usage. | Descriptive captions can be broader than fine-grained keyword lists. |
| **RAM++** | Local | **~2.8 GB** (free) | **Highest keyword density & searchability** (45,000+ open-vocabulary labels). | Larger disk footprint (~2.8 GB); higher memory usage on large batches. |
| **Google Gemini** | Cloud | Free API tier available | Outstanding global landmarks, cultural events, travel sights, zero local storage. | Requires API key & internet; photos leave Mac; subject to daily rate limits. |
| **OpenAI ChatGPT** (GPT-4o) | Cloud | Paid API credits required | Professional stock-like taxonomy, fine lighting, composition, and emotional nuances. | Requires paid API billing; photos leave Mac; per-token cost. |

---

### In-Depth Analysis: The Three Local Models

#### 1. 🍎 Apple Vision (The Ground-Truth Guardrail)
* **How it works:** Directly leverages macOS Vision framework and Apple Silicon Neural Engine (ANE).
* **Strengths:** 
  - **Zero disk space & instantaneous (~15ms per frame).**
  - **Zero hallucination:** It never invents things that do not exist.
  - **Physical accuracy:** Calculates exact face sizes (distinguishing portrait特寫 from distant landscapes) and human body bounding boxes.
* **When to choose:** You want instantaneous tagging with zero download, or your Mac has limited disk space.

#### 2. 🔷 MS Florence-2 Base (The Contextual Storyteller)
* **How it works:** A 0.23B-parameter Vision-Language Foundation Model from Microsoft trained on FLD-5B.
* **Strengths:**
  - **Context-aware:** Excels at understanding relationships between people and environments (e.g. recognizing someone is visiting a historic snowy site rather than just seeing "snow").
  - **Lightweight balance:** At **only ~370 MB**, it downloads quickly and runs smoothly on any Apple Silicon Mac.
* **When to choose:** You want richer thematic tags than Apple Vision, but cannot spare 2.8 GB for RAM++.

#### 3. 🚀 RAM++ / Recognize Anything Plus (The Granular Tagger)
* **How it works:** A foundation model designed specifically for open-vocabulary image tagging with 45,000+ concepts.
* **Strengths:**
  - **Deepest keyword vocabulary:** Identifies specific clothing (`parka`, `beanie`, `sunglasses`), materials (`granite`, `bronze`), weather conditions (`frost`, `overcast`), and actions (`standing`, `walking`).
  - **Maximum searchability:** Perfect for photographers and videographers who want their media indexed like a commercial stock library.
* **When to choose:** You have enough SSD space (~2.8 GB) and want the highest density of searchable tags.

---

### In-Depth Analysis: The Two Remote LLMs

#### 1. 🌐 Google Gemini (1.5 Flash / 2.0 Flash)
* **Strengths:**
  - **Generous Free Tier:** Google AI Studio offers a free API key with a substantial daily quota, making it essentially free for personal use.
  - **Unrivaled Landmark Recognition:** Powered by Google's geospatial and web knowledge, it excels at identifying specific monuments, temples, churches, and travel destinations worldwide.
* **Weaknesses:** Strict cloud safety filters can occasionally block harmless photos, and frames are sent over the network.

#### 2. 🤖 OpenAI ChatGPT (GPT-4o / GPT-4o-mini)
* **Strengths:**
  - **Exceptional Instruction Following:** Outputs clean, highly structured tag categorizations without conversational fluff.
  - **Photographic Aesthetics:** Sensitive to photographic lighting styles (`top lighting`, `silhouette`, `low key`), shot compositions, and nuanced moods.
* **Weaknesses:** Requires a paid OpenAI account with pre-funded credits (no permanent free tier).

---

## Which Model Should You Use?

* **Family, Kids & Personal Archives:**
  👉 **Apple Vision** or **RAM++** (100% on-device privacy; private family moments never leave your Mac).
* **Travel, Vacations & City Sights:**
  👉 **Google Gemini** (Identifies foreign landmarks, famous squares, and tourist spots with zero local disk use).
* **Professional B-Roll & Filmmaking Assets:**
  👉 **RAM++** (for deep object/wardrobe keywords) or **OpenAI ChatGPT** (for cinematic lighting, shot type, and mood).
* **Everyday Laptop / Space-Conscious Setup:**
  👉 **MS Florence-2 Base** (Great sweet spot between rich tags and small ~370 MB disk footprint).

---

## Setup & Downloads

### On-Device Models (Download on Demand)
- You do **not** need to manually download model files before starting.
- Selecting **Florence-2 Base** or **RAM++** in **Settings → AI (⌘,)** or initiating a tag prompts a confirmation dialog showing the exact download size.
- You can delete installed models anytime in Settings to reclaim disk space.

### Cloud API Keys
1. Open **Settings → AI (⌘,)**.
2. Paste your key:
   - **Gemini:** create a key at [Google AI Studio](https://aistudio.google.com/api-keys).
   - **OpenAI:** create a secret key at [OpenAI API keys](https://platform.openai.com/api-keys).
3. Keys are stored locally in `~/rolltag/config.json`. Do not share this file.

---

## How to Run AI Tagging

AI works on both **photos and videos** (decoded keyframe). Audio-only, corrupted, or unreadable files are skipped.

### Single file / Selected files
1. Select one or more files in the grid.
2. Click **AI tag** in the right inspector or press **⌥⌘T**.
3. When suggestions return:
   - Press **Done** or **Return** to keep the tags.
   - Press **Cancel** or **Esc** to discard them.

### Batch tagging
- Right-click **Untagged** in the sidebar, or select files in the grid and right-click → **AI batch tag**.
- Files are processed sequentially and saved immediately (**no confirm dialog per file**). Spot-check results afterwards.
- **Untagged** in the sidebar only processes items with **zero tags**. To replace tags on previously tagged files, select them in the grid and run batch tag again.
- A new AI pass **replaces previous AI tags**, but **preserves your manual hand tags**.
- For batches larger than 10 files, click **Stop** anytime to halt processing. Completed files keep their tags.

---

## Smart Helpers & Guardrails

- **Vision People Gate:** Before assigning people or portrait tags, the on-device Apple Vision detector checks for real human bodies. If no real people are present, hallucinated portrait or person tags are automatically discarded.
- **GPS Reverse Geocoding:** When photos contain GPS coordinates (from camera EXIF or applied GPX tracks), RollTag reverse-geocodes them into city, region, and country tags. Coordinates within ~1 km are cached locally (`~/rolltag/geocode-cache.json`) to minimise network traffic.
- **Bilingual Tagging:** Non-English tags automatically map to English keywords, making your warehouse searchable in both Traditional Chinese and English.
