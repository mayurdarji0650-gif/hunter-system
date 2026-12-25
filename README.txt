Hunter System offline PWA (local progress, no cloud sync)

Host the contents of this folder on an HTTPS static host (for example GitHub Pages). Open the site once while online and wait for it to finish loading. Then use your browser's Install app / Add to Home Screen option. Offline use requires the first successful load and service worker installation. Browser support varies.

Progress is stored separately in each browser/device. Settings > Local backup > Export progress / Import progress transfers progress manually. The old server's progress.json is also accepted if it has revision and state fields. Back up before importing; import replaces current progress. Do not publish progress.json or personal backups in a public repository. Audio and portrait settings are included in exports if present. Browser storage can be cleared by the browser or user; keep backups.

No server.py or key is needed for this version. Automatic cloud sync and multi-user accounts are not included. This is not an APK. Opening index.html directly may work on desktop but offline installation requires HTTPS (or localhost).
