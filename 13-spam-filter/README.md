# Spam Filter

## Overview

A web app that tests a message against a set of regex patterns to determine whether it is spam. The patterns match common spam indicators including offers of free money, stock alerts, and certain obfuscated phrasing. The result is displayed immediately after clicking the check button.

Live demo: [https://sadykovismail.github.io/Java-script/13-spam-filter/](https://sadykovismail.github.io/Java-script/13-spam-filter/)

## Features

- Accepts any text message as input
- Tests the message against multiple regex patterns
- Displays "Oh no! This looks like spam!" or "This does not seem to contain any spam" as the result
- Case-insensitive matching via the `i` flag

## Concepts Practiced

- Regular expressions with case-insensitive flags
- Regex character classes for obfuscated text matching (e.g. `[e3]`, `[o0]`)
- `Array.some()` to test if any pattern in a deny list matches the input
- Event listeners on a button click
- DOM manipulation to update a result paragraph

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
13-spam-filter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const denyList = [
  /free money/i,
  /c[a4]sh pr[i1]ze/i,
  /str[o0]ng buy/i,
  /please help/i,
  /d[e3]ar fr[i1][e3]nd/i,
];

function isSpam(msg) {
  return denyList.some((pattern) => pattern.test(msg));
}
```

## How It Works

A deny list array contains compiled regex patterns for known spam phrases, some with character class substitutions to catch obfuscated variants. The `isSpam` function uses `Array.some()` to return `true` as soon as any pattern matches the message, avoiding redundant checks once a match is found.

## Diagram

```mermaid
flowchart TD
    A[User enters message and clicks Check] --> B[Call isSpam with message]
    B --> C[Iterate over denyList patterns]
    C --> D{Any pattern matches?}
    D -- Yes --> E[Display: This looks like spam]
    D -- No --> F[Display: Does not contain spam]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/13-spam-filter
open index.html
```
