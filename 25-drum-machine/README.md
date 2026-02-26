# Drum Machine

## Overview

A browser-based drum pad instrument where each pad plays an audio sample when clicked or when its mapped keyboard key is pressed. The currently playing pad's name appears in a display area, and the audio resets to the beginning on each trigger to allow rapid repeated hits.

Live demo: [https://sadykovismail.github.io/Java-script/25-drum-machine/](https://sadykovismail.github.io/Java-script/25-drum-machine/)

## Features

- Nine drum pads, each mapped to a keyboard key and an audio sample
- Play any pad by clicking it or pressing its mapped key
- Display shows the name of the most recently triggered pad
- Audio resets `currentTime` to zero before each play for instant retriggering
- Responsive layout for use on desktop and mobile

## Concepts Practiced

- HTML Audio API: `audio.currentTime`, `audio.play()`
- `click` event listeners on multiple pad elements
- `keydown` event listener on `window` for keyboard input
- `querySelectorAll` to select all pad elements
- `toUpperCase` to normalise keyboard event key values
- DOM text content updates for real-time display feedback

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
25-drum-machine/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const pads = document.querySelectorAll(".drum-pad");

pads.forEach((pad) => {
  pad.addEventListener("click", () => {
    const audio = pad.querySelector("audio");
    audio.currentTime = 0;
    audio.play();
    display.textContent = pad.id;
  });
});

window.addEventListener("keydown", (e) => {
  const pad = document.getElementById(e.key.toUpperCase());
  if (pad) {
    pad.querySelector("audio").currentTime = 0;
    pad.querySelector("audio").play();
    display.textContent = pad.id;
  }
});
```

## How It Works

Each drum pad element contains an `<audio>` tag as a child. Click listeners find the audio element within the clicked pad and play it. The keydown listener maps the pressed key to a pad element by matching the key character to the element's `id` using `toUpperCase`. Both paths reset `currentTime` to allow rapid repeated triggering.

## Diagram

```mermaid
flowchart TD
    A[User clicks pad or presses key] --> B{Input type?}
    B -- Click --> C[Find audio element inside clicked pad]
    B -- Keydown --> D[Look up pad element by key.toUpperCase]
    D --> C
    C --> E[Set audio.currentTime to 0]
    E --> F[Call audio.play]
    F --> G[Update display with pad name]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/25-drum-machine
open index.html
```
