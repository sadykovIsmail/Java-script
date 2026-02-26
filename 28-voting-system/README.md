# Voting System

## Overview

A browser-based poll voting app that uses `Map` and `Set` data structures to track votes and prevent duplicate voting. Each poll option is stored in a `Map` with a `Set` of voter identifiers as its value. A voter can only cast one vote per option.

Live demo: [https://sadykovismail.github.io/Java-script/28-voting-system/](https://sadykovismail.github.io/Java-script/28-voting-system/)

## Features

- Add poll options dynamically
- Cast a vote for any option
- Duplicate votes from the same voter are silently prevented using a `Set`
- Live vote count display updated after each vote
- Reset the poll to start fresh

## Concepts Practiced

- `Map` to store options with their associated voter sets
- `Set` to prevent duplicate voter entries per option
- `Set.has()` to check for existing votes before recording
- `Map.forEach` for iterating options to render results
- DOM manipulation to render options and vote counts
- `prompt` for collecting voter identifier input

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
28-voting-system/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const poll = new Map();

function addOption(option) {
  poll.set(option, new Set());
}

function vote(option, voterId) {
  if (!poll.has(option)) return;
  const voters = poll.get(option);
  if (voters.has(voterId)) {
    alert("You have already voted for this option.");
    return;
  }
  voters.add(voterId);
  updateResultsOnPage();
}
```

## How It Works

Each option in the `Map` maps to a `Set` of voter IDs who have voted for it. When a voter casts a vote, `Set.has()` checks whether their ID is already recorded. If not, `Set.add()` registers the vote. The vote count for any option is simply the `size` property of its `Set`.

## Diagram

```mermaid
flowchart TD
    A[Admin adds poll option] --> B[Map.set: option maps to empty Set]
    B --> C[Voter selects option and submits ID]
    C --> D[Poll.get: retrieve voters Set for option]
    D --> E{Set.has voterId?}
    E -- Yes --> F[Alert: already voted]
    E -- No --> G[Set.add voterId]
    G --> H[Update vote counts in DOM]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/28-voting-system
open index.html
```
