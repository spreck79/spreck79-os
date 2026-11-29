# spreck79 3.1

All side quests. No main story.

A Prairie-style retro desktop with its own command line, S79-DOS, running right in the browser.

**Type:** website, plain HTML/CSS/JS (no build step).
**Play it:** https://os.spreck79.com

- It boots into S79-DOS first, then starts the desktop. Press F8 while it boots to stay at the `C:\>` prompt.
- Type `HELP` at the prompt to list the commands. BACKLOG lives in `C:\BACKLOG`.
- Files you save live in your own browser and stay there until you clear its site data.

## Run it on your computer

```
node tools/serve.js
```

Then open http://localhost:7931.

## Publish it

Push to `main`. The GitHub Action in `.github/workflows/pages.yml` publishes the `site` folder to os.spreck79.com in about a minute.

Before each push, bump the `?v=` number on the script and style links in `site/index.html` so browsers fetch the new files instead of a saved copy.

## Folders

- `site/`: everything that gets published. Nothing else goes in here.
  - `index.html`: the page.
  - `style.css`: everything visual, built on the spreck79 design system's tokens.
  - `js/`: the virtual disk (`fs.js`), window manager (`wm.js`), S79-DOS (`dos.js`), the apps (`apps.js`), BACKLOG (`backlog.js`), icons and the shell (`shell.js`).
  - `assets/`: logos, icons and the link preview picture the page uses.
  - `CNAME`: the os.spreck79.com address.
- `tools/serve.js`: the local preview server.
- `docs/`: notes, including `handoff.md`.
- `assets/`: source images and design files.
- `exports/`: finished things to share, like the BACKLOG tile pictures.
- `scratch/`: throwaway tests. Not saved in git.

(C) 1979-2026 spreck79 · [spreck79.com](https://spreck79.com)
