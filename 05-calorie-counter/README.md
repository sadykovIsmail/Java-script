# Calorie Counter

## Overview

A daily calorie tracking web app that lets users set a calorie budget and log food and exercise entries across five categories: breakfast, lunch, dinner, snacks, and exercise. The app calculates remaining or surplus calories and flags invalid input values using regular expressions.

Live demo: [https://sadykovismail.github.io/Java-script/05-calorie-counter/](https://sadykovismail.github.io/Java-script/05-calorie-counter/)

## Features

- Set a daily calorie budget
- Add multiple named entries to any meal category or the exercise category
- Calculate total consumed and burned calories against the budget
- Display a surplus or deficit result with colour-coded feedback
- Detect and reject invalid input values such as scientific notation
- Clear all entries and reset the form with one click

## Concepts Practiced

- DOM manipulation: inserting labelled input fields dynamically with `insertAdjacentHTML`
- Form submission handling with `preventDefault`
- Regular expressions for input cleaning and validation
- `querySelectorAll` with dynamic selectors to collect inputs per category
- Accumulating values from a NodeList with a helper function
- Conditional class toggling for visual feedback

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
05-calorie-counter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function cleanInputString(str) {
  return str.replace(/[+-\s]/g, "");
}

function isInvalidInput(str) {
  return str.match(/\d+e\d+/i);
}

function addEntry() {
  const container = document.querySelector(
    `#${entryDropdown.value} .input-container`
  );
  const entryNumber =
    container.querySelectorAll('input[type="text"]').length + 1;
  container.insertAdjacentHTML(
    "beforeend",
    `<label>Entry ${entryNumber} Calories</label>
     <input type="number" min="0" placeholder="Calories" />`
  );
}
```

## How It Works

On form submission, the app collects all calorie inputs grouped by category. Each value is cleaned to strip whitespace and sign characters, then validated to reject scientific notation. Valid values are summed per category, exercise calories are subtracted from consumed totals, and the result is compared to the budget to determine a surplus or deficit.

## Diagram

```mermaid
flowchart TD
    A[User sets calorie budget] --> B[User adds entries per category]
    B --> C[User clicks Calculate]
    C --> D[Collect all number inputs by category]
    D --> E[Clean and validate each input]
    E --> F{Invalid input?}
    F -- Yes --> G[Show error and stop]
    F -- No --> H[Sum consumed calories]
    H --> I[Subtract exercise calories]
    I --> J[Compare total to budget]
    J --> K[Display surplus or deficit]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/05-calorie-counter
open index.html
```
