# Music Player

## Overview

A browser-based audio player with a playlist, playback controls, and a progress bar. The player uses the HTML Audio API to handle playback and exposes controls for play, pause, next, previous, and shuffle. The current song title and artist update dynamically as tracks change.

Live demo: [https://sadykovismail.github.io/Java-script/07-music-player-app/](https://sadykovismail.github.io/Java-script/07-music-player-app/)

## Features

- Play and pause the current track
- Skip to the next or previous song
- Shuffle the playlist order
- Display the current song title and artist
- Clickable playlist to jump to any track
- Progress bar showing current playback position
- Displays current time and total track duration

## Concepts Practiced

- HTML Audio API: `play()`, `pause()`, `currentTime`, `duration`
- Event listeners: `click`, `timeupdate`, `ended`
- DOM manipulation: updating text, styling active list items
- Array methods: `splice`, `sort` with `Math.random` for shuffle
- Template literals for dynamic HTML generation

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
07-music-player-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const audio = new Audio();

function playTrack(index) {
  const track = songs[index];
  audio.src = track.src;
  songTitle.textContent = track.title;
  songArtist.textContent = track.artist;
  audio.play();
}

audio.addEventListener("ended", () => {
  currentSongIndex = (currentSongIndex + 1) % songs.length;
  playTrack(currentSongIndex);
});
```

## How It Works

Songs are stored as an array of objects containing a source path, title, and artist. When a track is selected (by clicking the list or using controls), `playTrack` updates the audio source and metadata display, then calls `audio.play()`. A `timeupdate` event listener keeps the progress bar in sync with the current playback position.

## Diagram

```mermaid
flowchart TD
    A[User clicks play or selects track] --> B[Set audio.src to track file]
    B --> C[Update title and artist display]
    C --> D[Call audio.play]
    D --> E[timeupdate event fires repeatedly]
    E --> F[Update progress bar and time display]
    D --> G[ended event fires]
    G --> H[Advance to next track]
    H --> B
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/07-music-player-app
open index.html
```
