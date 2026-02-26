# Rock Paper Scissors

## Overview

A browser-based implementation of the classic hand game where the player competes against the computer. The computer generates a random choice each round, and the game tracks cumulative wins, losses, and draws across sessions.

Live demo: [https://sadykovismail.github.io/Java-script/06-rock-paper-scissors-game/](https://sadykovismail.github.io/Java-script/06-rock-paper-scissors-game/)

## Features

- Three choice buttons: Rock, Paper, and Scissors
- Computer opponent that generates a random selection each round
- Result message displayed after every round: win, lose, or draw
- Score tracker for wins, losses, and draws
- Reset button to clear scores and start a new game

## Concepts Practiced

- `Math.random()` and `Math.floor()` for random computer choice
- Conditional logic to determine the round winner
- DOM manipulation to update the result message and score display
- Event listeners on multiple buttons
- Module-level variables for game state (score counters)

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
06-rock-paper-scissors-game/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const choices = ["Rock", "Paper", "Scissors"];

function getComputerChoice() {
  return choices[Math.floor(Math.random() * choices.length)];
}

function determineWinner(player, computer) {
  if (player === computer) return "Draw";
  if (
    (player === "Rock" && computer === "Scissors") ||
    (player === "Paper" && computer === "Rock") ||
    (player === "Scissors" && computer === "Paper")
  ) {
    return "Win";
  }
  return "Lose";
}
```

## How It Works

When the player clicks a choice button, the computer's random selection is generated. The `determineWinner` function compares both choices using a set of winning conditions. The result updates the DOM message and increments the appropriate score counter.

## Diagram

```mermaid
flowchart TD
    A[Player clicks Rock, Paper, or Scissors] --> B[Generate computer choice with Math.random]
    B --> C[Compare player and computer choices]
    C --> D{Result?}
    D -- Win --> E[Increment win counter]
    D -- Lose --> F[Increment loss counter]
    D -- Draw --> G[Increment draw counter]
    E --> H[Update result message and score display]
    F --> H
    G --> H
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/06-rock-paper-scissors-game
open index.html
```
