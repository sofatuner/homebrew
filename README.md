# Sofatuner for LG webOS TVs

An IPTV player for your own Xtream Codes and M3U sources, for LG webOS 4 and later. This repository holds the files [Homebrew Channel](https://www.webosbrew.org/) needs to install it and keep it up to date. The app has no channels or subscriptions of its own.

## Made for the big screen

Bring your own IPTV sources together in a remote-friendly TV interface. Browse live channels, see what's on, and find movies and series from your own library.

### Home

A starting point for featured titles, recently watched channels and your watchlist.

![Sofatuner home screen with featured demo titles](screenshots/home.png)

### Programme guide

See channels and upcoming programmes at a glance, with filters for favourites and groups.

![Programme guide showing fictional demo channels and programmes](screenshots/guide.png)

### Movies and series

Explore your library by category and open titles for more details.

![Movie library showing fictional demo titles](screenshots/movies.png)

*Screenshots show the built-in demo account with fictional titles and channels. Artwork, listings and availability depend on your source.*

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
