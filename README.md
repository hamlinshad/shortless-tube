<!-- markdownlint-disable MD033 MD041 -->
<h1 align="center">📺 Shortless Tube</h1>

<p align="center">
  <b>YouTube on Roku, without the Shorts.</b><br/>
  A family-friendly fork of <a href="https://github.com/iBicha/playlet">Playlet</a> that never shows or plays YouTube Shorts.
</p>

<p align="center">
  <a href="https://github.com/hamlinshad/shortless-tube/raw/no-shorts/download/playlet-noshorts.zip"><img alt="Download" src="https://img.shields.io/badge/Download-latest-e62117?style=for-the-badge&logo=roku&logoColor=white"/></a>
  <img alt="Based on Playlet v0.48.12" src="https://img.shields.io/badge/based%20on-Playlet%20v0.48.12-6f42c1?style=for-the-badge"/>
  <a href="./LICENSE"><img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue?style=for-the-badge"/></a>
</p>

<p align="center">
  <img src="docs/screenshots/home.jpg" width="32%" alt="Home"/>
  <img src="docs/screenshots/search.jpg" width="32%" alt="Search"/>
  <img src="docs/screenshots/channel.jpg" width="32%" alt="Channel"/>
</p>
<p align="center"><sub>Screenshots are from upstream Playlet. Shortless Tube looks the same, minus every Short.</sub></p>

---

## Why this exists

The official YouTube app on Roku ignores the Family Link setting that limits Shorts to 0 minutes, and Roku has no way to block Shorts alone. Shortless Tube is a YouTube app you install on your own Roku. Regular YouTube works normally, and Shorts never appear.

| | Official YouTube app | Shortless Tube |
|---|:---:|:---:|
| Regular videos, search, channels, subscriptions | ✅ | ✅ |
| Shorts shelves and Shorts tab | 😩 Yes | 🚫 Gone |
| Shorts in search, related videos and autoplay | 😩 Yes | 🚫 Gone |
| A Short opened from a link or cast from a phone | 😩 Plays | 🚫 Refused |
| Settings a kid could switch off | — | 🔒 Locked |

## 🚀 Install it on your Roku

You need a Roku on the same Wi-Fi as a computer. It takes about 5 minutes.

### 1. Turn on developer mode (one time only)
1. With the Roku remote, press **Home ×3, Up ×2, Right, Left, Right, Left, Right**.
2. Choose **Enable installer and restart**, accept the agreement, and **set a password**. Keep it private.
3. After it restarts, note the **IP address** the Roku shows. It's four numbers separated by dots. Wherever this guide says `<roku-ip>`, type that address.

### 2. Install the app
1. Download **[`playlet-noshorts.zip`](https://github.com/hamlinshad/shortless-tube/raw/no-shorts/download/playlet-noshorts.zip)**. It's also in the [`download/`](download) folder.
2. On your computer, open `http://<your-roku-ip>` in a browser and sign in as **`rokudev`** with the password from step 1.
3. Click **Upload**, choose the zip, then click **Install with zip**.
4. **Playlet (No Shorts)** opens on the TV. It also appears on the Roku home screen.

> [!NOTE]
> Developer mode allows **one** sideloaded app at a time. Installing a new version replaces the old one.

### 3. Lock it down (recommended for kids)
- Remove the official **YouTube** app from the Roku (highlight it, press <kbd>✱</kbd>, choose **Remove channel**).
- At [my.roku.com](https://my.roku.com), under **PIN preference**, require a PIN to add channels, so YouTube can't be reinstalled without you.
- Keep the developer-mode password and your Roku account password to yourself.

## 🎮 Using it

- **Browse and search** like normal YouTube. Home, Subscriptions, Trending, Search and Channels work, with Shorts removed.
- **Sign in (optional):** open **Profiles** and sign in with a YouTube account to see your subscriptions and history. Family Link content filters don't apply here, because the app doesn't use the supervised account.
- **Phone remote and casting:** while the app is open, scan the QR code under **Remote** (or open `http://<roku-ip>:8888`) to search and queue videos from a phone. You can also cast from the YouTube phone app to the TV with *Link with TV code*. Shorts sent this way are refused too.
- **Settings:** playback quality, SponsorBlock, search history and home layout can still be changed. The Shorts, backend and Invidious settings are hidden and locked.
- If a Short slips through anyway, the player shows *"Shorts aren't available in this app"* and moves on to the next video.

## 🛡️ How it blocks Shorts

```mermaid
flowchart LR
    YT[(YouTube)] -->|feeds| P[Feed parser]
    P -->|NoShorts.IsShortNode| F{Short?}
    F -- yes --> X[🚫 dropped]
    F -- no --> UI[Home · Search · Channels · Related]
    UI --> Play
    Link[Deep link / cast / phone queue] --> Play
    Play[Playback gate] -->|NoShorts.IsShortPlayback| G{Short, or can't tell?}
    G -- yes --> R[🚫 refused]
    G -- no --> TV[▶️ plays]
```

Everything lives in one small module, [`NoShorts.bs`](playlet-lib/src/source/utils/NoShorts.bs), which is called from exactly two places:

1. **Every feed.** As YouTube's responses are parsed, any item that YouTube itself renders as a Short is dropped. That means `shortsLockupViewModel`, `reelItemRenderer`/`reelShelfRenderer`, Short lockups and tiles, the `SHORTS` thumbnail badge, `reelWatchEndpoint`, `WEB_PAGE_TYPE_SHORTS`, `/shorts/` links and Shorts-branded shelves.
2. **Every playback.** Before a video plays, it's refused if YouTube marks it `isShortsEligible`, or if it's 3 minutes or less **and** vertical. If the app can't tell, it refuses (*fails closed*). Short regular videos like trailers and music videos are horizontal, so they still play.

It's also locked down:
- The "Disable Shorts" setting is always on, and the backend is fixed to Playlet's built-in YouTube client. Invidious can't tell Shorts apart, so it's disabled. If anything changes these settings, including the phone web app, they're put back.
- Upstream Playlet downloads its newest code from GitHub every time it starts. Shortless Tube only runs the code inside the package you installed, so an update can't bring Shorts back.

## 🛠️ Building from source

Requires Node 22.

```bash
npm ci && (cd playlet-web && npm ci) && npm run build:web
(cd playlet-lib && npx bsc --create-package --sourceMap=false --lintConfig ../config/bslint.jsonc && npm run postbuild)
(cd playlet-app && npx bsc --create-package --sourceMap=false --lintConfig ../config/bslint.jsonc)
```

Install `dist/playlet-app.zip` as described above. Don't sideload a `build:dev` package on the family TV, because it tries to load code from the build computer first.

| Option | What it does |
|---|---|
| `PLAYLET_ALLOW_SHORTS=1` | Builds with the Shorts filter **off**, for testing |
| `npm run lint` / `npm run format` | Lint and format checks (run inside `playlet-lib` or `playlet-app`) |
| `cd playlet-lib && npm run test:build` | Builds the on-device unit tests, including [`NoShorts.spec.bs`](playlet-lib/src/source/utils/NoShorts.spec.bs) |

> [!WARNING]
> Running `test:build` comments out `sg_component_libs_provided` in `playlet-lib/src/manifest`. Make sure that line is restored before you build a package to install. Otherwise the TV shows *"Could not load Playlet component library"*.

## ⚠️ Good to know

- This is an unofficial client. It goes against YouTube's terms of service and can break when YouTube changes things. Expect to update it now and then.
- Shorts detection depends on how YouTube marks videos today. If something slips through, please [open an issue](https://github.com/hamlinshad/shortless-tube/issues).

## 🙏 Credits

Shortless Tube is built on **[Playlet](https://github.com/iBicha/playlet)** by [iBicha](https://github.com/iBicha) and contributors. All the hard work of making YouTube run on Roku is theirs. The original README is kept in [PLAYLET_README.md](PLAYLET_README.md).

Licensed under the [GNU AGPL-3.0](LICENSE), the same as Playlet.
