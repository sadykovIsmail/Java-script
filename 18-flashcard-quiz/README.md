# Flashcard Quiz

## Overview

An interactive flashcard study app that shuffles a deck of question-and-answer cards using the Fisher-Yates algorithm, presents them one at a time, tracks correct answers, and displays a final score. Card data and progress are persisted in `localStorage`.

Live demo: [https://sadykovismail.github.io/Java-script/18-flashcard-quiz/](https://sadykovismail.github.io/Java-script/18-flashcard-quiz/)

## Features

- Shuffles the card deck before each session using the Fisher-Yates algorithm
- Displays one card at a time with a reveal-answer button
- Tracks the number of correct answers during the session
- Shows a final score when the deck is exhausted
- Persists card data in `localStorage` across page refreshes

## Concepts Practiced

- Fisher-Yates shuffle algorithm for unbiased array randomisation
- `localStorage` for data persistence with `JSON.parse` and `JSON.stringify`
- Recursive or iterative card advancement logic
- DOM element creation and dynamic rendering
- Event listeners and callback functions
- Conditional rendering based on quiz state

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
18-flashcard-quiz/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function shuffleArray(array) {
  for (let i = array.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [array[i], array[j]] = [array[j], array[i]];
  }
  return array;
}

function callCard(index) {
  const card = shuffledCards[index];
  // Render card question, bind reveal and next buttons
}
```

## How It Works

On quiz start, the cards array is shuffled in place using Fisher-Yates, ensuring each permutation is equally likely. `callCard` renders the current card's question and attaches click handlers to reveal the answer and advance to the next card. A counter tracks correct responses, and when all cards have been shown, the final score is displayed.

## Diagram

```mermaid
flowchart TD
    A[User starts quiz] --> B[Load cards from localStorage]
    B --> C[Fisher-Yates shuffle cards array]
    C --> D[Render first card question]
    D --> E[User clicks Show Answer]
    E --> F[Reveal answer on card]
    F --> G[User marks Correct or Incorrect]
    G --> H{More cards?}
    H -- Yes --> I[Advance to next card]
    I --> D
    H -- No --> J[Display final score]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/18-flashcard-quiz
open index.html
```
