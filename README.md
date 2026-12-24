# YuePlayer

English | [简体中文](./README_CN.md)

A clean, focused Android music player built for both **local lossless music libraries** and **self-hosted Navidrome / Subsonic servers**.

> **Download**: Get the latest `.apk` from the [Releases page](https://github.com/NolanRose412/YuePlayer/releases/latest).

---

## Features

- **Local Music Library**
  - Dual-source scanning via Android MediaStore and custom folders (SAF), with configurable short-audio duration filter
  - Automatic embedded cover art extraction and lyrics loading (`.lrc`, `.lyrics.json`, and embedded tags with UTF-8 / UTF-16 / GBK auto-detection)
  - Manual editing for song title, artist, album, and custom cover art — preserved across rescans and syncs
- **Self-Hosted Navidrome / Subsonic Support**
  - Supports HTTPS and optional local-network HTTP, using standard Token + Salt authentication with credentials encrypted locally via Android Keystore
  - Remote streaming, automatic cache-on-play, one-tap full offline caching, and configurable cache size limits
  - Smart local-first deduplication alongside local songs, two-way playlist sync, and favorite (star) sync
- **Albums & Playlists**
  - Automatic album aggregation from local song metadata and remote album sync from Navidrome
  - Create and customize your own albums and playlists
- **Playback & Audio**
  - Powered by Media3 (ExoPlayer) with equalizer, bass boost, and virtualizer controls
  - Landscape car mode and system MediaSession integration

---

## Privacy & Security

- **Zero Tracking**: The GitHub release build contains no third-party push SDKs, ads, analytics, or developer backend communication.
- **Minimal Network Access**: Network requests are made only to your own configured Navidrome server and to GitHub Releases when checking for updates.
- **Local Credential Storage**: Your server URL, username, and encrypted password stay strictly on your device.

---

## Requirements

- Android 8.0 (API 26) or higher

---

## Feedback

Found a bug or have a feature request? Please open an issue in [Issues](https://github.com/NolanRose412/YuePlayer/issues).

---

## Disclaimer

- This application is completely free, has **no account system, no ads, and no in-app purchases or recharge features**.
- Please download YuePlayer **only** from official channels (this repository's [GitHub Releases](https://github.com/NolanRose412/YuePlayer/releases) or official app stores). You can verify the official APK using the package name (`com.yue.player`) and the SHA-256 checksum published with each release.
- The developer assumes **no responsibility or liability** for any loss, damage, privacy breach, malware, or payment dispute caused by APKs downloaded from unofficial sources or tampered with / repackaged by third parties.

---

## License

This software is distributed free of charge as closed-source binaries. See [LICENSE](./LICENSE) for details.
