# Contributing

Bug reports, ideas and pull requests are welcome.

## Report a bug

Open an [issue](https://github.com/huseyincancalti/Audio-Engine/issues/new) and include:

- Extension version, browser and browser version, operating system
- The site where it happens and the steps that lead to the problem
- A screenshot of the popup

## Suggest a feature

Open an [issue](https://github.com/huseyincancalti/Audio-Engine/issues/new) that says what you want to do and why.

## Send a pull request

Chrome (Manifest V3) is in the repository root:

```bash
npm install
npm run typecheck
npm run build      # → dist/
```

Firefox (Manifest V2) is a separate project:

```bash
cd audio-engine-firefox
npm install
npm run typecheck
npm run build      # → audio-engine-firefox/dist/
```

Load Chrome builds from `chrome://extensions` → **Load unpacked** → `dist/`, and Firefox builds from `about:debugging` → **Load Temporary Add-on** → `audio-engine-firefox/dist/manifest.json`.

The two versions do not share source files, so check whether your fix is needed in both. The build rewrites files under `dist/` that are tracked by git; leave them out of your pull request.

Branch from `main` (for example `fix/eq-reset`). In the pull request, say what changed, why, and which browsers you checked.

## Translations

Interface text is in `src/i18n/en.json` and `tr.json`, with copies under `audio-engine-firefox/src/i18n/`.

## Contact

karakedidub@gmail.com
