<div align="center">

<img src="docs/logo.png" alt="Audio Engine logo" width="110" />

# Audio Engine

**Per-site audio controls for your browser.**

[![Chrome](https://img.shields.io/badge/Chrome-MV3-4285F4?logo=googlechrome&logoColor=white)](https://github.com/huseyincancalti/Audio-Engine/releases)
[![Firefox](https://img.shields.io/badge/Firefox-MV2-FF7139?logo=firefox&logoColor=white)](https://github.com/huseyincancalti/Audio-Engine/releases)

</div>

Set volume, equalizer, and compression rules per site, then let Audio Engine apply them when you return. Volume can go above 100%, with settings managed from the popup and options page.

<div align="center">

**[Install](#install)** · **[Quick start](#quick-start)** · **[Features](#features)** · **[Screenshots](#screenshots)** · **[Limitations and privacy](#limitations-and-privacy)** · **[Architecture and build](#architecture-and-build)** · **[License](#license)**

<br>

<img src="docs/screenshots/audio-popup.png" alt="Audio Engine popup with volume and equalizer controls" width="360" />

</div>

## Install

### Browser support

| Browser | Version | Status |
|---|---|---|
| Chrome | 116+ | Full — `tabCapture` and offscreen processing, including Netflix and TikTok |
| Edge / Brave | 116+ | Full — same as Chrome |
| Firefox | 140+ | Full on most sites — Web Audio engine; DRM content plays normally without boost |
| LibreWolf | 140+ | Full — same as Firefox; see install note below |

### Chrome, Edge, Brave

A Chrome Web Store listing is coming. Until then, load the unpacked extension:

1. Download **`audio-engine-chrome.zip`** from the [Releases page](https://github.com/huseyincancalti/Audio-Engine/releases).
2. Unzip the file anywhere.
3. Open `chrome://extensions` and enable **Developer mode**.
4. Click **Load unpacked** and select the unzipped folder.
5. Pin the extension icon to your toolbar.

The extension remains installed across browser restarts.

### Firefox

A Firefox Add-ons (AMO) listing is coming. The `.xpi` on the Releases page is not yet signed by Mozilla, so the regular Firefox release will not install it permanently. You can load it for one session:

1. Download **`audio-engine-firefox.xpi`** from the [Releases page](https://github.com/huseyincancalti/Audio-Engine/releases).
2. Open `about:debugging`, choose **This Firefox**, then **Load Temporary Add-on**.
3. Select the `.xpi`.

The extension is removed when Firefox closes.

### LibreWolf

LibreWolf requires one extra step:

1. Open `about:config`, find **`xpinstall.signatures.required`**, and set it to `false`.
2. Open `about:addons`, click the **gear icon**, choose **Install Add-on From File** and select the `.xpi`.

This setting only needs to be changed once.

## Quick start

1. Visit a site with audio.
2. Click the **Audio Engine** toolbar icon.
3. Move the volume slider to adjust playback.
4. Click **Save Rule** to apply that setting automatically on future visits to the domain.

The power button toggles capture for the current tab. The EQ and DRC panels are in the same popup. Open the dedicated settings page using the gear icon to manage rules and groups or change the theme.

## Features

- **Volume 0–1000%** with smooth ramping to reduce pops and clipping.
- **5-band EQ** — 60 Hz, 250 Hz, 1 kHz, 4 kHz, and 12 kHz, ±12 dB each.
- **Dynamic Range Compression** — reduces the difference between loud and quiet audio.
- **Mono mix** — folds stereo to mono with one toggle.
- **Rule engine** — domain-based rules; exact match takes precedence over subdomain and wildcard matches.
- **Auto-wake** — rules apply when a tab opens, without opening the popup.
- **Live VU meter** — pulsing badge and level bar in the popup while audio plays.

Most volume extensions affect the entire operating system or cap out at 200%. Audio Engine works at the tab level, with per-site rules and an audio chain for each browser implementation.

The Firefox version was built because `tabCapture` was never implemented there ([Bugzilla #1391223](https://bugzilla.mozilla.org/show_bug.cgi?id=1391223), open since 2017). Its engine therefore uses a different approach from Chrome.

## Screenshots

<img src="docs/screenshots/audio-dashboard.png" alt="Audio Engine rule groups dashboard" />
View and manage groups of domain rules.

<details>
<summary>More screenshots</summary>

<img src="docs/screenshots/audio-settings.png" alt="Audio Engine settings" />
Configure extension preferences.

<img src="docs/screenshots/audio-start.png" alt="Audio Engine start screen" />
View the extension's initial screen.

</details>

## Limitations and privacy

| Situation | Chrome | Firefox |
|---|---|---|
| DRM content (Netflix, Disney+, Spotify) | Works | Video plays normally, boost not applied |
| Cross-origin media without CORS headers | Works | Audio plays normally, boost not applied |
| `chrome://` and extension pages | No | No |
| Ads inside iframes | No | No |

Firefox's limitations are architectural: `tabCapture` was never implemented in Firefox, so the engine hooks into `<video>` and `<audio>` elements on the page instead. DRM-locked streams are intentionally skipped because hooking them this way could silence them permanently.

The Firefox manifest declares no required data collection. The Chrome manifest requests `tabCapture` and host access to all URLs so the extension can process audio on sites you visit.

## Architecture and build

### Chrome (Manifest V3)

```
┌──────────┐   ENABLE/DISABLE   ┌────────────┐  START_CAPTURE   ┌────────────────────┐
│  Popup   │ ─────────────────► │ Background │ ───────────────► │ Offscreen Document  │
│ (React)  │   UPDATE/STATUS    │  (worker)  │  UPDATE_SETTINGS │  (Web Audio engine) │
└──────────┘                    └────────────┘                   └────────────────────┘
                                      │                                    │
                                      │  getMediaStreamId(tabId)           │ tabCapture stream
                                      └──────────────────────────────────► │ → EQ → Gain → DRC
                                                                            │ → Analyser → dest
```

- **Background service worker:** orchestrates tab capture, resolves rules, and manages offscreen lifetime.
- **Offscreen document:** processes captured audio through Web Audio and returns VU levels.
- **Content scripts:** synchronize fullscreen state through a MAIN-world intercept and ISOLATED-world bridge.
- **Popup:** reads state from the background and sends commands.

Audio chain per tab:

```
tabCapture stream → BiquadFilter ×5 (EQ) → GainNode (0–10×) → [ChannelSplitter/Merger (mono?)]
  → DynamicsCompressor → AnalyserNode (VU) → destination
```

### Firefox (Manifest V2)

```
┌──────────┐  START_CAPTURE   ┌────────────┐  sendMessage  ┌──────────────────────┐
│  Popup   │ ───────────────► │ Background │ ────────────► │   Content Script      │
│ (React)  │  UPDATE/STOP     │ (persistent│               │  (audio engine lives  │
└──────────┘                  │  bg page)  │               │   here, per tab)      │
                              └────────────┘               └──────────────────────┘
```

- **Background page:** persistent; orchestrates, resolves rules, and contacts content scripts.
- **Content script:** runs the Web Audio engine in the page and hooks `<video>` and `<audio>` elements.
- **DRM guard:** skips elements with `mediaKeys`; hooking them could silence them permanently.
- **CORS taint guard:** skips cross-origin elements without CORS headers for the same reason.
- **Neutral passthrough:** Stop sets gain to 1.0, EQ to 0 dB, and DRC to transparent; the wired graph passes audio unchanged.

Audio chain:

```text
<video>/<audio> element → createMediaElementSource (or MediaStreamSource for WebRTC)
  → BiquadFilter ×5 (EQ) → GainNode → [mono?] → DynamicsCompressor → AnalyserNode → destination
```

### Rule resolution

```
Priority (highest → lowest):
  1. One-off override (user moved slider manually, not saved)
  2. Exact match       music.youtube.com
  3. Subdomain match   *.youtube.com
  4. Wide wildcard     *.com  / group pattern
  5. Global default

Tie-breaking: score = len(literal chars) − (wildcard count × 10), higher wins
```

### Building from source

```bash
# Clone
git clone https://github.com/huseyincancalti/Audio-Engine.git
cd Audio-Engine

# Chrome build
npm install
npm run build       # → dist/
npm run typecheck   # optional, type check only

# Firefox build
cd audio-engine-firefox
npm install
npm run build       # → audio-engine-firefox/dist/
```

**Load in Chrome:** `chrome://extensions` → Developer mode → Load unpacked → select `dist/`

**Load in Firefox:** `about:debugging` → This Firefox → Load Temporary Add-on → select `audio-engine-firefox/dist/manifest.json`

Audio Engine uses a React popup and options UI, a service worker for Chrome, and the Web Audio API in both browser implementations.

## License

MIT — see [LICENSE](LICENSE).

<br>

<p align="center">
  Made with strong coffee by <a href="https://karakedidub.com">karakedidub</a>
</p>
