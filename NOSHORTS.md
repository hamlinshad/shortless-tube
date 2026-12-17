# Playlet (No Shorts) fork

This fork of [Playlet](https://github.com/iBicha/playlet) never shows or plays YouTube Shorts.
Playlet is GPL-3.0 licensed; this fork keeps that license.

## What changed
- `playlet-lib/src/source/utils/NoShorts.bs`: the whole filter.
  - `IsShortNode` drops Shorts from every InnerTube feed. It's called from one place, `Innertube.ParseNode`.
    It looks for `shortsLockupViewModel`, `reelItemRenderer`, `reelShelfRenderer`, Short lockup and tile
    content types, the `SHORTS` thumbnail overlay, `reelWatchEndpoint`, `WEB_PAGE_TYPE_SHORTS`, `/shorts/` URLs
    and Shorts-branded shelves.
  - `IsShortPlayback` is the playback gate in `VideoContentJob` (every route: UI, autoplay, deep links,
    web app, phone cast). It blocks when YouTube's `isShortsEligible` flag is set, or when the video is
    3 minutes or less and vertical, or 3 minutes or less and its dimensions can't be read (fails closed).
    It also asks InnerTube's `/next` for the single video and blocks if that renders as a Short.
- `Parser.bs`: the filter is forced on for every feed (channels, playlists, mixes and related videos
  never passed upstream's flag).
- `Preferences.bs`: "Disable Shorts" is locked on and the backend is locked to Playlet (local), since
  Invidious has no Shorts signal. The Backend, Content Feed and Invidious settings are hidden from the TV
  and from the web app, and are put back if anything (including the LAN web API) changes them.
- `BootstrapScene.bs` (app shell): release builds load only the library embedded in the package.
  Upstream downloads the latest upstream library from GitHub at every launch, which would undo the fork.

## Build flag (turn the filter off for testing)
    PLAYLET_ALLOW_SHORTS=1 npm run build:dev
The filter is on for every build without that variable.

## Build for sideloading
`npm run build:prod` needs `mksquashfs` and a signing key for its post steps. For sideloading you only need:

    npm ci && (cd playlet-web && npm ci) && npm run build:web
    (cd playlet-lib && npx bsc --create-package --sourceMap=false --lintConfig ../config/bslint.jsonc && npm run postbuild)
    (cd playlet-app && npx bsc --create-package --sourceMap=false --lintConfig ../config/bslint.jsonc)

Upload `dist/playlet-app.zip` at `http://<roku-ip>` (Development Application Installer).
Don't use the dev build for the TV: it tries to load the library from the build machine first.
