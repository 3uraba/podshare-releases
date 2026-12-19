<div align="center">

<img src="docs/logo.png" width="96" alt="PodShare logo: two people sharing one pair of earphones" />

# PodShare

**Listen together, each in your own headphones.**

[![Latest release](https://img.shields.io/github/v/release/3uraba/podshare-releases?style=flat-square&label=latest&color=1ed760)](https://github.com/3uraba/podshare-releases/releases/latest)
[![Android 10+](https://img.shields.io/badge/Android-10%2B-3ddc84?style=flat-square)](https://podshare-iota.vercel.app/download)
[![Website](https://img.shields.io/badge/website-podshare--iota.vercel.app-111?style=flat-square)](https://podshare-iota.vercel.app)

[**Download**](https://github.com/3uraba/podshare-releases/releases/latest) · [Website](https://podshare-iota.vercel.app) · [Web player](https://podshare-iota.vercel.app/listen) · [Features](#features) · [Install](#installing-and-updating) · [FAQ](#faq) · [How it works](#how-it-works) · [Changelog](CHANGELOG.md)

<a href="https://podshare-iota.vercel.app"><img src="docs/screenshots/landing.jpg" width="820" alt="The PodShare website: the headline, download buttons, and the app and web player side by side" /></a>

<p>
  <img src="docs/screenshots/demo.gif" width="220" alt="Going live from the app, then a listener joining from a browser" />
  <img src="docs/screenshots/invite.webp" width="220" alt="Inviting a friend with a QR code" />
  <img src="docs/screenshots/explore.webp" width="220" alt="The Explore map of live stations and their listeners" />
</p>

</div>

---

You're on the bus with a friend and want them to hear what you're playing. Handing over one earbud means you both get half the song and all of the bus. With PodShare you go live with whatever's playing on your phone, and friends hear it in their own headphones a fraction of a second later. They tune in from a link or a QR code, in the app or straight from a browser, whether they're next to you or in another country.

Free, no account, no ads. The microphone is never used.

This repository holds the release builds. The source code is private.

## Features

<table>
<tr>
<td width="50%" align="center">
<img src="docs/screenshots/share.webp" width="220" alt="The Share screen: room name, private passcode switch, station colour and Go live" />
</td>
<td width="50%">

### Go live from any app
Play music, a podcast or a video in any app that allows capture and tap **Go live**. Pick a room name, a cover and a station colour, and optionally show the song that's playing.

Lock the room with a 4-digit passcode if you want it private. Locked rooms hide names on the map.

</td>
</tr>
<tr>
<td width="50%">

### Nothing to install to listen
An invite link or QR code opens the app, or the web player if they don't have it. The web player works in any modern browser, iPhone included, with reactions and short messages to the room.

Links look like `podshare-iota.vercel.app/r/<room>` and always land on the room, never on the website's front page.

</td>
<td width="50%" align="center">
<img src="docs/screenshots/web-live.jpg" width="300" alt="The web player listening to a live station" />
</td>
</tr>
<tr>
<td width="50%" align="center">
<img src="docs/screenshots/reactions.webp" width="220" alt="A reaction and a message from a listener arriving in the live room" />
</td>
<td width="50%">

### Your room at a glance
Listeners gather round you on the room map. Tap someone to hand them the station or remove them.

Anyone in the room can send a reaction or a message of up to 80 characters.

</td>
</tr>
<tr>
<td width="50%">

### See who's live
Explore is a map of every station and who's listening to it. Drag, pinch to zoom, and tap a station to tune in. The website shows the same map. Settings can take you off it.

</td>
<td width="50%" align="center">
<img src="docs/screenshots/explore.gif" width="300" alt="The Explore map filling in as stations and their listeners appear" />
</td>
</tr>
</table>

### Widgets

<p>
  <img src="docs/screenshots/widgets.webp" width="300" alt="The two home-screen widgets: your station, and the stations live now" />
</p>

**Your station** goes live in one tap and shows who is listening. **Live now** lists the top stations on air, without opening the app.

## Installing and updating

1. Download `PodShare.apk` from the [latest release](https://github.com/3uraba/podshare-releases/releases/latest). It needs Android 10 or newer on a 64-bit phone.
2. Open it on your phone. If Android asks, allow installs from your browser.
3. To update later, open Settings in the app and tap Check for updates. Android asks you to confirm each install, and only installs updates signed the same way as the version you have.

### Check your download

Every release is signed with the same key. Its SHA-256 certificate fingerprint is:

```
BE:D9:0F:0C:5C:51:3A:08:CE:03:09:34:6A:72:10:4B:70:58:BE:E4:8E:1B:A4:A0:E5:01:39:FF:1D:F3:D1:C7
```

Check a file with `apksigner` from the Android SDK build tools:

```sh
apksigner verify --print-certs PodShare.apk
```

The line `Signer #1 certificate SHA-256 digest` should read `bed90f0c5c513a08ce0309346a72104b7058bee48e1ba4a0e50139ff1df3d1c7`. From v0.7.1, the release notes also list the SHA-256 of each file.

## Permissions and privacy

<img src="docs/screenshots/settings.webp" width="220" align="right" alt="Settings in PodShare, explaining each permission" />

- PodShare never uses the microphone. It captures only the sound your phone is playing, and only from apps that allow it. Apps that block capture, such as some streaming services and calls, stay silent.
- Android asks you to allow screen capture each time you go live, because that's how it grants access to playing audio. PodShare doesn't record the screen.
- Room passcodes are never stored as typed: the server keeps a salted hash and limits how many guesses each address gets.
- There are no accounts. Rooms are deleted automatically after 24 hours.

Settings explains each permission and opens the Android screen where you can change it. The full [privacy policy](https://podshare-iota.vercel.app/privacy) is on the website.

<br clear="right" />

## FAQ

**Android says "App not installed".**
Check that your phone runs Android 10 or newer and is 64-bit: PodShare is built for 64-bit ARM phones only. If you have a copy of PodShare that was signed differently, such as a test build, Android won't install over it. Uninstall that copy first, then install the release from here.

**A setting is greyed out or says "Restricted setting".**
Android blocks some settings, such as notification access, for apps installed outside the Play Store. Open App info for PodShare, tap ⋮ in the top corner, choose Allow restricted settings and confirm, then turn the setting on. If ⋮ isn't there, try to turn the setting on once first: the option only appears after Android has blocked it. The Permissions part of Settings in the app has a button that opens App info.

**My station is silent.**
The app that's playing probably blocks capture. Many games and some video and streaming apps do, and PodShare can't get round that. To check an app, open Settings → Can this app be shared?

**Which apps can I share?**
Most music, podcast, video and game apps. Apps that block capture, protected (DRM) content, calls and notifications stay silent, as Android requires. PodShare tells you when the app you're playing blocks it.

**Does it work on iPhone?**
iPhone users can listen in the browser. Hosting a station is Android only for now.

**How far behind is it?**
Usually a few hundred milliseconds. Bluetooth headphones add their own delay on top, which no app can measure.

**How do updates work?**
When you open PodShare and a newer release is out, it asks you to update. You can also open Settings and tap Check for updates. PodShare downloads the release from this repository and hands it to Android, which asks you to confirm. Android only installs an update signed with the same key as the version you have.

**Sharing stops when the screen is off.**
Turn off battery optimisation for PodShare in App info → Battery.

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

- **Capture.** Android's playback capture records only what apps play. PodShare never opens the microphone.
- **Respects the platform.** Android asks for consent every session, and there are no workarounds: apps that block capture, DRM content and calls stay silent. PodShare detects a blocking app and says so.
- **Stream.** 48 kHz audio, Opus at 64 to 160 kbps over WebRTC. LiveKit Cloud relays it over Wi-Fi or mobile data, with automatic rejoin and a live latency estimate on each listener.
- **Server.** A small TypeScript service on Vercel hands out 10-minute tokens (hosts may only publish, listeners may only subscribe) and keeps rooms, covers and the map in Upstash Redis. No LiveKit keys are in the app. Private-room passcodes are scrypt-hashed and rate limited.
- **Website.** Plain HTML, CSS and JavaScript with a strict Content Security Policy and no third-party scripts.
- **App.** Kotlin, Jetpack Compose and Material 3 Expressive.
- **Tests.** Automated tests cover the app's core logic and the server, and run on every push.

## Support and security

- Bugs and ideas: [open an issue](https://github.com/3uraba/podshare-releases/issues/new/choose).
- Questions: the [contact page](https://podshare-iota.vercel.app/contact).
- Security problems: report them privately, as [SECURITY.md](SECURITY.md) explains.

## Changelog

[CHANGELOG.md](CHANGELOG.md) lists every release, newest first. Builds are on the [releases page](https://github.com/3uraba/podshare-releases/releases).
