# Pavley Audio Player

[![Quality](https://img.shields.io/github/actions/workflow/status/pavley-mousa/codealpha_tasks_Music_Player/quality.yml?branch=main&label=quality)](https://github.com/pavley-mousa/codealpha_tasks_Music_Player/actions/workflows/quality.yml)
![HTML5](https://img.shields.io/badge/HTML5-audio%20UI-orange?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=111827)

A browser-based music player with editable playlists, track management, customizable branding, and support for SoundCloud widgets and direct audio URLs.

## Live Demo

**[Open the live music player](https://codealphatasksmusicplayer.vercel.app/)**

The production site is automatically updated from the `main` branch.

## Features

- **Playlist management:** Create, rename, edit, and delete playlists.
- **Track management:** Add and remove tracks, update metadata, and customize artwork.
- **Multiple playback sources:**
  - SoundCloud tracks through the official SoundCloud Widget.
  - Direct audio file URLs such as MP3, M4A, OGG, and WAV when the source permits browser playback.
- **Playback controls:** Play/pause, previous/next, shuffle, repeat, progress, volume, and mute.
- **Favorites:** Mark the current track as a favorite.
- **Customization:** Edit the app name, subtitle, logo, accent color, footer, and hero content.
- **Language and themes:** English/Arabic interface with dark, light, and system appearance options.
- **Browser persistence:** Playlists and settings are stored in `localStorage`.

## Technology Stack

- HTML5 Audio
- CSS3
- Vanilla JavaScript
- SoundCloud Widget API
- Font Awesome
- Google Fonts
- Browser `localStorage`

## Run Locally

The project is static and does not require a package installation.

```bash
git clone https://github.com/pavley-mousa/codealpha_tasks_Music_Player.git
cd codealpha_tasks_Music_Player
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

A local server is recommended for consistent browser behavior. An active internet connection is required for external fonts, icons, and SoundCloud playback.

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Play / Pause |
| `Arrow Right` | Next track |
| `Arrow Left` | Previous track |
| `M` | Mute / Unmute |

## Audio Source Notes

- Direct audio URLs must point to playable audio files. Playback also depends on the source server's browser access and streaming configuration.
- SoundCloud playback is embedded through its official widget.
- A YouTube page URL is not converted into a standalone audio file by this application.

## Data and Limitations

- Playlist and settings changes are saved in the current browser using `localStorage`.
- Data is not synchronized between browsers or devices.
- This is a frontend application; it does not include a user account system or remote database.

## Validation

GitHub Actions checks the JavaScript file for syntax errors on pushes and pull requests targeting `main`.

---

**Author:** [Pavley Mousa](https://github.com/pavley-mousa)
