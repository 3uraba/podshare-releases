# PodShare

**Listen together, each in your own headphones.**

Share what's playing on your Android phone, live, with friends next to you or anywhere in the world. They listen in the PodShare app or straight from a browser link. No account, no ads.

**[Download the latest APK](https://github.com/3uraba/podshare-releases/releases/latest)** · [Website](https://podshare-iota.vercel.app)

This repository holds release builds only. The source code is private.

## What it does

- Go live with whatever is playing on your phone; friends hear it about a second behind
- Invite with a link or QR code; listeners need nothing installed
- Private rooms with a 4-digit passcode
- A live map of stations you can tune into
- Reactions and short messages while you listen
- Room covers, station colours, now playing and home-screen widgets
- The microphone is never used; only audio from apps that allow capture

Requires Android 10 or later.

## How it's built

- **Android app:** Kotlin and Jetpack Compose (Material 3 Expressive). Captures media audio with Android's MediaProjection and AudioPlaybackCapture APIs.
- **Streaming:** audio is encoded with Opus and sent over WebRTC through LiveKit Cloud, with TURN relays so phones on different networks can connect.
- **Server:** TypeScript on Vercel. Issues short-lived LiveKit tokens, runs rooms and passcodes (scrypt-hashed, rate limited) and stores room data in Upstash Redis.
- **Web listener:** a browser page that joins the same rooms.

Built with Claude as an AI coding assistant.

## Installing and updating

1. Download `PodShare.apk` from the [latest release](https://github.com/3uraba/podshare-releases/releases/latest).
2. Open it on your phone and allow installs from your browser if Android asks.
3. To update, use **Settings → Check for updates** in the app. Android asks you to confirm each install.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for every release.
