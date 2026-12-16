# Spool

**A Netflix-style Jellyfin client for LG webOS TVs and Windows, with Live TV.**

Spool puts your Jellyfin library on the big screen with a dark, poster-first interface built for the TV remote. It picks the best version of every title for you, finds subtitles, skips intros and credits, and adds a full Live TV guide for your IPTV provider. The same app runs on Windows as a portable program with a built-in player that handles every format.

[**Download the latest release**](https://github.com/telenice/spool/releases/latest)

---

## Features

**Browse**
- A Home screen with a banner, Continue Watching, Next Up, Upcoming and a row for each library or collection. You choose which rows appear.
- Movies, TV Shows and Watchlist pages with sorting, filters (unwatched, in progress, still airing…) and genres.
- Details pages with cast, ratings, trailers, “More like this” and a season / episode browser.
- Rate titles with Not for me / I like this / Love this.

**Watch**
- Spool ranks every version of a title by what matters to you (resolution, HDR, audio, size…) and plays the best one. Hold OK on Play to choose another.
- Subtitles from OpenSubtitles, matched to your exact file and synced automatically, plus subtitle tracks inside MKV files.
- Skip intros, recaps and credits, either with a button or automatically.
- The next episode starts on its own, in the same quality you were watching.

**Live TV**
- Works with Xtream Codes or M3U playlists with an XMLTV guide.
- A full programme guide with categories, favourites, a live preview and channel numbers on the remote.
- Catch-up and Start over on channels whose provider keeps an archive, and pause for live TV.

**For the household**
- Profiles with names and pictures, each with its own Jellyfin account and/or Live TV source. Switching profiles needs no password.
- Optional watch tracking with Trakt, SIMKL, MDBList and PublicMetaDB.
- Optional TMDB ratings with your own free TMDB key.

**Updates**
- Spool checks for new versions itself and installs them in a couple of clicks: Settings › General › Check for updates.

---

## What you need

| | |
|---|---|
| **TV** | An LG TV with webOS 22 or newer (2022 models onwards). webOS 5 and 6 (2020–2021) mostly work. Older TVs aren’t supported. |
| **On the TV** | Spool isn’t in the LG Content Store. It’s installed with [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) on a rooted TV, or with Developer Mode. In-app updates need a rooted TV with Homebrew Channel. |
| **Windows** | Windows 10 or 11, 64-bit. Nothing to install: Spool runs from its folder. |
| **Server** | A [Jellyfin](https://jellyfin.org) server, version 10.8 or newer. |
| **Live TV (optional)** | An IPTV subscription with Xtream Codes details, or an M3U playlist and XMLTV guide address. |

---

## Installing

### LG TV

1. Download `org.spool.jellyfin_X.Y.Z_all.ipk` from the [latest release](https://github.com/telenice/spool/releases/latest).
2. Install it in one of these ways:
   - **Rooted TV with Homebrew Channel:** use [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop) to install the `.ipk`, or copy it to the TV and run
     `luna-send -n 1 luna://com.webos.appInstallService/dev/install '{"id":"org.spool.jellyfin","ipkUrl":"/path/to/file.ipk","subscribe":true}'`
   - **Developer Mode:** install the `.ipk` with webOS Dev Manager or `ares-install`. LG’s Developer Mode expires unless it’s renewed, and then the app stops opening.
3. Open **Spool** from the TV’s app list.

### Windows

1. Download `Spool-X.Y.Z-win-x64.zip` from the [latest release](https://github.com/telenice/spool/releases/latest).
2. Unzip it into a folder you can write to, such as `Documents\Spool`.
3. Run `Spool.exe`. Windows may warn that the app is from an unknown publisher: choose **More info › Run anyway**.

Your settings are kept in the `data` folder next to `Spool.exe`, so you can move or back up the whole folder.

### Checking a download

Each release lists the SHA-256 checksum of the TV package (`SHA256:`) and of the Windows zip (`WIN_SHA256:`). The in-app updater checks them for you.

---

## Getting started

1. Create a profile with a name and a picture.
2. Enter your Jellyfin server’s address (for example `http://192.168.1.20:8096`), then your username and password.
3. If you have IPTV, add it when Spool asks, or later in Settings › Accounts.

Everything else is in **Settings**: General (Home rows and updates), Playback (which versions to prefer), Player (languages, subtitles, skipping), Live TV and Accounts.

---

## Privacy

Spool has no accounts, analytics or tracking of its own. It talks only to:
- your Jellyfin server and IPTV provider;
- GitHub, to check for updates (this can be turned off);
- GitHub, for profile pictures from the avatar pack you choose;
- the services you turn on: OpenSubtitles (through the public Stremio add-on), introdb.app for skip markers, Trakt, SIMKL, MDBList, PublicMetaDB, TMDB, and YouTube for trailers.

Your passwords and sign-ins stay on your TV or PC.

---

## Help and feedback

Found a bug or have an idea? [Open an issue](https://github.com/telenice/spool/issues). Photos of the screen help. For playback problems, also include Settings › Diagnostics (turn on Settings › General › Show developer details to see it).

---

## Building from source

You need Node.js 20 and the webOS CLI (`npm install -g @webos-tools/cli`):

```sh
npm ci
npm run build
sh scripts/build.sh        # makes dist/org.spool.jellyfin_X.Y.Z_all.ipk
```

The Windows build is made on Windows. See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for the architecture, the test setup and the Windows build.

---

## License

Spool is free software under the [GNU General Public License v3.0](LICENSE). It includes third-party components under their own licenses (the Quicksand font, and `mpv` and Electron in the Windows build): see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Spool is an independent project. It isn’t affiliated with or endorsed by Jellyfin, LG Electronics, or any of the services it connects to. Jellyfin is a trademark of the Jellyfin project; webOS is a trademark of LG Electronics.
