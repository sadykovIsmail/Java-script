# Decimal to Binary Converter

## Overview

A web app that converts a decimal integer to its binary representation. For the special input of `5`, the app plays an animated call stack visualisation to illustrate how recursion works step by step. For all other inputs, the binary result is displayed immediately.

Live demo: [https://sadykovismail.github.io/Java-script/12-decimal-to-binary-converter/](https://sadykovismail.github.io/Java-script/12-decimal-to-binary-converter/)

## Features

- Converts any non-negative integer to binary
- Input of `5` triggers an animated call stack breakdown showing each recursive step
- Input validation rejects empty or non-integer values
- Result displayed below the input field

## Concepts Practiced

- Recursion: base case and recursive case for binary conversion
- `setTimeout` for timed animation sequencing
- DOM manipulation: creating and inserting elements dynamically
- Input validation using `Number.isInteger`
- Event listeners on button click and Enter keypress

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
12-decimal-to-binary-converter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function decimalToBinary(input) {
  if (input === 0 || input === 1) {
    return String(input);
  }
  return decimalToBinary(Math.floor(input / 2)) + (input % 2);
}
```

## How It Works

The core function divides the number by 2 on each recursive call, collecting the remainder at each step. When the input reaches 0 or 1, the base case returns that value as a string. As the call stack unwinds, the remainders are concatenated from most significant to least significant bit.

For input `5`, the animated version uses `setTimeout` to visually display each call frame and its resolution before the final result appears.

## Diagram

```mermaid
flowchart TD
    A[User enters number and clicks Convert] --> B{Input is 0 or 1?}
    B -- Yes --> C[Return input as string - base case]
    B -- No --> D[Recurse: decimalToBinary of input divided by 2]
    D --> E[Append input modulo 2 to result]
    E --> B
    C --> F[Concatenate results as call stack unwinds]
    F --> G[Display binary string]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/12-decimal-to-binary-converter
open index.html
```
