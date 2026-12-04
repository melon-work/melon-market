# Melon IDE Plugin Market

**English** | [简体中文](./README.zh-CN.md)

This repository holds the official plugin market index for [Melon IDE](https://github.com/melon-work/melon). Melon IDE reads `index.json` from here to list the plugins that can be installed, updated, and uninstalled from the **Market** tab.

## How it works

- `index.json` is the market index (schema version 1). It is served as a static file through GitHub Pages: `https://melon-work.github.io/melon-market/index.json`.
- Plugin packages are standard zip files named `<name>-<version>-<platform>.zip`. Official packages are attached to the [releases](https://github.com/melon-work/melon-market/releases) of this repository. Each `artifacts[]` entry in the index gives the download URL together with the SHA-256 checksum and the size in bytes.
- The Melon IDE back end checks the SHA-256 checksum of every download before it unpacks the package, and refuses to install a package whose checksum does not match the index.

## Pointing a Melon IDE installation at this market

In `melon-sys.toml`:

```toml
[market]
index_url = "https://melon-work.github.io/melon-market/index.json"
```

## Third-party plugins

Plugin packages do not have to be hosted here. The `url` and `mirrors` of an artifact may point to any public HTTP(S) location, so this repository can list a third-party plugin while the binaries stay on the author's own hosting.

To submit a plugin:

1. Package the plugin and generate its index entry. The Melon IDE repository ships `scripts/pack-plugin.ps1` for this; pass `-WriteIndex` and `-ArtifactBaseUrl <your download base URL>`.
2. Test the package against a Melon IDE back end that reads a local copy of the updated index: the plugin is listed, installs, and runs.
3. Open a pull request that adds the plugin's entry to `index.json`. A maintainer reviews it and merges it.

A submission must satisfy these rules:

- `id` starts with `#`, followed only by lowercase letters, digits, or hyphens. The prefixes `host`, `key-`, `client-`, and `core-` are reserved.
- `versions[]` is sorted in descending semantic-version order. Each version is unique and matches the version inside the packaged `manifest.json`.
- Every version has at least one entry in `artifacts[]` with `platform`, `format` (`zip`), `url`, `sha256`, and `size`.
- A published `(id, version, platform)` combination is immutable. To ship a change, publish a new version.
- One package is at most 256 MiB, and the whole index is at most 4 MiB.

## Status

The index is empty for now. Official plugins will be published with the first public release of Melon IDE.
