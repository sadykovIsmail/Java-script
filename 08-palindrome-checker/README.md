# Palindrome Checker

## Overview

A browser-based tool that checks whether a given string is a palindrome. Before testing, the input is cleaned of all non-alphanumeric characters and converted to lowercase so that punctuation, spaces, and capitalisation do not affect the result.

Live demo: [https://sadykovismail.github.io/Java-script/08-palindrome-checker/](https://sadykovismail.github.io/Java-script/08-palindrome-checker/)

## Features

- Accepts any text input from the user
- Strips non-alphanumeric characters and normalises casing before checking
- Displays a clear result message indicating whether the input is or is not a palindrome
- Handles edge cases such as empty input with a validation message
- All markup, styling, and logic contained in a single `index.html` file

## Concepts Practiced

- Regular expressions for input cleaning: removing non-alphanumeric characters
- String methods: `toLowerCase`, `split`, `reverse`, `join`
- Strict equality comparison of the cleaned string and its reverse
- DOM manipulation to display result messages
- Event listeners on a button click

## Tech Stack

- JavaScript
- HTML

## Project Structure

```
08-palindrome-checker/
└── index.html
```

## Example Code

```js
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  const reversed = cleaned.split("").reverse().join("");
  return cleaned === reversed;
}

checkBtn.addEventListener("click", () => {
  const input = textInput.value;
  if (!input) {
    result.textContent = "Please input a value";
    return;
  }
  result.textContent = isPalindrome(input)
    ? `${input} is a palindrome`
    : `${input} is not a palindrome`;
});
```

## How It Works

The input string is first converted to lowercase, then all characters that are not letters or digits are removed using a regex replacement. The cleaned string is split into an array of characters, reversed, and rejoined into a string. If the cleaned string equals its reverse, it is a palindrome.

## Diagram

```mermaid
flowchart TD
    A[User enters text and clicks Check] --> B[toLowerCase on input]
    B --> C[Remove non-alphanumeric characters with regex]
    C --> D[Split into character array]
    D --> E[Reverse array]
    E --> F[Join back to string]
    F --> G{cleaned equals reversed?}
    G -- Yes --> H[Display: is a palindrome]
    G -- No --> I[Display: is not a palindrome]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/08-palindrome-checker
open index.html
```
