# spreck79 3.1

All side quests. No main story.

A Prairie-style retro desktop with its own command line, S79-DOS, running right in the browser.

**Type:** website, plain HTML/CSS/JS (no build step).
**Play it:** https://os.spreck79.com

- It boots into S79-DOS first, then starts the desktop. Press F8 while it boots to stay at the `C:\>` prompt.
- Type `HELP` at the prompt to list the commands. BACKLOG lives in `C:\BACKLOG`.
- Files you save live in your own browser and stay there until you clear its site data.

## Run it on your computer

Serve the `site` folder with any local web server and open it in a browser.

## Publish it

Push to `main`. The GitHub Action in `.github/workflows/pages.yml` publishes the `site` folder to os.spreck79.com in about a minute.

Before each push, bump the `?v=` number on the script and style links in `site/index.html` so browsers fetch the new files instead of a saved copy.

## Folders

- `site/`: everything that gets published. Nothing else goes in here.
  - `index.html`: the page.
  - `favicon.ico`: the browser tab icon.
  - `css/tokens.css`: the spreck79 design system's colors, fonts, spacing and corners (a copy; don't edit by hand).
  - `css/style.css`: everything visual for the desktop, built on those tokens.
  - `js/`: the virtual disk (`fs.js`), window manager (`wm.js`), S79-DOS (`dos.js`), the apps (`apps.js`), BACKLOG (`backlog.js`), icons and the shell (`shell.js`).
  - `images/`: the spreck79 logos and icons (copies from the design system) and the link preview picture.
  - `CNAME`: the os.spreck79.com address.
- `.github/workflows/pages.yml`: publishes `site/`.

## License

The code is MIT licensed; see `LICENSE`. The spreck79 name, logos, icons, banners and lettering are not covered by it: all rights reserved.

(C) 1979-2026 spreck79 · [spreck79.com](https://spreck79.com)
