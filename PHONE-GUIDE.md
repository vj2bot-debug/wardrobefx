# WardrobeFX Phone

One file, `WardrobeFX-phone.html`, that runs the live AI outfit change on a phone with the phone's own camera. It does the same thing as the Windows app: fal Lucy 2.6 (or Eden Live 5B), your wardrobe of named garment photos, the outfit designer, the 1.5-second camera hold before the AI fades in, and a daily spend cap. The Windows app is unchanged.

## How to open it

Phones only let a web page use the camera when the page comes from an **https** address. So the file has to sit somewhere that serves https.

1. **Simplest: your own website.** If PiXFX already has a website, upload `WardrobeFX-phone.html` to it (for example `https://your-site/wardrobefx.html`) and open that address on the phone. This works the same in Chrome on Android and Safari on iPhone.
2. **No website:** any free static web host that gives an https address works, for example GitHub Pages or Netlify. Making an account there is yours to do.
3. **Android only, maybe:** copy the file to the phone and open it in Chrome. Some Android versions let a saved file use the camera, others don't. If you see "This page is not on an https address" in the log and the camera won't start, use option 1 or 2.
4. **iPhone:** opening the file from Files or WhatsApp shows only a preview without the camera. It needs option 1 or 2.

Tip: once it's open, use "Add to Home screen" in Chrome or Safari so it opens like an app.

## First run

1. Tap **More**, paste your fal key in Settings, tap **Save settings**. Make a separate key for the phone on the fal keys page, so you can delete just that key if the phone is lost. The key stays in this phone's browser only. It's never inside the file, so you can share the file freely.
2. Tap **Start camera**, allow the camera. **Flip** switches front and back.
3. Tap **Start AI**. You see the plain camera for 1.5 seconds, then the AI fades in. Tap a look in the strip at the bottom to change outfits.
4. **Clean view** hides every button and goes full screen. Tap the picture to get the buttons back.
5. **Photo** saves or shares a still.

## Wardrobe and design

- **More > Add garment photos:** pick several photos at once. Each becomes a look named after its file, so `red_silk_saree.jpg` becomes "Red silk saree".
- **New look** and **Edit selected look:** rename it, change the photo, or use **Design the outfit** (garment, colour, material, detail, and "clothes only" to keep the face and background) to write the prompt for you.
- Every look shows a drawn picture of its outfit so you can choose by eye. A look with a garment photo shows the photo instead. The drawn pictures are not sent to the AI.
- **More > Add ready-made looks** adds the 34 ready-made looks if they are missing: Indian wear, Superman-style and Spider-Man-style suits, Christmas (Santa, Mrs Claus, elf, jumper), Doomsday characters (Doctor Doom, Thor, Loki, Captain America, Fantastic Four and Magneto styles) and Indian kings and queens (Baahubali, Bhallaladeva, Devasena, Sivagami, Rajput, Maratha, Mughal and Chola).
- Looks are saved in this phone's browser, up to 48.
- Garment photos work with Lucy 2.6 only. Eden Live uses the words.

## Clothes only

"Clothes only" (under AI mix, on by default) shows the AI only over the clothes. The room, face, hair and hands stay the real camera picture. It needs the page opened from the website, because the clothes finder (in the `mp` folder) loads from there; opened as a saved file, the whole AI picture shows. Untick it for full costumes like Spider-Man.

## Cost

- The top bar shows today's spend against your cap (default Rs 2,000 a day). At the cap the AI pauses. Change it in Settings.
- Lucy 2.6: US$0.02 a second, about Rs 6,500 an hour at Rs 90 to the dollar. fal says Lucy 2.6 will be removed on December 27, 2026.
- Eden Live 5B: US$0.0035 a second, about Rs 1,130 an hour, at least 10 seconds each start. Landscape only.
- The meter is an estimate. Your fal dashboard shows what you were really charged.

## Settings

- **Saved keys:** every fal key you save is listed under the key box with a name you can change. Tap **Use** to switch, **Remove** to delete it from this phone. The keys stay only in this phone's browser and go only to fal. A key must be the key id, a colon, then the secret; a half key or a Decart key is refused.

- **Picture shape:** landscape (1280x720) or portrait (720x1280) for Lucy.
- **Hide the AI's first frames:** how long the plain camera shows before the AI fades in. Raise it if the start still looks glitchy.
- **Mix** slider: blends the AI with the real camera.

## Not tested yet

I had no phone, camera or fal key, so these are untested: whether fal accepts requests straight from a phone browser, video on iPhone Safari, the portrait shape, and the camera itself. If the log shows "this browser could not reach fal", send me a screenshot of it and use the Windows app meanwhile.

## Building it

`sh build.sh` in the phone folder bundles `src/phone.js` with esbuild (using the Windows app's `web/node_modules`) and inlines it into `src/phone.html`, giving `dist/WardrobeFX-phone.html`.
