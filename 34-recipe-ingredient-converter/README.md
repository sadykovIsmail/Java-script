# Recipe Ingredient Converter

## Overview

A web app that converts recipe ingredient quantities between units (cups, grams, ounces, teaspoons) and adjusts the amounts for different serving sizes. The conversion logic uses curried higher-order functions to cleanly compose unit and serving transformations.

Live demo: [https://sadykovismail.github.io/Java-script/34-recipe-ingredient-converter/](https://sadykovismail.github.io/Java-script/34-recipe-ingredient-converter/)

## Features

- Convert ingredient quantities between cups, grams, ounces, and teaspoons
- Adjust converted quantities for a target serving count
- Results formatted to two decimal places
- Curried functions enable reusable, composable conversion logic
- Form-based UI with instant result display

## Concepts Practiced

- Currying: functions that return functions for partial application
- Object lookup tables for unit conversion rates
- `Array.forEach` for processing multiple ingredient entries
- `Number.toFixed()` for fixed-decimal output
- Form submission handling with `preventDefault`
- Higher-order functions as a functional programming pattern

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
34-recipe-ingredient-converter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const conversionRates = {
  cup: { gram: 240, ounce: 8.45, teaspoon: 48 },
  gram: { cup: 1 / 240, ounce: 0.035, teaspoon: 0.2 },
};

const convertQuantity = (fromUnit) => (toUnit) => (quantity) =>
  quantity * (conversionRates[fromUnit]?.[toUnit] ?? 1);

const adjustForServings = (baseQuantity) => (newServings) =>
  (baseQuantity / baseServings) * newServings;
```

## How It Works

`convertQuantity` is a curried function: calling it with the source unit returns a function expecting the target unit, which in turn returns a function expecting the quantity. This allows creating reusable converters such as `const cupToGram = convertQuantity("cup")("gram")`. Serving adjustment follows the same pattern, scaling the base quantity proportionally.

## Diagram

```mermaid
flowchart TD
    A[User enters quantity, from unit, to unit, servings] --> B[convertQuantity from to quantity]
    B --> C[Look up conversion rate in table]
    C --> D[Multiply quantity by rate]
    D --> E[adjustForServings: scale by new serving count]
    E --> F[toFixed 2 for display]
    F --> G[Render result in DOM]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/34-recipe-ingredient-converter
open index.html
```
