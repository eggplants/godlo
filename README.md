# <img src="fastlane/metadata/android/en-US/images/icon.png" alt="logo" width="48" align="top"> <ins>Godlo</ins>

[![ci](
  <https://github.com/eggplants/godlo/actions/workflows/ci.yml/badge.svg>
)](
  <https://github.com/eggplants/godlo/actions/workflows/ci.yml>
) [![release](
  <https://github.com/eggplants/godlo/actions/workflows/release.yml/badge.svg>
)](
  <https://github.com/eggplants/godlo/actions/workflows/release.yml>
) [![GitHub Release](
  <https://img.shields.io/github/v/release/eggplants/godlo?color=white>
)](
  <https://github.com/eggplants/godlo/releases/latest>
)

<!--
[<img
  src="https://f-droid.org/badge/get-it-on.png"
  alt="Get it on F-Droid"
  height="80" />
](
  <https://f-droid.org/packages/io.github.eggplants.godlo>
)
-->

An Android app that runs [yt-dlp], [gallery-dl] and [getjmanga] on the device, and lets you browse, read, watch and listen to what they saved.

[yt-dlp]: <https://github.com/yt-dlp/yt-dlp>
[gallery-dl]: <https://github.com/mikf/gallery-dl>
[getjmanga]: <https://pypi.org/project/getjmanga/>

<p>
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" alt="Downloads" width="15%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" alt="Image library" width="15%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" alt="Reader" width="15%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" alt="Video player" width="15%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/5.png" alt="Audio player" width="15%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/6.png" alt="Settings" width="15%">
</p>

## Features

- **Downloads**: paste a URL or share it from a browser or any other app. Godlo detects which
  tools can take the URL and whether it is video, audio or images. It then queues the download
  and runs it in the background with a progress notification.
  - [yt-dlp]: video (quality selectable) or audio (format selectable), and whole playlists.
  - [gallery-dl]: images from the sites it supports.
  - [getjmanga]: manga episodes, the next and previous ones too, with optional CBZ output.
    Works can be stored for **patrol**, which fetches their new episodes later.
- **Library**: the image, audio and video tabs list everything in the save directories,
  grouped by site and then by title, user or playlist. Files that other apps add or delete show
  up too.
- **Reader**: right-to-left, left-to-right or vertical, with single pages or two-page spreads.
- **Players**: an audio player with background playback, and a video player with
  picture-in-picture.
- **Tool updates**: update [yt-dlp], [gallery-dl] and [getjmanga] in the app without a new APK.
- English and Japanese UI, light and dark themes, and dynamic color.

## Install with F-Droid

1. Install [F-Droid](https://f-droid.org/en/docs/Get_F-Droid/)
1. Add [Godlo Repo](https://fdroid.link/#https://egpl.dev/godlo/fdroid/repo?fingerprint=555D27A1550F3FA8D55EBF8285366B5F3CA7154B55E8FD3055C12F8E1BDD371) and install Godlo app

## Development

[mise](https://mise.jdx.dev/) required.

```bash
# first
mise install
mise generate git-pre-commit -w

mise run build
mise run test
mise run lint
mise run format
```

## Build for distribution

```bash
# 1. Create the key (PKCS12, so the key password is the keystore password):
keytool -genkeypair -keystore release.jks -alias godlo -keyalg RSA -keysize 4096 -validity 36500

# 2. Fill in GODLO_KEYSTORE_BASE64 and GODLO_KEY_ALIAS:
cp .env.example .env
{
  echo "GODLO_KEYSTORE_BASE64=$(base64 -w0 release.jks)"
  echo "GODLO_KEY_ALIAS=godlo"
} >> .env

# 3. Add the two same passwords by hand: GODLO_KEYSTORE_PASSWORD / GODLO_KEY_PASSWORD
$EDITOR .env

# 4. Send everything to the repository's Actions secrets, and check it:
gh secret set --env-file .env
gh secret list

# 5. Test in local
mise run build:release

# 6. Tag
git tag vX.Y.Z-N -m ... && git push origin vX.Y.Z-N
```

## License

[MIT](LICENSE)
