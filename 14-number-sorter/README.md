# Number Sorter

## Overview

A web app that demonstrates three classic sorting algorithms: bubble sort, selection sort, and insertion sort. The user selects an algorithm from a dropdown, and the app sorts a set of values displayed in the UI, updating the output in place.

Live demo: [https://sadykovismail.github.io/Java-script/14-number-sorter/](https://sadykovismail.github.io/Java-script/14-number-sorter/)

## Features

- Choose from bubble sort, selection sort, or insertion sort
- Applies the selected algorithm to a fixed set of values rendered in the DOM
- Updates the UI with the sorted result after each run
- No external libraries required

## Concepts Practiced

- Bubble sort: nested loops comparing adjacent elements and swapping
- Selection sort: finding the minimum element and moving it to the front
- Insertion sort: building a sorted portion one element at a time
- DOM manipulation: reading values from elements and writing sorted values back
- Array destructuring for clean swap syntax

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
14-number-sorter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function bubbleSort(array) {
  for (let i = 0; i < array.length; i++) {
    for (let j = 0; j < array.length - 1 - i; j++) {
      if (array[j] > array[j + 1]) {
        [array[j], array[j + 1]] = [array[j + 1], array[j]];
      }
    }
  }
  return array;
}

function selectionSort(array) {
  for (let i = 0; i < array.length; i++) {
    let minIndex = i;
    for (let j = i + 1; j < array.length; j++) {
      if (array[j] < array[minIndex]) minIndex = j;
    }
    [array[i], array[minIndex]] = [array[minIndex], array[i]];
  }
  return array;
}
```

## How It Works

Each algorithm receives a copy of the value array and returns it sorted. The `updateUI` function reads the sorted values back and sets the text content of each displayed element. All three algorithms are O(n²) in the worst case, which makes this a useful comparison of different approaches to the same complexity class.

## Diagram

```mermaid
flowchart TD
    A[User selects algorithm and clicks Sort] --> B[Read values from DOM elements]
    B --> C{Algorithm selected?}
    C -- Bubble Sort --> D[Compare adjacent pairs, swap if out of order]
    C -- Selection Sort --> E[Find minimum, swap to front of unsorted portion]
    C -- Insertion Sort --> F[Insert each element into correct position in sorted portion]
    D --> G[updateUI: write sorted values back to DOM]
    E --> G
    F --> G
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/14-number-sorter
open index.html
```
