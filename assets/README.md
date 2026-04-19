# Public Assets

This directory stores public-facing images and release support assets for the SubCap distribution repo.

## Layout

```text
assets/
  hero/
  screenshots/
  release/
  logo/
```

## Required Assets For REL-01

| File | Purpose | README position | Caption premise |
| --- | --- | --- | --- |
| `hero/subcap-hero-overlay-en.png` | English README hero image showing HUD-style translated subtitles near the upper part of a game screen | Top of English README, after the download link | SubCap keeps translated text close to the play area without hiding it |
| `hero/subcap-hero-overlay-ja.png` | Japanese README hero image showing HUD-style translated subtitles near the upper part of a game screen | Top of Japanese README, after the download link | SubCap keeps translated text close to the play area without hiding it |
| `screenshots/subcap-live-update-en.gif` | English animated preview showing subtitles changing as captured game text changes | English README Preview section, first media | SubCap updates subtitles without requiring region selection for each text change |
| `screenshots/subcap-live-update-ja.gif` | Japanese animated preview showing subtitles changing as captured game text changes | Japanese README Preview section, first media | SubCap updates subtitles without requiring region selection for each text change |
| `screenshots/subcap-investigation-mode.png` | Investigation mode shot showing original and translated text side by side | Preview section, second image | Users can inspect a phrase more carefully outside the live subtitle flow |

## Capture Guidelines

- Use real app UI and real subtitle behavior whenever possible.
- Avoid private project notes, local paths, API keys, logs, or source repo details in screenshots.
- Prefer 16:9 or wide images for `hero/`; keep subtitles readable after GitHub README scaling.
- Keep UI language aligned with the README variant when possible. Split hero / animation assets by language when translated subtitles are embedded in the image.
- Do not use copyrighted game assets in a way that becomes the main subject of the image. The image should demonstrate the subtitle experience, not promote the underlying game.
- Use an animated preview instead of a before / after comparison when the live subtitle update behavior explains the value better.
- Use an investigation mode screenshot instead of a setup shot when README must also cover the non-live translation use case.
- Do not include software info or update check screenshots in README unless they become user-facing selling points. Keep update details in FAQ / Notes.
- Keep filenames stable once referenced from README or release notes.

## Release Note Assets

Place images used only from GitHub Release notes under `release/`. Prefer reusing README images unless a release-specific change needs a separate visual.

## Logo Assets

Place app icon, logo, favicon, and social preview candidates under `logo/`.

| File | Purpose |
| --- | --- |
| `logo/subcap-logo.svg` | Source logo artwork |
| `logo/subcap-logo-1024.png` | High-resolution raster logo for public pages or social previews |
| `logo/subcap-icon-16.png` through `logo/subcap-icon-1024.png` | Raster icon exports for favicon, app metadata, and public repo usage |
| `logo/favicon.ico` | Public repository / website favicon |
