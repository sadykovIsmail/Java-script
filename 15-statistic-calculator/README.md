# Statistics Calculator

## Overview

A web app that computes six common statistical measures from a user-supplied list of numbers: mean, median, mode, range, variance, and standard deviation. Results update when the user submits the input.

Live demo: [https://sadykovismail.github.io/Java-script/15-statistic-calculator/](https://sadykovismail.github.io/Java-script/15-statistic-calculator/)

## Features

- Accepts a comma-separated list of numbers
- Calculates mean, median, mode, range, variance, and standard deviation
- Displays all six results simultaneously
- Input validation warns if the field is empty

## Concepts Practiced

- `Array.reduce()` for summation and frequency counting
- `Array.toSorted()` or `Array.sort()` with a comparator for ascending order
- Object as a frequency map to count occurrences for mode
- `Set` to identify unique values
- Mathematical operations: square root (`Math.sqrt`), exponentiation (`**`)
- `Array.filter()` and `Array.map()` for data transformation

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
15-statistic-calculator/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function getMean(array) {
  return array.reduce((sum, val) => sum + val, 0) / array.length;
}

function getMedian(array) {
  const sorted = [...array].sort((a, b) => a - b);
  const mid = Math.floor(sorted.length / 2);
  return sorted.length % 2 !== 0
    ? sorted[mid]
    : (sorted[mid - 1] + sorted[mid]) / 2;
}

function getMode(array) {
  const freq = {};
  array.forEach((n) => (freq[n] = (freq[n] || 0) + 1));
  const max = Math.max(...Object.values(freq));
  return Object.keys(freq).filter((k) => freq[k] === max).join(", ");
}
```

## How It Works

The input string is split and parsed into a numeric array. Each statistical function receives the array and returns its result. Variance is computed as the mean of squared differences from the mean; standard deviation is its square root. All results are displayed in the DOM simultaneously after calculation.

## Diagram

```mermaid
flowchart TD
    A[User enters numbers and submits] --> B[Parse input string to numeric array]
    B --> C[getMean: sum divided by count]
    B --> D[getMedian: sort and find middle value]
    B --> E[getMode: frequency count, find max]
    B --> F[getRange: max minus min]
    B --> G[getVariance: mean of squared differences]
    G --> H[getStdDev: square root of variance]
    C --> I[Display all results in DOM]
    D --> I
    E --> I
    F --> I
    H --> I
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/15-statistic-calculator
open index.html
```
