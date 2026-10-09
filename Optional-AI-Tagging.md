# Optional AI tagging

Import **never** runs AI. Browse and hand-tag with no key.

Suggestions can be **wrong** (place, mood, keywords, who is in the frame). Remove bad tags. People, brands, and names you care about should still be tagged by hand.

## Keys

Settings → AI (**⌘,**). One key is enough; two platforms is more resilient.

- **Gemini:** create a key in [Google AI Studio](https://aistudio.google.com/api-keys)
- **OpenAI:** create a secret key in [OpenAI API keys](https://platform.openai.com/api-keys) (billing may be required)

Usage is billed by those providers. Keys are stored only in `~/rolltag/config.json` on this Mac.

## How to run it

Works on **photos and videos**. Audio, tiny files, and files that cannot be decoded are skipped.

- Select files, then **AI tag** on the right or **⌥⌘T**. When the model returns: **Done** / Enter keeps this round; **Cancel** / Esc drops it. (Esc leaves full screen first if you are full screen.)
- Or right-click **Untagged** in the sidebar, or right-click files in the grid → **AI batch tag**. Each file is saved as it finishes — **no confirm step**, so spot-check afterwards.
- Sidebar **Untagged** only sends files that have **no tags yet**. To replace a bad AI pass, select those files in the grid and batch-tag again. A new successful AI pass **replaces previous AI tags**; hand tags stay.
- More than 10 files: you can **Stop**. Finished files keep their tags; the rest are not sent.

GPS, when present, is reverse-geocoded into place tags (city / region / country) even if the model fails. Nearby coordinates (about 1 km) are remembered so every file does not hit the network. Folder names are only a hint; they are not written as tags.

On this Mac, Vision counts **people** (doll faces do not count) before the request. If nobody is there, portrait/name tags are not invented from the model.

Rate limits and timeouts often fail **later files in a large batch**; the files themselves are usually fine. Wait a few minutes and run again on what is still untagged.

This is optional help for a large pile. It is not a substitute for looking at keepers yourself.
