# Pyramid Generator

## Overview

A console-based JavaScript script that generates a text pyramid using a configurable character, row count, and orientation. The pyramid can be rendered in normal or inverted order. This project focuses on loop logic, string manipulation, and building structured output programmatically.

## Features

- Generates a pyramid of configurable height
- Supports normal and inverted orientation via a boolean flag
- Produces correctly padded, centered rows using a helper function
- Outputs the complete pyramid as a formatted string to the console

## Concepts Practiced

- `for` loops and iteration
- String methods: `repeat` and template literals
- Functions with parameters and return values
- Array methods: `push` and `unshift`
- Conditional logic to control output direction
- Building and joining multi-line strings

## Tech Stack

- JavaScript (Node.js or browser console)

## Project Structure

```
02-pyramid-generator/
├── SecondProject.js
├── index.html
└── README.md
```

## Example Code

```js
const character = "#";
const count = 8;
let inverted = true;

function padRow(rowNumber, rowCount) {
  return (
    " ".repeat(rowCount - rowNumber) +
    character.repeat(2 * rowNumber - 1) +
    " ".repeat(rowCount - rowNumber)
  );
}

const rows = [];
for (let i = 1; i <= count; i++) {
  if (inverted) {
    rows.unshift(padRow(i, count));
  } else {
    rows.push(padRow(i, count));
  }
}

console.log(rows.join("\n"));
```

## How It Works

The `padRow` function calculates the number of leading spaces and characters needed for each row. The loop builds an array of rows, using `push` for a standard pyramid or `unshift` to prepend rows and produce an inverted result. The array is then joined with newline characters and logged to the console.

## Diagram

```mermaid
flowchart TD
    A[Set character, height, orientation] --> B[Loop from row 1 to count]
    B --> C[padRow: calculate spaces and characters]
    C --> D{inverted?}
    D -- Yes --> E[unshift row to front of array]
    D -- No --> F[push row to end of array]
    E --> G[Join rows with newline]
    F --> G
    G --> H[console.log output]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
# Run with Node.js
node 02-pyramid-generator/SecondProject.js
```

Or open `index.html` in a browser and check the browser console.
