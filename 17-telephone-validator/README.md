# Telephone Validator

## Overview

A web app that validates whether a given string is a valid US telephone number. It checks the input against multiple accepted formats using regular expressions and displays a clear valid or invalid result.

Live demo: [https://sadykovismail.github.io/Java-script/17-telephone-validator/](https://sadykovismail.github.io/Java-script/17-telephone-validator/)

## Features

- Validates US phone numbers against seven accepted formats
- Accepts formats with and without the country code `1`
- Handles parenthesised area codes, hyphen-separated numbers, and space-separated numbers
- Displays the result as "Valid US number: ..." or "Invalid US number: ..."
- Input can be cleared and results removed with a dedicated button

## Concepts Practiced

- Regular expressions with anchors (`^`, `$`) for full-string matching
- Regex groups and optional patterns for the country code prefix
- Multiple regex conditions tested in a single validation function
- DOM manipulation to display and clear result messages
- Event listeners on button click

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
17-telephone-validator/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function telephoneCheck(str) {
  const validPatterns = [
    /^1\s\d{3}-\d{3}-\d{4}$/,
    /^1\s\(\d{3}\)\s\d{3}-\d{4}$/,
    /^\d{10}$/,
    /^\(\d{3}\)\s\d{3}-\d{4}$/,
    /^\d{3}-\d{3}-\d{4}$/,
    /^1\d{10}$/,
    /^\(\d{3}\)\d{3}-\d{4}$/,
  ];
  return validPatterns.some((pattern) => pattern.test(str));
}
```

## How It Works

An array of regex patterns covers the accepted US phone number formats. `Array.some()` tests the input against each pattern and returns `true` on the first match. If no pattern matches, the number is considered invalid. The result is then formatted into a message and displayed in the DOM.

## Diagram

```mermaid
flowchart TD
    A[User enters phone number and clicks Check] --> B[telephoneCheck called with input]
    B --> C[Test against pattern 1]
    C --> D{Match?}
    D -- Yes --> E[Return true: Valid US number]
    D -- No --> F[Test next pattern]
    F --> D
    F --> G[All patterns exhausted]
    G --> H[Return false: Invalid US number]
    E --> I[Display result in DOM]
    H --> I
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/17-telephone-validator
open index.html
```
