# Regex Sandbox

## Overview

An interactive tool for testing regular expressions directly in the browser. The user enters a pattern and test text, optionally sets flags via checkboxes, and all matches are highlighted in the text with coloured spans. A list of matches is also displayed below.

Live demo: [https://sadykovismail.github.io/Java-script/23-regex-sandbox/](https://sadykovismail.github.io/Java-script/23-regex-sandbox/)

## Features

- Enter any JavaScript regex pattern without enclosing slashes
- Toggle case-insensitive (`i`) and global (`g`) flags with checkboxes
- Matches highlighted inline within the test text using `<span>` elements
- All matches listed below the text area
- Invalid patterns handled gracefully without crashing

## Concepts Practiced

- `RegExp` constructor for building regex objects from a string and flags at runtime
- `String.replace` with a callback function to wrap matches in highlight spans
- `String.match` for collecting all matching substrings
- Dynamic flag string construction based on checkbox state
- `try/catch` to handle invalid regex patterns without breaking the UI
- DOM manipulation for rendering highlighted text and match lists

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
23-regex-sandbox/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function getFlags() {
  let flags = "";
  if (globalCheckbox.checked) flags += "g";
  if (caseCheckbox.checked) flags += "i";
  return flags;
}

function highlightMatches() {
  try {
    const regex = new RegExp(patternInput.value, getFlags());
    textOutput.innerHTML = testInput.value.replace(
      regex,
      (match) => `<span class="highlight">${match}</span>`
    );
  } catch (e) {
    textOutput.textContent = "Invalid regex pattern";
  }
}
```

## How It Works

The pattern string and flag string are combined into a `RegExp` object at runtime. `String.replace` with a callback wraps each match in a highlight `<span>`. The `try/catch` block prevents a bad pattern from throwing an uncaught error. If no flags are set, only the first match is highlighted; with the global flag, all matches are highlighted.

## Diagram

```mermaid
flowchart TD
    A[User types pattern or test text] --> B[Build flags string from checkboxes]
    B --> C[Construct RegExp from pattern and flags]
    C --> D{Valid regex?}
    D -- No --> E[Display invalid pattern message]
    D -- Yes --> F[Replace matches with highlighted spans]
    F --> G[Display highlighted text in output]
    F --> H[List all matches below output]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/23-regex-sandbox
open index.html
```
