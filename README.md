<p align="center">
  <img src="assets/kashibox-icon.svg" alt="kashibox logo" width="120">
</p>

<h1 align="center">kashibox</h1>

A self-hosted player and organizer for a [myfaveTT](https://github.com/taoqili/myfaveTT) archive. Point it at the folder the extension builds and you get a fast, phone-friendly way to **browse, star, tag and watch** tens of thousands of saved videos, all served from your own machine.

kashibox sits on top of the stock archive viewer. It doesn't replace it: the original `Archive.html` and its Likes, Favorites and Following pages keep working, and kashibox adds its own pages, tools and a full mobile experience.

> The Docker image, the injected script and the compose service are still called `starplayer`.

> Your archive and everything you do with it stay on your server. There are no accounts, no analytics and no cloud calls.

## Features

### Organize
- **Stars page** (the default view): star videos, put them into groups, give them levels, and filter by *All stars*, *All tagged*, *Untagged* or *Disappeared*.
- **Groups as tags:** a video can be in any number of groups. The same groups drive filtering, the phone tagging UI and the feed ranking.
- **Sorting and sizing:** Latest, Popular or Oldest, plus a thumbnail size slider, on every grid.
- **Hover and play-all previews:** mouse over a thumbnail to preview it, or play every visible thumbnail at once.
- **Built for big archives:** grids are filled in chunks as you scroll, so a category with tens of thousands of videos stays responsive.

### Browse by creator
- **Username tabs:** click a creator's name anywhere to open all of their videos in a tab of their own. Double-click the tab to open their profile.
- **Tab sessions:** open tabs are saved automatically as sessions you can restore, rename or delete later.
- **Player window:** a pop-out player that doesn't disturb the tab you are on, with the same star, tag and level tools.

### On your phone
- **Home feed:** a full-screen, edge-to-edge vertical feed that autoplays and loops, with a seek bar above the tab bar and plain white icon buttons.
- **Ranked or shuffled:** the Home feed is ordered from your stars, tags and how you actually watch (see below), or you can switch to a plain shuffle.
- **Gestures:** swipe left on a video to pull that creator's page over the screen, swipe right to push it back. A video opened from a grid is dismissed the same way.
- **Tagging while you watch:** tap the tag button for a bottom sheet of your tags (with search and "create"), or press and hold for a radial fan of your most recent tags. Every change has an Undo.
- **Tab bar:** Home, Stars, Recents, Favorites and Review.

### Smarter feed
- **Watch log:** the phone feed notes how long each video is watched and whether you skip it quickly. It is stored only in your archive folder.
- **Ranker:** orders the Home feed from stars, levels, group membership and size, like counts and the watch log. It only ever sees ids and numbers, never what a tag is called.
- **Review page:** suggestions from the optional **autotagTT** companion (local machine-learning tag suggestions) show up in a Review tab where you accept or reject them.

### Ops
- **Live log tab:** a tail of the optional **ttpull** downloader's log, right in the viewer.
- **Safe writes:** your data files are written atomically (temp file, then rename).

## How it works

```
 Browser ──►  server.js  ──►  Archive.html  (adds one <script> tag at serve time)
                 │                 │
                 │                 └─ data/.appdata/starplayer.js   (all the UI above)
                 │
                 ├─ /api/stars, /api/sessions, /api/watch, /api/autotag*   (JSON files in the archive)
                 ├─ /api/ttpull/logs                                       (proxy to ttpull, optional)
                 └─ static files + HTTP range requests for the videos
```

- `server.js` is a small dependency-free Node server. It serves your archive folder, injects `starplayer.js` into the page, and exposes a few JSON endpoints.
- `starplayer.js` is a single self-contained browser script. It reads the archive's own database files directly, so it doesn't depend on the viewer's internals.
- Everything kashibox adds lives in `data/.appdata/` inside your archive, next to the extension's own files, so it is easy to back up or remove.

| File in `data/.appdata/` | What it holds |
| --- | --- |
| `stars.json` | stars, groups and levels |
| `sessions.json` | saved username-tab sessions |
| `watch.json` | the phone feed's watch log |
| `starplayer.js` | the UI, copied in from the image on every start |

## Quick start (Docker)

You need an archive folder produced by the myfaveTT extension (the one containing `Archive.html` and `data/`).

```yaml
services:
  starplayer:
    image: ghcr.io/nullredvector/starplayer:latest
    restart: unless-stopped
    ports:
      - "9494:8080"
    volumes:
      - /path/to/your/archive:/archive
    environment:
      - ARCHIVE_DIR=/archive
```

```bash
docker compose up -d
```

Open `http://localhost:9494`. On a phone, open the same address on your network, then add it to the Home Screen for the full-screen, edge-to-edge feed.

### Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `ARCHIVE_DIR` | `/archive` | the archive folder inside the container |
| `PORT` | `8080` | port the server listens on |
| `TTPULL_URL` | `http://ttpull:3847` | where the live log tab reads ttpull's log (optional) |

### Updates

The image is rebuilt on every push to `master` and published as `:latest`; the development branch publishes `:testing` for trying changes first. [Watchtower](https://containrrr.dev/watchtower/) can pick new images up automatically:

```yaml
    labels:
      - com.centurylinklabs.watchtower.enable=true
```

`starplayer.js` is baked into the image and copied into the archive on every container start, so updating the image updates the UI.

> **Note:** the viewer's own `app.js` is served from your archive folder and isn't part of this image. It is only needed from the extension's output; kashibox doesn't modify it.

## Companion projects

- **ttpull**: a headless downloader that keeps the archive topped up on a schedule.
- **autotagTT**: a local, GPU-friendly service that suggests tags. Suggestions only; it never changes your groups by itself.

Both are optional. kashibox works without them.

## Privacy

kashibox's own code only talks to your server (and to ttpull, if you set `TTPULL_URL`). It never uploads videos, covers or tag names anywhere, and the optional companions are designed the same way: models run locally.

## Development

There is no build step: `starplayer.js` is plain JavaScript.

```bash
ARCHIVE_DIR=/path/to/archive PORT=9560 node server.js
```

Edit `starplayer.js`, reload the page, and you're testing. The phone UI is the same script at narrow widths (under 768 px), so a browser window resized to a phone makes a good test bed.

Branches: work lands on `star-breakaway` (published as `:testing`) and is merged to `master` (published as `:latest`).

## Credits

Built on [myfaveTT](https://github.com/taoqili/myfaveTT) by taoqili, whose extension creates the archive this project reads.
