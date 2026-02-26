# String Permutations App

## Overview

A web app that generates all permutations of a user-supplied string using a recursive backtracking algorithm. The total count and the complete list of permutations are displayed after clicking the generate button.

Live demo: [https://sadykovismail.github.io/Java-script/33-permute-string-app/](https://sadykovismail.github.io/Java-script/33-permute-string-app/)

## Features

- Accepts any string input from the user
- Generates all permutations recursively using backtracking
- Displays the total permutation count
- Lists all permutations in a scrollable output area
- Clear button resets input and results

## Concepts Practiced

- Recursion with a base case and recursive case
- Backtracking by building a prefix string and iterating remaining characters
- `Set` to collect results and optionally deduplicate for strings with repeated characters
- String `slice` to construct substrings by removing the character at each position
- Array to accumulate results passed by reference across recursive calls

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
33-permute-string-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function permuteString(str, prefix = "", results = []) {
  if (str.length === 0) {
    results.push(prefix);
    return;
  }
  for (let i = 0; i < str.length; i++) {
    permuteString(
      str.slice(0, i) + str.slice(i + 1),
      prefix + str[i],
      results
    );
  }
  return results;
}
```

## How It Works

At each recursive level, the function iterates over the remaining characters in `str`. For each position `i`, it picks that character, appends it to the `prefix`, and recurses with the remaining characters (the string with index `i` removed). When `str` is empty, the `prefix` is a complete permutation and is added to `results`. The total number of permutations for a string of length n is n factorial.

## Diagram

```mermaid
flowchart TD
    A[User enters string and clicks Permute] --> B[permuteString called with full string and empty prefix]
    B --> C{str.length equals 0?}
    C -- Yes --> D[Push prefix to results array]
    C -- No --> E[Loop over each character in str]
    E --> F[Remove character at index i from str]
    F --> G[Append character to prefix]
    G --> B
    D --> H[All permutations collected]
    H --> I[Display count and list in DOM]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/33-permute-string-app
open index.html
```
