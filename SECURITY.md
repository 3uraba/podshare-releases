# Security

## Reporting a problem

Please report security problems privately, not in a public issue.

1. Open the [Security tab](https://github.com/3uraba/podshare-releases/security) of this repository.
2. Click **Report a vulnerability** and fill in the form.

Only you and the maintainer can see the report. Include the PodShare version (Settings → Updates), your phone model and Android version, and the steps that show the problem.

## What's in scope

- The PodShare Android app, as downloaded from the [releases page](https://github.com/3uraba/podshare-releases/releases).
- The website, [podshare-iota.vercel.app](https://podshare-iota.vercel.app), including the web listener.
- The room server behind it (`podshare-iota.vercel.app/api`), which hands out access tokens and keeps rooms and passcode hashes.

Out of scope: LiveKit, Vercel and other services PodShare uses. Report problems in those to the service itself.

## Check that a download is genuine

Only download PodShare from this repository's [releases page](https://github.com/3uraba/podshare-releases/releases). Every release is signed with the same key. Its SHA-256 certificate fingerprint is:

```
BE:D9:0F:0C:5C:51:3A:08:CE:03:09:34:6A:72:10:4B:70:58:BE:E4:8E:1B:A4:A0:E5:01:39:FF:1D:F3:D1:C7
```

To check a file, use `apksigner` from the Android SDK build tools:

```sh
apksigner verify --print-certs PodShare.apk
```

The line `Signer #1 certificate SHA-256 digest` should read `bed90f0c5c513a08ce0309346a72104b7058bee48e1ba4a0e50139ff1df3d1c7`. If it doesn't, don't install the file.

From v0.7.1, the release notes also list the SHA-256 of each APK. Compare it with `sha256sum PodShare.apk` (Linux, macOS) or `Get-FileHash PodShare.apk` (Windows PowerShell).
