# Look Match

Copy the colour, light and mood of a photo you love onto your own shot, then finish it with tune, detail, crop and rotate. Or take photos straight through one of your saved looks.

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
   - **Match:** overall strength, light and contrast, colour, and **Protect skin tones** (keeps faces natural when the look has a strong tint).
   - **Tonal zones:** shadows, midtones and highlights each get their own colour copy, brightness, warmth, tint and saturation.
   - **Zone masks:** where each zone starts and ends, plus feather. "Show mask" displays the affected area in white.
4. **Tune image:** brightness, ambiance, contrast, saturation, shadows, highlights and warmth. **Details:** structure, sharpening and vignette. These work with or without a look.
5. **Crop and rotate:** pick a shape (Original, Free, 1:1, 4:5, 3:2, 2:3, 16:9, 9:16), tap **Crop** and drag the frame or its corners, then **Done**. Rotate, mirror and straighten (up to ±45°, corners filled automatically).
6. **No look:** the first tile in My looks turns the look off, so only your edits apply.
7. **My looks:** tap **Save current look** to keep the look and your slider settings on your phone. Later, tap a saved look to apply it to any photo without the original picture. **Remove…** deletes looks.
8. **Take a photo with a look:** opens a camera that shows the chosen look or recipe live (drawn on the phone's graphics chip, so it stays smooth). Pick a recipe along the bottom and tap the shutter: the shot is instant and opens in Look Match with every slider still adjustable. **Full res** takes the camera's full-resolution still instead (a little slower). **Phone camera** opens your phone's own camera app; the recipe is applied to that shot afterwards. The shot is only kept once you save it.
9. Hold the preview to see the original. **100%** shows real pixels; drag to move around.
10. Tap **Save full-size photo**, then **Download JPEG** (or **Share…** to send it straight to Gallery, Instagram or Lightroom).

## Quality

- Full resolution: a 24 MP a6000 file stays 6000 × 4000. iPhone browsers stop near 16 MP.
- JPEG quality 100 with full colour resolution.
- Detail protection: the look is applied to the colours and light, while edges, texture and grain are carried over from the original.
- Black-and-white and very muted reference photos are followed fully, so the result can go monochrome too.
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

Edit the files and push to `main`. Also change `CACHE` in `sw.js` (for example `look-match-v2`), so installed copies pick up the new version. An open app shows **Update ready · Reload** when the new version has arrived; the version number is at the bottom of the page.

Saved looks live in the browser's storage on each phone. Clearing Chrome's site data for this page, or uninstalling the app with "also delete data", removes them.
