# Onyx Homebrew tap

The [Homebrew](https://brew.sh) tap for [Onyx](https://github.com/onyx-notes/onyx).

## Install

```sh
brew install --cask onyx-notes/onyx/onyx
```

or, equivalently:

```sh
brew tap onyx-notes/onyx
brew install --cask onyx
```

## Upgrade

```sh
brew upgrade --cask onyx
```

## About this repo

Homebrew requires a tap repository to be named `homebrew-<name>`, which is why
this lives outside the main [onyx](https://github.com/onyx-notes/onyx) repo.
[`Casks/onyx.rb`](Casks/onyx.rb) is updated automatically by the app's release
workflow — each release fills in the version and the DMG's `sha256`. Please
don't edit it by hand.
