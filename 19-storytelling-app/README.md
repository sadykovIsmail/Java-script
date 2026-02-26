# Storytelling App

## Overview

A simple interactive story viewer that displays different story text depending on which genre the user selects. Each genre has its own narrative stored in a JavaScript object, and the selected story is rendered to the page with a colour-coded border for visual distinction.

Live demo: [https://sadykovismail.github.io/Java-script/19-storytelling-app/](https://sadykovismail.github.io/Java-script/19-storytelling-app/)

## Features

- Three genre buttons: scary, funny, and adventure
- Each genre maps to a unique story text stored in an object
- Selected story displayed in the content area with a matching border colour
- Clean, minimal interface with no external dependencies

## Concepts Practiced

- Object literals as a data store for keyed content
- Accessing object properties dynamically using bracket notation
- Template literals for multi-line story text
- DOM element styling: updating `borderColor` via `element.style`
- `hasOwnProperty` check to guard against missing keys
- Arrow function event listeners

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
19-storytelling-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const stories = {
  scary: "It was a dark and stormy night...",
  funny: "Three developers walk into a bar...",
  adventure: "The map showed a path no one had taken before...",
};

function displayStory(genre) {
  if (stories.hasOwnProperty(genre)) {
    storyContainer.textContent = stories[genre];
    storyContainer.style.borderColor = genreColors[genre];
  }
}

buttons.forEach((btn) =>
  btn.addEventListener("click", () => displayStory(btn.dataset.genre))
);
```

## How It Works

Each button carries a `data-genre` attribute matching a key in the `stories` object. When clicked, `displayStory` retrieves the corresponding story text using bracket notation and updates both the text content and border colour of the display container.

## Diagram

```mermaid
flowchart TD
    A[User clicks a genre button] --> B[Read data-genre attribute from button]
    B --> C[Look up story text in stories object]
    C --> D{Key exists?}
    D -- Yes --> E[Set storyContainer.textContent]
    D -- No --> F[Do nothing]
    E --> G[Set border colour for selected genre]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/19-storytelling-app
open index.html
```
