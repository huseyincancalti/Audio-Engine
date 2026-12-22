# FAQ

**Which browsers does it work in?**
Chrome, Edge and Brave 116 or newer, and Firefox and LibreWolf 140 or newer.

**Firefox will not install the `.xpi`. Why?**
The file on the Releases page is not signed by Mozilla, so the regular Firefox release refuses it. You can load it from `about:debugging` with **Load Temporary Add-on** (removed when Firefox closes), or in LibreWolf set `xpinstall.signatures.required` to `false` in `about:config`.

**Why is there no boost on Netflix or Spotify in Firefox?**
Firefox does not let extensions capture tab audio, so DRM-protected media is skipped to avoid silencing it. It plays normally, without the boost. Chrome, Edge and Brave do not have this limit.

**Why does nothing change on some pages?**
`chrome://` and extension pages, and ads inside iframes, cannot be processed. In Firefox, media from another origin without CORS headers also plays without the boost.

**Where are my rules stored, and is anything sent anywhere?**
Rules and settings are kept in the browser's extension storage. There is no server or account; the popup and settings pages load their fonts from Google Fonts.

**Why does it ask for access to all sites?**
So it can process audio on whichever site you visit and apply your saved rules there.

**How do I update?**
Download the new file from [Releases](https://github.com/huseyincancalti/Audio-Engine/releases). In Chrome, unzip it over the same folder and press reload on `chrome://extensions`.

**Is it free?**
Yes. It is MIT-licensed, with no payment or account.
