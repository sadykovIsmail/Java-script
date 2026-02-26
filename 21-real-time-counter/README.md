# Real-Time Counter

## Overview

A simple single-file web app featuring a textarea with a live character counter. As the user types, the counter updates in real time to show how many of the 50 allowed characters have been used. The textarea is prevented from accepting more than 50 characters, and the counter changes colour when the limit is reached.

Live demo: [https://sadykovismail.github.io/Java-script/21-real-time-counter/](https://sadykovismail.github.io/Java-script/21-real-time-counter/)

## Features

- Live character count displayed below the textarea
- Counter updates on every keystroke via the `input` event
- Input is capped at 50 characters using `slice`
- Counter text changes colour when the character limit is reached
- All markup, styles, and logic in a single `index.html`

## Concepts Practiced

- `input` event listener for real-time feedback
- `classList.add` and `classList.remove` for conditional styling
- String `slice` to enforce a maximum length on the input value
- Reading `element.value.length` to track character count
- Conditional logic based on character count state

## Tech Stack

- JavaScript
- HTML

## Project Structure

```
21-real-time-counter/
└── index.html
```

## Example Code

```js
const textarea = document.getElementById("text-input");
const counter = document.getElementById("counter");
const maxLength = 50;

textarea.addEventListener("input", () => {
  if (textarea.value.length > maxLength) {
    textarea.value = textarea.value.slice(0, maxLength);
  }
  counter.textContent = `${textarea.value.length} / ${maxLength}`;
  if (textarea.value.length === maxLength) {
    counter.classList.add("at-limit");
  } else {
    counter.classList.remove("at-limit");
  }
});
```

## How It Works

Every time the user types, the `input` event fires. If the current value exceeds the limit, it is sliced back to 50 characters. The counter display is updated with the current length, and the `at-limit` CSS class is toggled based on whether the limit has been reached.

## Diagram

```mermaid
flowchart TD
    A[User types in textarea] --> B[input event fires]
    B --> C{Length greater than 50?}
    C -- Yes --> D[Slice value to 50 characters]
    C -- No --> E[Keep current value]
    D --> F[Update counter display]
    E --> F
    F --> G{Length equals 50?}
    G -- Yes --> H[Add at-limit class to counter]
    G -- No --> I[Remove at-limit class from counter]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/21-real-time-counter
open index.html
```
