# RPG Creature Search App

## Overview

A web app that fetches a list of RPG creatures from an external API and lets the user search for a specific creature by name or ID. Matching creature stats including HP, attack, defence, height, weight, and type are displayed in the UI.

Live demo: [https://sadykovismail.github.io/Java-script/40-rpg-creature-search-app/](https://sadykovismail.github.io/Java-script/40-rpg-creature-search-app/)

## Features

- Search for a creature by name (case-insensitive) or by ID number
- Fetches full creature detail from the API once a match is found
- Displays creature name, ID, weight, height, type, and stat values
- Clears the previous result before each new search
- Alerts the user if no creature is found for the given input

## Concepts Practiced

- `async/await` with multiple sequential Fetch API calls
- `Array.find()` with case-insensitive string comparison for search
- DOM element mapping with `querySelectorAll` and ID-based lookup
- Dynamic HTML generation for creature type badges
- `window.addEventListener("DOMContentLoaded")` for safe DOM access
- Error handling with `try/catch` and user alerts

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
40-rpg-creature-search-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
async function fetchData(url) {
  const response = await fetch(url);
  if (!response.ok) throw new Error("Fetch failed");
  return response.json();
}

async function onSearch() {
  const query = searchInput.value.trim().toLowerCase();
  const creatures = await fetchData(CREATURES_API_URL);
  const found = creatures.find(
    (c) => c.name.toLowerCase() === query || String(c.id) === query
  );
  if (!found) {
    alert("Creature not found");
    return;
  }
  const details = await fetchData(`${CREATURE_DETAIL_URL}/${found.id}`);
  displayCreature(details);
}
```

## How It Works

`onSearch` first fetches the full creature list, then uses `Array.find()` to locate the entry matching the user's query by name or ID. If found, a second fetch retrieves the full detail object for that creature. The display function maps over the stat elements and populates each with the corresponding value from the response.

## Diagram

```mermaid
flowchart TD
    A[User enters name or ID and clicks Search] --> B[Fetch full creature list from API]
    B --> C[Array.find: match by name or ID]
    C --> D{Match found?}
    D -- No --> E[Alert: Creature not found]
    D -- Yes --> F[Fetch creature detail by ID]
    F --> G[clearDisplay: reset all stat elements]
    G --> H[displayCreature: populate name, stats, types]
    H --> I[Render result in DOM]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/40-rpg-creature-search-app
open index.html
```
