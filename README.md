# tealips

Mouth your words. tealips types them.

Macs with Apple silicon (M1 or newer), macOS 13 or later. English for now. Free beta.

**[Download tealips.dmg](https://github.com/maxtano/tealips-releases/releases/latest/download/tealips.dmg)** · [tealips.ai](https://tealips.ai) · [Privacy](https://tealips.ai/privacy)

## The first time you open it

1. Open `tealips.dmg` and drag tealips to Applications.
2. Open tealips. macOS asks because it came from the internet: click **Open**.

tealips is signed with a Developer ID and notarized by Apple. After the first time it opens like any app, and updates install themselves.

## Check your download

Each release lists its DMG's SHA-256. In Terminal:

```
shasum -a 256 ~/Downloads/tealips.dmg
```

Every release is signed with the same certificate. This prints its fingerprint, which matches `designated.txt` in every release:

```
codesign -dr - /Applications/tealips.app
```

## Problems

In tealips: the menu bar icon → **Send feedback…**, or write to hello@tealips.ai. Please report security issues there too, not in a public issue.

This repository holds release files only.
