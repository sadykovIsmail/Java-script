# Role Playing Game

## Overview

A browser-based RPG where the player navigates locations, fights monsters, collects gold, and attempts to defeat a dragon. The game tracks experience points, health, gold, and inventory. Choices are presented through three dynamically reassigned action buttons. A hidden easter egg mini-game is accessible from the win screen.

Live demo: [https://sadykovismail.github.io/Java-script/04-role-playing-game/](https://sadykovismail.github.io/Java-script/04-role-playing-game/)

## Features

- Multiple navigable locations: town square, store, cave, and fight arena
- Three monsters with escalating difficulty: slime, fanged beast, and dragon
- Four weapons with increasing power: stick, dagger, claw hammer, and sword
- Gold-based store where the player can buy health or upgrade weapons
- Combat system with random damage, dodge mechanics, and weapon breakage chance
- Win and lose states with a replay option
- Hidden easter egg number-guessing game on the win screen

## Concepts Practiced

- State management with module-level variables
- Arrays of objects to represent game data: locations, weapons, and monsters
- DOM manipulation: updating text content, toggling element visibility
- Event-driven programming: button click handlers reassigned dynamically
- `Math.random()` for damage calculation and random events
- Conditional logic for combat outcomes and game state transitions

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
04-role-playing-game/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const weapons = [
  { name: "stick", power: 5 },
  { name: "dagger", power: 30 },
  { name: "claw hammer", power: 50 },
  { name: "sword", power: 100 },
];

function attack() {
  const damage = Math.ceil(weapons[currentWeapon].power * Math.random());
  monsterHealth -= damage;
  if (monsterHealth <= 0) {
    defeatMonster();
  }
}
```

## How It Works

Each location is an object containing display text and arrays of button labels paired with handler functions. Navigating to a location calls `update(location)`, which reassigns all three button labels and click handlers simultaneously. Combat is resolved per click: the player deals random weapon-based damage and the monster deals level-based damage in return.

## Diagram

```mermaid
flowchart TD
    A[Town Square] --> B[Store]
    A --> C[Cave]
    A --> D[Fight Dragon]
    B --> E[Buy health or weapon]
    E --> A
    C --> F[Choose monster]
    F --> G{Combat round}
    G -- Player wins --> H[Gain XP and gold]
    G -- Player loses --> I[Game over]
    H --> A
    D --> G
    G -- Dragon defeated --> J[Win screen]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/04-role-playing-game
open index.html
```
