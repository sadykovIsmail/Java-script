# Sorting Visualizer

## Overview

An interactive web app that visualises the bubble sort algorithm step by step on a randomly generated array of five numbers. The elements being compared at each step are highlighted with a dashed red border, and `setTimeout` creates a delay between steps to make the process visible.

Live demo: [https://sadykovismail.github.io/Java-script/35-sorting-visualizer/](https://sadykovismail.github.io/Java-script/35-sorting-visualizer/)

## Features

- Generates a random array of five integers on page load
- Runs bubble sort with a visual step-by-step animation
- Highlights the two currently compared elements at each step
- Configurable animation delay between comparison steps
- Generate a new random array and restart at any time

## Concepts Practiced

- Bubble sort algorithm: nested loops with adjacent comparisons and swaps
- `Math.random()` and `Math.floor()` for random number generation
- `setTimeout` for creating timed delays between animation steps
- DOM element creation and styling for rendering array bars
- CSS class manipulation for highlighting compared elements
- Array destructuring for swap syntax

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
35-sorting-visualizer/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function generateArray() {
  return Array.from({ length: 5 }, () => Math.floor(Math.random() * 100) + 1);
}

function bubbleSort(arr, container) {
  let delay = 0;
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - 1 - i; j++) {
      setTimeout(() => {
        highlightCurrentEls(container, j, j + 1);
        if (arr[j] > arr[j + 1]) {
          [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
          fillArrContainer(container, arr);
        }
      }, delay);
      delay += 300;
    }
  }
}
```

## How It Works

Each comparison step is scheduled with `setTimeout` at increasing delays, creating the appearance of animation. `highlightCurrentEls` adds a dashed border to the two elements at positions `j` and `j+1`. If they are out of order, a destructuring swap reorders them and `fillArrContainer` re-renders the entire array to reflect the new order.

## Diagram

```mermaid
flowchart TD
    A[Generate random array] --> B[Render array as span elements]
    B --> C[Outer loop: i from 0 to length]
    C --> D[Inner loop: j from 0 to length minus 1 minus i]
    D --> E[setTimeout: highlight elements at j and j+1]
    E --> F{arr at j greater than arr at j+1?}
    F -- Yes --> G[Swap elements, re-render array]
    F -- No --> H[Move to next comparison]
    G --> H
    H --> D
    D --> I[Sorting complete]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/35-sorting-visualizer
open index.html
```
