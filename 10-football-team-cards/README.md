# Football Team Cards

## Overview

A web app that renders player cards for the Argentina 1986 FIFA World Cup squad from a structured JavaScript object. A dropdown filter allows the user to view all players or filter by position: forward, midfielder, or defender. The active player data is rendered dynamically into the DOM on each filter selection.

Live demo: [https://sadykovismail.github.io/Java-script/10-football-team-cards/](https://sadykovismail.github.io/Java-script/10-football-team-cards/)

## Features

- Displays team metadata: team name, sport, World Cup year, and head coach
- Renders a card for each player showing name, position, number, and nickname
- Filter players by position using a dropdown: All Players, Forward, Midfielder, Defender
- Cards regenerate instantly when the filter changes
- Data is stored in a single structured object, making it easy to modify

## Concepts Practiced

- Objects and nested objects as a data source
- Array destructuring to extract the `players` array from the data object
- `Array.filter()` to subset data based on the selected position
- `Array.map()` and `Array.join()` to generate HTML strings from data
- `innerHTML` to render dynamically generated HTML into the DOM
- `addEventListener` with the `change` event on a `<select>` element

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
10-football-team-cards/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const { team, sport, year, headCoach, players } = myFavoriteFootballTeam;

function filterPlayers(position) {
  const filtered =
    position === "all"
      ? players
      : players.filter((p) => p.position === position);

  playerCards.innerHTML = filtered
    .map(
      ({ name, position, number, nickname }) => `
      <div class="player-card">
        <h2>${name} #${number}</h2>
        <p>Position: ${position}</p>
        <p>Nickname: ${nickname ?? "N/A"}</p>
      </div>`
    )
    .join("");
}
```

## How It Works

The team data is stored in a single object with a `players` array. On page load, all players are rendered. When the dropdown changes, the selected value is passed to `filterPlayers`, which either returns the full array or filters it by position. The resulting array is mapped to HTML card strings, joined into one string, and assigned to `playerCards.innerHTML`.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Destructure team data object]
    B --> C[Render all player cards to DOM]
    C --> D[User selects position filter]
    D --> E{Filter value?}
    E -- all --> F[Use full players array]
    E -- position --> G[Array.filter by position]
    F --> H[Map array to HTML card strings]
    G --> H
    H --> I[Join and assign to innerHTML]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/10-football-team-cards
open index.html
```
