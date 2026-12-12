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

## Home server (optional)

Each GitHub release also includes `sofatuner-home-server-<version>.tar.gz` (plus its `.sha256` checksum) for running the optional LAN home server on a Linux host, Raspberry Pi, or container with **Node.js 18+**. It shares Xtream account pools, client provisioning (`/provision`), preferences, series recordings, and Home Assistant integration across your devices.

```sh
tar -xzf sofatuner-home-server-<version>.tar.gz
cd sofatuner-home-server-<version>
IPTV_HOST_DATA=/var/lib/iptv-host IPTV_HOST_PORT=8744 node host/main.js
```

An example systemd unit is included at `host/iptv-host.service`. Accounts, client pairings, and recordings live under `IPTV_HOST_DATA` and are configured on your own machine — no credentials are included in the package.

## What it does

### Your sources and library

- Connect and save Xtream Codes accounts or M3U playlists, with support for multiple sources and an offline demo account.
- Browse live TV, movies and series by category; search your library and continue watching from saved positions.
- Keep favourites and a watchlist, and organise channels and groups: reorder, hide, pin, and choose channel numbering.
- Optionally show trending series and recent movie releases on Home with your own TMDB API key.

### Live TV and the guide

- Browse a full-screen programme guide, channel lists and a mini guide while watching. Xtream and XMLTV guide data are supported.
- Tune a current programme, set a reminder for an upcoming one, or play catch-up when your provider offers it.
- Pause and rewind live TV with local timeshift; schedule and manage recordings, and download available catch-up programmes, movies and episodes to your recording drive.
- Navigate with the LG remote, including channel numbers, on-screen controls and hold-to-edit actions.

### Playback and viewing

- Choose available audio and subtitle tracks, adjust subtitle appearance and picture size, and sync audio and subtitles where supported.
- See stream details and Dolby, HDR and resolution indicators when available; use the connection screen to inspect playback and network conditions.
- Resume movies and episodes, and move between episodes from the player.

### Optional integrations

- Use the assistant with your own OpenRouter key to find titles, channels and guide events, manage your watchlist and organise channel groups.
- Connect Home Assistant to control lights and view supported dashboards from the TV.
- Pair with a home server to share sources, preferences and Home Assistant settings across supported devices, or to receive updates on a rooted TV.

Features and programme data depend on your source, TV and setup. USB recording and local timeshift require a rooted TV and suitable storage; catch-up requires provider support. The assistant, TMDB and Home Assistant require their own configuration.

Tested on webOS 4 and webOS 26. Sign-in details for your sources are stored unencrypted in the app's own storage on the TV.

Use it only with sources you have the right to watch.

## Licences of included parts

hls.js (Apache 2.0), Material Design Icons (Pictogrammers Free License) and the Inter font (SIL Open Font License 1.1). Their licence texts are inside the package.
