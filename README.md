# Fiber Constellation ✦

A starlit fiber tracker, inspired by Velaris — the City of Starlight.

## Files

```
index.html          the entire app (HTML + CSS + JS in one file)
assets/city-bg.jpg  main page background
assets/nebula-bg.jpg  cosmos texture behind every panel
```

## Put it on GitHub Pages

1. Go to <https://github.com/new>, name the repo something like `fiber-constellation`, set it **Public**, and create it.
2. On the new repo page click **uploading an existing file**.
3. Drag in `index.html` **and** the whole `assets` folder. Commit.
4. Go to **Settings → Pages**. Under *Build and deployment* → *Source*, pick **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. Wait ~1 minute, then open `https://YOUR-USERNAME.github.io/fiber-constellation/`.

> If the folder drag doesn't work in the browser, use "Add file → Create new file", type `assets/city-bg.jpg` in the name box to create the folder, then upload into it. Or just install GitHub Desktop and drop the files in.

**Add to her phone:** open the link in Safari/Chrome → Share → *Add to Home Screen*. It opens full-screen like a real app.

## How it works

- **Add a Food** saves a food and its fiber per serving to a permanent list. Twelve common foods are pre-loaded.
- **Daily Goal** starts at 25 g. Click the number, the pencil, or "Edit goal" to change it. The ring fills as the day goes on.
- **Add a food to today** picks from the saved list, with a servings multiplier (0.25 steps).
- **Today's Sky** lists what's been logged; the `×` removes an entry.
- **Constellation of Past Achievements** plots the last 21 logged days. Days that hit the goal become big golden stars with rays; days under the goal are small blue ones. Click or tap any star to see that day's foods below the chart.
- **The banner** fires the first time the goal is reached each day, with one of 45 random sayings. Click the 🌙 in the corner any time for a random one on demand.

## About the data

Everything is stored in the browser's `localStorage` on the device that's using it. No account, no server, nothing leaves the phone or laptop.

That also means data doesn't sync between her phone and her laptop, and clearing browser data wipes it. Use **Export backup** at the bottom of the page every so often — it saves a small `.json` file — and **Import backup** to restore it or move it to another device.

## Tweaking it

Everything lives in `index.html`:

- **Sayings** — the `SAYINGS` array near the top of the `<script>`. Add or edit freely.
- **Pre-loaded foods** — the `SEED` array right below it.
- **Colors** — the `:root` block at the top of the `<style>`.
- **How many days the chart shows** — `var MAXPTS = 21;`
- **Backgrounds** — swap the two files in `assets/`, keeping the same filenames.
