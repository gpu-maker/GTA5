# Port Meridian

An open-world city game that runs in the browser. It is built with Three.js and Jolt Physics, with no build step: every file in this folder is a static file.

## Put it on GitHub Pages

1. On github.com, create a new repository, for example `port-meridian`. It can be public or private, but Pages on a private repository needs a paid GitHub plan.
2. In the new repository, choose **Add file → Upload files**. Drag in **everything inside this folder**, including the `lib` folder and the `.nojekyll` file. `index.html` must sit at the top level of the repository, not inside a subfolder. Click **Commit changes**.
   - If your computer hides `.nojekyll`, the game still works without it. The file only tells GitHub to serve the files as they are.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
4. After a minute or two, the page shows your game's address, for example `https://your-name.github.io/port-meridian/`. Open it to play.

## Running it on your own computer

Opening `index.html` by double-clicking it does not work. Browsers block the game's modules and physics engine from loading off the disk, so it needs a web server. From this folder, run either:

- `python3 -m http.server 8000`, then open http://localhost:8000
- `npx serve`

## Notes

- Three.js and the fonts load from public CDNs, so the game needs an internet connection.
- `lib/jolt-physics.wasm-compat.js` is JoltPhysics.js 1.1.2 (MIT licence, see `lib/JOLT-LICENSE.txt`).
- `JOLT-CHANGES.md` describes the physics changes and how car hits work.
- People's bodies are built in code in `humanbody.js`. Tunables are at the top of that file.
