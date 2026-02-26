# Cash Register

## Overview

A JavaScript program that simulates a cash register. Given an item price, the amount of cash tendered, and the current cash drawer contents, it calculates the exact change to return using a greedy algorithm that works from the largest denomination downward.

Live demo: [https://sadykovismail.github.io/Java-script/39-cash-register/](https://sadykovismail.github.io/Java-script/39-cash-register/)

## Features

- Calculates exact change using a greedy denomination algorithm
- Returns change from largest to smallest denomination
- Reports three possible outcomes:
  - `OPEN`: change returned with the breakdown
  - `CLOSED`: the drawer has exactly the right amount and is emptied
  - `INSUFFICIENT_FUNDS`: not enough change in the drawer
- Handles floating-point arithmetic issues with `toFixed`

## Concepts Practiced

- Greedy algorithm: iterate denominations from largest to smallest
- Arrays of denomination objects with name and unit value (in cents)
- `Array.reduce()` to sum the total cash in the drawer
- Floating-point precision management with `toFixed` and `parseFloat`
- Conditional logic for the three output states
- DOM manipulation to display the result

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
39-cash-register/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const denominations = [
  { name: "ONE HUNDRED", val: 10000 },
  { name: "TWENTY", val: 2000 },
  { name: "TEN", val: 1000 },
  { name: "FIVE", val: 500 },
  { name: "ONE", val: 100 },
  { name: "QUARTER", val: 25 },
  { name: "DIME", val: 10 },
  { name: "NICKEL", val: 5 },
  { name: "PENNY", val: 1 },
];

function checkCashRegister(price, cash, cid) {
  let changeDue = Math.round((cash - price) * 100);
  // Greedy: iterate denominations from largest to smallest
}
```

## How It Works

All monetary values are converted to integer cents to avoid floating-point errors. The greedy loop processes denominations from highest to lowest: for each denomination, it takes as many units as possible without exceeding the remaining change and without depleting the drawer for that denomination. If all change is accounted for, the status is `OPEN` (or `CLOSED` if the drawer is now empty). If any change remains after all denominations are exhausted, the status is `INSUFFICIENT_FUNDS`.

## Diagram

```mermaid
flowchart TD
    A[Calculate change due in cents] --> B[Loop denominations from largest to smallest]
    B --> C{Denomination fits in remaining change and drawer has it?}
    C -- Yes --> D[Take as many units as possible]
    D --> E[Reduce remaining change and drawer amount]
    E --> B
    C -- No --> B
    B --> F{Remaining change equals 0?}
    F -- No --> G[Status: INSUFFICIENT_FUNDS]
    F -- Yes --> H{Drawer now empty?}
    H -- Yes --> I[Status: CLOSED]
    H -- No --> J[Status: OPEN with change breakdown]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/39-cash-register
open index.html
```
