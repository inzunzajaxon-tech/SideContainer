# SideContainer

SideContainer is a combined LiveContainer + SideStore source/build project.

## Components

- `LiveContainer/` — LiveContainer source, including its SideStore integration.
- `SideStoreSource/` — SideStore source from the `LiveContainerSupport` branch, which is the compatibility branch used by LiveContainer's official combined build.
- `.github/workflows/build.yml` — macOS/Xcode build workflow. The generated combined IPA packages the SideStore nightly artifact published by `LiveContainer/SideStore` using LiveContainer's upstream integration script.

> The bundled SideStore is the current LiveContainer-compatible nightly, not a direct insertion of the standalone SideStore release IPA. The standalone app and the built-in SideStore are packaged differently. Update/test the compatibility branch before changing that source.

## Build

Run **Actions → Build → Run workflow** in GitHub to build on an Apple Xcode runner. The workflow produces an unsigned `LiveContainer.ipa` and `LiveContainer+SideStore.ipa` as run artifacts. Sign/install using a supported method and your own signing setup. iSH cannot build iOS apps because it does not include Xcode or Apple SDKs.

This repository contains upstream projects and their original licenses. See `LICENSE` and `SideStoreSource/LICENSE`.

Upstream: [LiveContainer](https://github.com/LiveContainer/LiveContainer) · [SideStore](https://github.com/LiveContainer/SideStore/tree/LiveContainerSupport)
