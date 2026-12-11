# Flatpak build

This repository is a copy of the `flatpak` branch of
[livrasand/Updainium](https://github.com/livrasand/Updainium), with Flatpak
packaging added. The application code is upstream's, unchanged. Upstream is
the author of the app (GPL-3.0-only).

GitHub Actions builds the app from the source in this repository and packages
it as a Flatpak; nothing is downloaded from other repositories at build time.
The packages are on the [Releases](../../releases) page.

    flatpak install --user Updainium-<version>.flatpak
    flatpak run com.livrasand.updainium

Packaging files live in the repository root:

- `com.livrasand.updainium.json` - Flatpak manifest
- `com.livrasand.updainium.desktop` - desktop entry
- `com.livrasand.updainium.appdata.xml` - AppStream metainfo
- `.github/workflows/flatpak.yml` - build workflow

The manifest in `packaging/flatpak/` is upstream's and is kept as is; it does
not build as of v1.7.0-canary.2. The root files differ from it in four points:
the release source is the binary built in CI instead of a `.deb` URL with an
unexpanded `${version}`, and the desktop entry and metainfo are fixed so that
`appstreamcli compose` accepts them.

This is an unofficial test build, not the Flathub submission.
