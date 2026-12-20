# DC-130 to Swarms Timeline

A static, self-hosted interactive timeline. No build step, no server. Files:

- index.html - the page
- data.js - all events (edit this to change text, dates, or images)
- images/ - 16 public-domain images from Wikimedia Commons and the U.S. National Archives (credits are shown under each image)

## Publish on GitHub Pages

1. Sign in at github.com and click New repository. Name it, for example, dc130-timeline. Set it to Public (free Pages requires a public repo on most plans). Do not add a README, the folder already has one.
2. On the new repo page click "uploading an existing file". Drag in index.html, data.js, README.md and the whole images folder, then click Commit changes.
   (Command line alternative, run inside this folder:
   git init
   git add .
   git commit -m "Initial timeline"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/dc130-timeline.git
   git push -u origin main )
3. In the repo go to Settings, then Pages. Under Build and deployment choose Source: Deploy from a branch, Branch: main, Folder: / (root), then Save.
4. Wait one to two minutes. The site appears at https://YOUR-USERNAME.github.io/dc130-timeline/ (the Pages settings screen shows the exact link).

## Editing later

- Change text or dates: edit data.js. Each event is one object with h (headline), t (text), date, g (era group), y/m/d (sort order).
- Add an image to an event: put the file in images/ and add these fields to the event: img, cap (caption), credit, cpage (link to the source or license page).
- Commit the change and GitHub Pages republishes automatically.

## Notes

- Everything on a public Pages site is public. Keep sensitive material out of this repo.
- Fonts load from Fontshare and Google Fonts; the page falls back to system fonts if blocked.
