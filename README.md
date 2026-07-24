# Nocturne

A dark, single-file music player that streams **real tracks from YouTube**.

No build step, no dependencies, no server. One HTML file — open it and it works.

![Nocturne](https://img.shields.io/badge/dependencies-none-ff5c39) ![Nocturne](https://img.shields.io/badge/build-not%20required-ff5c39)

---

## What it does

- **Plays real music.** Paste any YouTube link and it streams the actual track through YouTube's official IFrame player.
- **Search YouTube in-app** — optional, needs a free API key (see below).
- **Artwork everywhere.** Real thumbnails as track icons, with a YouTube source badge.
- **Ambient theming.** The background wash samples the dominant colour of the current artwork and shifts with each track.
- **Full transport** — play/pause, next/previous, shuffle, repeat (off / all / one), scrubbable progress, volume, mute.
- **Library, queue, and likes**, all persisted to `localStorage`.
- Responsive down to mobile; respects `prefers-reduced-motion`.

## Getting started

Open `index.html` in any modern browser. That's it.

Click **+ Add from YouTube**, paste a link like `https://youtu.be/…`, and hit **Add & play**.

## Enabling search

The paste-a-link flow needs no setup. To search YouTube from inside the app:

1. Open the [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) in the Google Cloud console.
2. Enable the API, then create an **API key**.
3. In Nocturne, click **Add a free YouTube API key** and paste it.

The key is stored in your browser's `localStorage` and is never transmitted anywhere except to Google's API.

## Keyboard

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> | Play / pause |
| <kbd>Shift</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | Previous / next |
| <kbd>L</kbd> | Like current track |
| <kbd>S</kbd> | Shuffle |
| <kbd>R</kbd> | Cycle repeat |
| <kbd>M</kbd> | Mute |
| <kbd>/</kbd> | Focus search |

## On licensing

Nocturne **embeds** YouTube's own player. It does not download, rip, extract, proxy, or re-host audio. Playback happens inside YouTube's iframe, so views and ad revenue reach the original uploader exactly as they would on youtube.com.

If you want a player that pulls audio out of YouTube, this isn't it — that violates the [YouTube Terms of Service](https://www.youtube.com/t/terms) and, usually, copyright.

For freely licensed music, [ccMixter](http://ccmixter.org/) and the [Free Music Archive](https://freemusicarchive.org/) host remixes released under Creative Commons.

## Design notes

Committed dark theme — a music player is a single-world design, so there's no light variant by choice, not omission.

- **Neutrals** carry a faint indigo bias (`#08080d` → `#20202c`) so they read as chosen rather than default grey.
- **One accent**, a warm coral `#ff5c39`, deliberately not the green you're expecting.
- **Ambient layer** is the only place colour runs free — it's derived per-track from the artwork.

## Tech

Vanilla HTML, CSS, and JavaScript. The only external pieces are the YouTube IFrame API, YouTube's thumbnail CDN, [noembed](https://noembed.com/) for titles when a track is added, and — if you opt in — the YouTube Data API.

## Licence

[MIT](LICENSE)
