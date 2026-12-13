# Sofatuner for LG webOS TVs

![Sofatuner splash screen](screenshots/splash.png)

An IPTV player for your own Xtream Codes and M3U sources, for LG webOS 4 and later. This repository holds the files [Homebrew Channel](https://www.webosbrew.org/) needs to install it and keep it up to date. The app has no channels or subscriptions of its own.

## Made for the big screen

Bring your own IPTV sources together in a remote-friendly TV interface. Browse live channels, see what's on, and find movies and series from your own library.

### Home

Browse live channels, movies, and series from your source on one remote-friendly home screen.

![Sofatuner home screen](screenshots/home.png)

### Programme guide

See channels and upcoming programmes at a glance, with a live preview window, current-time indicator, and filters for favourites and groups.

![Programme guide](screenshots/guide.png)

### Live TV channel list

Open the channel list while watching to see what is on now with progress bars, filter by group or number, and toggle favourites with a single press.

![Live TV side channel list with favourites](screenshots/live-channels.png)

### Movies

Browse your on-demand movie library by category with ratings and posters.

![Movies library](screenshots/movies.png)

### Series & episodes

Inspect series synopses, add titles to your watchlist, switch seasons, and play or download individual episodes.

![Series detail screen with seasons and episodes](screenshots/series-detail.png)

### Search

Find live channels, movies, and series across your source from one search screen.

![Search results across live TV and movies](screenshots/search.png)

### Settings

Switch themes, manage content sources and home server pairing, and configure playback, subtitles, and integrations.

![Settings screen](screenshots/settings.png)

*Screenshots use a fictional sample library. Channels, artwork, and guide data depend on your own source.*

## Install with Homebrew Channel

1. On the TV, open **Homebrew Channel** and press the gear icon.
2. Choose **Add repository** and enter:

   ```
   https://raw.githubusercontent.com/sofatuner/homebrew/main/homebrew-repository.json
   ```

3. Go back to the app list, open **Sofatuner** and choose **Install**. Updates appear in the same place.

The app runs without root. Recording and timeshift to a USB drive need a rooted TV.

## Home server (optional)

Each GitHub release also includes `sofatuner-home-server-<version>.tar.gz` (plus its `.sha256` checksum) for running the optional LAN home server on a Linux host, Raspberry Pi, or container with **Node.js 18+**.

### How it works

- **Account pool**: Add one or more Xtream Codes logins to the home server and it lends a free account to each device while it watches, releasing it when playback stops. Devices on one-stream accounts no longer kick each other off, and travelling devices can borrow a login for a set period.
- **Pairing & provisioning (`/provision`)**: Open **Pair with home server** on a TV, phone, or browser to get a 6-character code, then approve it in the web console at `http://<server-ip>:8744/provision`. From there you can manage each device's sources, settings, favourites, pinned/hidden groups, and health.
- **Browser & phone web app**: The home server serves Sofatuner directly at `http://<server-ip>:8744/` for browsers and phones on your network.
- **Series recordings & background downloads**: Schedule whole series or download VOD and catch-up programmes on the home server — it claims a free pool account automatically and records even when all TVs are off, then streams saved recordings to your devices over HTTP.
- **Independent clients & Home Assistant**: Every paired device keeps its own favourites, channel groups, settings and Home Assistant connection.
- **Rooted TV updates & remote support**: Offer signed updates over your LAN and manage rooted TVs from the console.

### Provisioning dashboard

#### Clients

Manage paired TVs and phones, inspect playback health, edit sources, settings, and preferences, or open the virtual Magic Remote and TV recovery tools.

![Provisioning dashboard — Clients tab](screenshots/provision-clients.png)

#### Recordings

Monitor live TV, series, and catch-up recordings, configure automatic expiration (default 90 days) and notification lead time, mark recordings as **Keep** to prevent auto-deletion, cancel scheduled timers, and watch saved recordings.

![Provisioning dashboard — Recordings tab](screenshots/provision-recordings.png)

#### VOD Downloads

Track active movie and series downloads with live transfer rates and ETAs, and browse, watch, or bulk-manage downloaded VOD titles (exempt from automatic expiration).

![Provisioning dashboard — VOD Downloads tab](screenshots/provision-downloads.png)

#### Accounts

Manage the shared Xtream Codes account pool, see which device is using or borrowing each login, and end travel loans.

![Provisioning dashboard — Accounts tab](screenshots/provision-accounts.png)

#### Updates

Track app versions across paired devices, trigger updates on rooted TVs, and monitor TV updater check-ins.

![Provisioning dashboard — Updates tab](screenshots/provision-updates.png)

#### Logs

Inspect a persistent, secret-redacting audit log of all home server interactions — including distributed TV update packages, client pairings, profile syncs, pool leases, recordings, remote support, and sign-in events — with category, actor, level, and search filters plus JSON export.

![Provisioning dashboard — Logs tab](screenshots/provision-logs.png)

### Quick start

```sh
sha256sum -c sofatuner-home-server-<version>.tar.gz.sha256
tar -xzf sofatuner-home-server-<version>.tar.gz
cd sofatuner-home-server-<version>
IPTV_HOST_DATA=/var/lib/iptv-host IPTV_HOST_PORT=8744 node host/main.js
```

On first start, the server prints a temporary password for `admin` in its log — open `http://<server-ip>:8744/provision` to sign in, set your own password, add accounts, and pair your TVs. An example systemd unit is included at `host/iptv-host.service`. All accounts, pairings, and recordings live under `IPTV_HOST_DATA` on your own machine; no credentials are included in the package.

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
