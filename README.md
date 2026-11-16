# PodShare

Listen together, each in your own headphones.

PodShare shares what's playing on your Android phone, live, with friends next to you or anywhere in the world. They can listen in the app or straight from a browser link, and nobody needs an account.

[Download the latest APK](https://github.com/3uraba/podshare-releases/releases/latest) or visit the [website](https://podshare-iota.vercel.app).

This repository holds release builds only. The source code is private.

## What it does

- Go live with whatever is playing on your phone, and friends hear it about a second later
- Invite people with a link or a QR code; listeners don't have to install anything
- Lock a room with a 4-digit passcode
- Find stations to tune into on a live map
- Send reactions and short messages while you listen
- Add a room cover, a station colour, the song that's playing and home-screen widgets

PodShare never uses the microphone. It only captures audio from apps that allow it. It needs Android 10 or later.

## How it's built

The Android app is written in Kotlin with Jetpack Compose. It captures media audio through Android's MediaProjection and AudioPlaybackCapture APIs, encodes it with Opus and streams it over WebRTC through LiveKit Cloud, which relays the audio when phones are on different networks.

A small TypeScript server on Vercel hands out short-lived LiveKit tokens and runs the rooms. Passcodes are stored as scrypt hashes with rate-limited guesses, and room data lives in Upstash Redis. A web page lets people join the same rooms from a browser.

I built it with Claude as an AI coding assistant.

## Installing and updating

1. Download `PodShare.apk` from the [latest release](https://github.com/3uraba/podshare-releases/releases/latest).
2. Open it on your phone. If Android asks, allow installs from your browser.
3. To update later, open Settings in the app and tap Check for updates. Android asks you to confirm each install.

## Changelog

[CHANGELOG.md](CHANGELOG.md) lists every release.
