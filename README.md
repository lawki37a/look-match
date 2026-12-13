# Look Match

Copy the colour, light and mood of a photo you love onto your own shot. Only colour and tone change; nothing in the picture is altered.

**Open it:** https://lawki37a.github.io/look-match/

It runs completely on your phone: no account, no upload, no internet needed after the first visit.

## Install on Android

1. Open the link above in **Chrome**.
2. Tap **Install app** at the top of the page, or Chrome's **⋮ menu → Install app** (on some phones: **Add to Home screen**).
3. Look Match now has its own icon and opens like a normal app, also in flight mode.

## How to use

1. Tap **The look** and pick the photo whose mood you want.
2. Tap **Your photo** and pick your own shot. A neutral file works best, such as a Lightroom export with highlights recovered and no style added.
3. Adjust:
   - **Match:** overall strength, light and contrast, colour.
   - **Tonal zones:** shadows, midtones and highlights each get their own colour copy, brightness, warmth, tint and saturation.
   - **Zone masks:** where each zone starts and ends, plus feather. "Show mask" displays the affected area in white.
4. Hold the preview to see the original. **100%** shows real pixels; drag to move around.
5. Tap **Save full-size photo**, then **Download JPEG** (or **Share…** to send it straight to Gallery, Instagram or Lightroom).

## Quality

- Full resolution: a 24 MP a6000 file stays 6000 × 4000. iPhone browsers stop near 16 MP.
- JPEG quality 100 with full colour resolution.
- Detail protection: the look is applied to the colours and light, while edges, texture and grain are carried over from the original.
- RAW (.ARW) can't be opened in a browser. Export a JPEG from Lightroom first.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Offline cache. Change `CACHE` when files change. |
| `manifest.webmanifest` | App name, icon and colours for installing |
| `icons/` | App icons |
| `fonts/` | Bricolage Grotesque and IBM Plex, SIL Open Font License |

## Updating

Edit the files and push to `main`. Also change `CACHE` in `sw.js` (for example `look-match-v2`), so installed copies pick up the new version on their next launch.
