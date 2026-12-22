# JUWEL

An AI workspace where you and your agents work together. Tell JUWEL what you want done, work alongside it, and stop it any time.

- **In your browser:** [app.juwel.ai](https://app.juwel.ai)
- **On your Mac:** [download the latest release](https://github.com/Vext-Labs-Inc/juwel/releases/latest)

This repository holds the Mac releases. Each one is signed by Vext Labs, Inc. and notarized by Apple.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/Vext-Labs-Inc/juwel/releases/latest).
2. Open it and drag JUWEL into Applications.
3. Open JUWEL and say what you want done.

It needs a Mac with Apple silicon and macOS 13 or newer.

## Check your download

The sha256 of every file is in its release notes.

```sh
shasum -a 256 JUWEL-*.dmg
spctl -a -vv -t open --context context:primary-signature JUWEL-*.dmg
```

The second command should answer `source=Notarized Developer ID`.

## Your work

Projects, chats, notes and files are kept on your Mac. This version has no model that runs on your Mac: answers come from JUWEL's cloud. JUWEL asks once for each project before its chats and notes go there, what you send then leaves your Mac, and you can take that back in the project's details.

## Help

Write to juwel@vextlabs.ai. For a security problem, see [vextlabs.ai/.well-known/security.txt](https://vextlabs.ai/.well-known/security.txt).

## Terms

You may download and use JUWEL for Mac under our [terms](https://vextlabs.ai/terms); see also [privacy](https://vextlabs.ai/privacy). The app is not open source, and this repository holds no source code. Open-source parts inside the app keep their own licences, which ship with it.

© 2026 Vext Labs, Inc.
