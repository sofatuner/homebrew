# Sofatuner for LG webOS TVs

![Sofatuner splash screen](screenshots/splash.png)

An IPTV player for your own Xtream Codes and M3U sources, for LG webOS 4 and later. This repository holds the files [Homebrew Channel](https://www.webosbrew.org/) needs to install it and keep it up to date. The app has no channels or subscriptions of its own.

## Made for the big screen

Bring your own IPTV sources together in a remote-friendly TV interface. Browse live channels, see what's on, and find movies and series from your own library.

### Home

Find channels from your source on the home screen.

![Sofatuner home screen with channels from iptv-org Netherlands](screenshots/home.png)

### Programme guide

See channels and upcoming programmes at a glance, with filters for favourites and groups.

![Programme guide with channels from iptv-org Netherlands](screenshots/guide.png)

### Search

Find channels across your source from one search screen.

![Search results for channels from iptv-org Netherlands](screenshots/search.png)

*Screenshots use the public [iptv-org Netherlands playlist](https://github.com/iptv-org/iptv). Channels and guide data depend on your source.*

## Install with Homebrew Channel

1. On the TV, open **Homebrew Channel** and press the gear icon.
2. Choose **Add repository** and enter:

   ```
   https://raw.githubusercontent.com/sofatuner/homebrew/main/homebrew-repository.json
   ```

3. Go back to the app list, open **Sofatuner** and choose **Install**. Updates appear in the same place.

The app runs without root. Recording and timeshift to a USB drive need a rooted TV.

## What it does

- Live TV with a programme guide, catch-up, movies and series
- Timeshift and recording to a USB drive
- Subtitles, audio track choice, Dolby and HDR badges
- Home Assistant lights and dashboards (optional)

Tested on webOS 4 and webOS 26. Sign-in details for your sources are stored unencrypted in the app's own storage on the TV.

Use it only with sources you have the right to watch.

## Licences of included parts

hls.js (Apache 2.0), Material Design Icons (Pictogrammers Free License) and the Inter font (SIL Open Font License 1.1). Their licence texts are inside the package.
