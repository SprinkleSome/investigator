# The Investigator's Dossier (PWA)

An unofficial fan-made character keeper for Call of Cthulhu 7th Edition.
Call of Cthulhu is a trademark of Chaosium Inc. This tool is not affiliated with or endorsed by Chaosium.

Version 1.0.0

## What is in this folder
- index.html : the whole app
- sw.js : makes it work offline
- manifest.webmanifest and icons/ : let it install to the home screen
- version.json : tells players when a new version exists
- .nojekyll : keeps GitHub Pages from altering the files

Upload ALL of these and keep the icons folder as it is. The app must be served over https (GitHub Pages and Netlify both do this). Opening index.html straight from your computer will not install or work offline.

## Option A: GitHub Pages (free, permanent address)
1. Make a free account at github.com and create a new Public repository named dossier.
2. Click "uploading an existing file", drag in everything from this folder (including icons), and commit.
3. Open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick main and / (root), and save.
4. After a minute or two the address appears: https://YOURNAME.github.io/dossier/
   Open it on your own phone first, then share the link.

## Option B: Netlify Drop (fastest)
1. Go to app.netlify.com/drop and drag this whole folder onto the page.
2. Sign in when asked so the site is kept. You get an address like https://something.netlify.app (renamable in Site settings).

## Telling players how to install
- iPhone: open the link in Safari, tap Share, then "Add to Home Screen".
- Android: open the link in Chrome or Firefox, tap the menu, then "Install app" or "Add to Home screen".
- Do NOT open the link from inside Facebook or Messenger. Those built-in browsers can erase saved characters. Copy the link into the normal browser instead.
- Characters are saved on each phone only. Remind everyone to use Library, then Back up, now and then.

## Updating later
Replace index.html and version.json with the new ones, keeping the same address. Players see "A new version is available" and tap Update. Saved characters are not touched.

## Test before sharing
1. Roll a random investigator, edit a value, save it.
2. Open it from the Library, roll a skill, change HP with the plus-minus button, undo.
3. Back up, then restore the file.
4. Turn on airplane mode and reopen the app from the home screen. It should still open.
5. Try it on at least one iPhone and one Android phone.

## Good to know
- Rules, weapons and occupation lists are written from memory. Compare them with your rulebook.
- Selling or publicly publishing an app under the Call of Cthulhu name needs Chaosium's permission. Sharing with your own group is a different matter.
