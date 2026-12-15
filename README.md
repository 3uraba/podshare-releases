<div align="center">

<img src="docs/logo.png" width="96" alt="PodShare logo: two people sharing one pair of earphones" />

# PodShare

**Listen together, each in your own headphones.**

[![Latest release](https://img.shields.io/github/v/release/3uraba/podshare-releases?style=flat-square&label=latest&color=1ed760)](https://github.com/3uraba/podshare-releases/releases/latest)
[![Android 10+](https://img.shields.io/badge/Android-10%2B-3ddc84?style=flat-square)](https://podshare-iota.vercel.app/download)
[![Website](https://img.shields.io/badge/website-podshare--iota.vercel.app-111?style=flat-square)](https://podshare-iota.vercel.app)

[**Download**](https://github.com/3uraba/podshare-releases/releases/latest) · [Features](#features) · [Install](#installing-and-updating) · [How it works](#how-it-works) · [Changelog](CHANGELOG.md)

<p>
  <img src="docs/screenshots/hosting.webp" width="220" alt="Hosting a live station, with one listener connected" />
  <img src="docs/screenshots/invite.webp" width="220" alt="Inviting a friend with a QR code" />
  <img src="docs/screenshots/explore.webp" width="220" alt="The Explore map of live stations and their listeners" />
</p>

</div>

---

PodShare shares whatever is playing on your Android phone, live, with friends next to you or anywhere in the world. They hear it about a second later, in the app or straight from a browser link, and nobody needs an account.

This repository holds the release builds. The source code is private.

## Features

<table>
<tr>
<td width="50%" align="center">
<img src="docs/screenshots/share.webp" width="220" alt="The Share screen: room name, private passcode switch, station colour and Go live" />
</td>
<td width="50%">

### Go live in one tap
Pick a room name, a station colour and an optional cover, then go live with whatever is playing on your phone: music, a podcast or a video.

Make the room private with a 4-digit passcode, and choose whether listeners see the song that's playing. You can hand the station over to a listener.

</td>
</tr>
<tr>
<td width="50%">

### Invite anyone
Share a link or a QR code. Friends with the app open it there, and everyone else listens in their browser, with nothing to install.

Listeners can send reactions and short messages while they listen.

</td>
<td width="50%" align="center">
<img src="docs/screenshots/web-listener.webp" width="360" alt="The PodShare web page playing a live station, with a volume slider and the Live now map" />
</td>
</tr>
<tr>
<td width="50%" align="center">
<img src="docs/screenshots/explore.webp" width="220" alt="The Explore map of live stations and their listeners" />
</td>
<td width="50%">

### Find stations
Explore is a map of every live station and who is listening, which you can drag and zoom. Tap a station to tune in. Settings can take you off the map.

There are home-screen widgets too.

</td>
</tr>
</table>

## Installing and updating

1. Download `PodShare.apk` from the [latest release](https://github.com/3uraba/podshare-releases/releases/latest). It needs Android 10 or newer.
2. Open it on your phone. If Android asks, allow installs from your browser.
3. To update later, open Settings in the app and tap Check for updates. Android asks you to confirm each install, and only installs updates signed the same way as the version you have.

## Permissions and privacy

- PodShare never uses the microphone. It captures only the sound your phone is playing, and only from apps that allow it. Apps that block capture, such as some streaming services and calls, stay silent.
- Android asks you to allow screen capture each time you go live, because that's how it grants access to playing audio. PodShare doesn't record the screen.
- Room passcodes are never stored as typed: the server keeps a salted hash and limits how many guesses each address gets.
- There are no accounts. Rooms are deleted automatically after 24 hours.

The full [privacy policy](https://podshare-iota.vercel.app/privacy) is on the website.

## How it works

```mermaid
flowchart LR
  H[Host phone<br/>captures playing audio] -- Opus over WebRTC --> L[LiveKit]
  L --> A[Listeners in the app]
  L --> B[Listeners in a browser]
  H -. asks to host .-> S[PodShare server]
  A -. asks to join .-> S
  B -. asks to join .-> S
  S -- short-lived access tokens --> H
  S --- R[(Redis: rooms,<br/>passcode hashes)]
```

- **Capture:** the Android app uses Android's audio playback capture, encodes the sound with Opus and streams it live over WebRTC.
- **Delivery:** LiveKit relays the stream to every listener, so it works even when the phones are on different networks.
- **Rooms:** a small server on Vercel hands out short-lived access tokens, so the streaming keys never leave the server. It keeps rooms, hand-offs and passcode hashes in Redis, and rate-limits requests.
- **Tests:** automated tests cover the app's core logic and the server.

## Changelog

[CHANGELOG.md](CHANGELOG.md) lists every release, newest first. Builds are on the [releases page](https://github.com/3uraba/podshare-releases/releases).
