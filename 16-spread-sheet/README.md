# Spreadsheet

## Overview

An interactive in-browser spreadsheet that supports cell references, ranges, and custom formula functions. Formulas are entered with an `=` prefix and evaluated recursively, allowing cells to reference other cells whose values are themselves computed.

Live demo: [https://sadykovismail.github.io/Java-script/16-spread-sheet/](https://sadykovismail.github.io/Java-script/16-spread-sheet/)

## Features

- Editable grid of labelled cells (columns A-J, rows 1-99)
- Formula evaluation triggered when a cell's value starts with `=`
- Support for cell references (e.g. `A1`), ranges (e.g. `A1:B3`), and functions
- Built-in spreadsheet functions: `sum`, `average`, `median`, `even`, `increment`, `someeven`, `everyeven`, `random`, `range`, `nodupes`
- Recursive formula evaluation resolves nested cell references

## Concepts Practiced

- Regular expressions for parsing cell references, ranges, and function calls
- Recursive function evaluation: `evalFormula` calls itself to resolve referenced cells
- Higher-order functions and closures for spreadsheet function definitions
- `Map` for grid cell storage
- String `replace` with callback functions for substitution
- `eval` for arithmetic expression evaluation on cleaned formula strings

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
16-spread-sheet/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const spreadsheetFunctions = {
  sum: (nums) => nums.reduce((acc, val) => acc + val, 0),
  average: (nums) => spreadsheetFunctions.sum(nums) / nums.length,
  median: (nums) => {
    const sorted = nums.sort((a, b) => a - b);
    const mid = Math.floor(sorted.length / 2);
    return sorted.length % 2 ? sorted[mid] : (sorted[mid - 1] + sorted[mid]) / 2;
  },
};

function evalFormula(x, cells) {
  // Expand ranges, resolve cell references, apply functions, evaluate arithmetic
}
```

## How It Works

When a cell value starts with `=`, `evalFormula` is called. The formula string is processed in multiple passes: ranges are expanded to comma-separated cell references, cell references are replaced with their computed values (recursively), and named functions are applied. The remaining arithmetic expression is evaluated to produce the final numeric result.

## Diagram

```mermaid
flowchart TD
    A[User types formula starting with =] --> B[evalFormula called]
    B --> C[Expand range references: A1:B2 -> A1,A2,B1,B2]
    C --> D[Replace cell references with computed values]
    D --> E{More cell references?}
    E -- Yes --> D
    E -- No --> F[Apply named functions: sum, average, etc.]
    F --> G[Evaluate remaining arithmetic expression]
    G --> H[Update cell display with result]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/16-spread-sheet
open index.html
```
