# TermuC (Charlie187-dev fork)

A C/C++ IDE for Android, backed by Termux.

This is Charlie187-dev's fork of [RainbowC0/TermuC](https://github.com/RainbowC0/TermuC),
which is based on [MrIkso/CodeEditor](https://github.com/MrIkso/CodeEditor).
The upstream project is distributed on
[F-Droid](https://f-droid.org/packages/cn.rbc.termuc).

## Download

- APKs: [Releases](https://github.com/Charlie187-dev/TermuC/releases)
- CI artifacts: [Actions](https://github.com/Charlie187-dev/TermuC/actions)

## Technology

TermuC talks to Termux through `com.termux.RUN_COMMAND`, so the compiler,
`clangd`, `gdb` and the rest of the toolchain come from the Termux
installation. The editor itself is the `codeeditor` module in this repo.

## Features

- C/C++/Java/JavaScript/JSON highlighting
- Autocompletion, formatting, diagnostics through `clangd`
- Compile flags, project management, dark mode
- GDB debugging panel
- Go to definition, symbol renaming, semantic highlighting

## Setup

Termux and the Termux:API pieces must be installed and configured first.
See the [upstream wiki](https://github.com/RainbowC0/TermuC/wiki/Setup).

## Build

Requirements: JDK 17+, Android SDK (compileSdk 34).

```sh
./gradlew assembleDebug
```

Release builds are signed when these environment variables are present:

```sh
KEYSTORE_FILE=/path/to/release.jks \
KEYSTORE_PASSWORD=... \
KEY_ALIAS=termuc \
KEY_PASSWORD=... \
./gradlew assembleRelease
```

Without them `assembleRelease` produces an unsigned APK.

## Release automation

`.github/workflows/release.yml` builds a signed release APK and attaches it
to a GitHub Release when a `v*` tag is pushed. The signing keystore is kept in
repository secrets; it is not part of the source tree.

## Credits

- [RainbowC0/TermuC](https://github.com/RainbowC0/TermuC) - upstream
- [MrIkso/CodeEditor](https://github.com/MrIkso/CodeEditor) - editor base

## License

GPL-3.0, see [LICENSE.md](LICENSE.md).
