# Smart TV Channels (plugin.video.smartchannels)

An unofficial Kodi video add-on that turns your own library into broadcast-style TV channels. Pick the shows, movies, music or folders for a channel and Smart TV Channels plays them back to back, keeps a rolling queue, remembers where you stopped, and can show "Coming Up Next" and a channel logo while you watch.

Requires Kodi 21 (Omega) or newer. Python 3.

**Status:** version 3.1.187, an early release for testing and feedback. The author uses it every day on several devices sharing one library, but it has not yet been used by other people, so expect rough edges. Please report what you find (see "Reporting problems").

## What it does

- **Channel types:** TV (round robin or random across shows), Serial (each show plays through before the next), Movie, Folder, Audio, Party Mode, and Combo Block (a building block used inside other channels).
- **Rolling queue:** every time an item finishes it is replaced at the end of the queue, so a channel never runs dry.
- **Resume:** stop a channel and pick it up where it left off.
- **Interleave:** weave movies, cartoons, bumpers or other channels into a TV, Movie or Folder channel every N items.
- **Filters and exclusions:** genre, year, rating, studio, MPAA, watched status; exclude single episodes, seasons or movies.
- **Carousel:** a channel that keeps advancing while you are not watching, like a real channel.
- **Schedules:** drop special programming into a channel at a set day and time.
- **Auto-Create:** build many channels at once, grouped by decade, genre or studio.
- **Side panel:** a two-part channel browser with the next items of the highlighted channel, or a plain Kodi list if you prefer.
- **Overlays:** Coming Up Next and a channel logo, with corner, size and timing settings.
- **Several devices:** point every device at one shared folder so they use the same channels and queues.
- **Backup and restore** of all add-on data.

## Requirements

- Kodi 21 (Omega) or newer.
- A Kodi video library with your TV shows and movies scanned in (for music channels, a Kodi music library; Folder and Party channels use any folder Kodi can reach).
- Optional: a network share and a shared Kodi database if you want several devices to use the same channels.

## Installation

1. Download the add-on zip, `plugin.video.smartchannels-<version>.zip`, from the [Releases page](https://github.com/mwkurt/plugin.video.smartchannels/releases).
2. Make the zip reachable by Kodi (on the device, or on a network share added as a source).
3. In Kodi go to Settings > Add-ons > Install from zip file and choose the zip. If Kodi asks you to allow unknown sources, that setting is under Settings > System > Add-ons.
4. Open Add-ons > Video add-ons > Smart TV Channels.

This add-on is not in the official Kodi repository, so Kodi will not update it by itself; install the newer zip over the old one to update. Your channels and settings are kept.

## Quick start

1. Open the add-on's settings and choose **Create New Channel**. Name it, pick a type and follow the prompts.
2. Choose **Open Smart Channels**. Select the channel and press Enter (side panel) or open its context menu and choose **Play Channel**.
3. Optional: switch on **Settings > Advanced > Use Side Panel** for the two-part channel browser.

The first time any part of the add-on is used it reads your Kodi library and shows a progress window. Wait for it to finish.

## Documentation

- [USER_MANUAL.md](USER_MANUAL.md): the full user manual.
- [CHANGELOG.md](CHANGELOG.md): what changed in each version.

## Data and privacy

Channel definitions, queues and play state are stored as JSON files in the add-on data folder, or in the shared folder you choose under Settings > Network. Nothing is sent over the internet.

## Reporting problems

Open an issue at <https://github.com/mwkurt/plugin.video.smartchannels/issues>. Say what you did, what you expected and what happened, and attach `kodi.log`. Set **Settings > Advanced > Log level** to Info (the default) before you reproduce the problem. Lines from this add-on start with `[plugin.video.smartchannels]`.

## License

GPL-2.0-only. See [LICENSE.txt](LICENSE.txt). This is an independent project and is not affiliated with or endorsed by Team Kodi.

