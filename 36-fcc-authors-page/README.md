# FCC Authors Page

## Overview

A web page that fetches freeCodeCamp forum author data from a remote API and displays the results as paginated author cards. Authors are loaded 8 at a time with a "Load More" button to fetch the next batch.

Live demo: [https://sadykovismail.github.io/Java-script/36-fcc-authors-page/](https://sadykovismail.github.io/Java-script/36-fcc-authors-page/)

## Features

- Fetches author data from the freeCodeCamp authors API on page load
- Displays authors as cards showing name, username, and avatar
- Loads 8 authors per page; "Load More" button fetches the next batch
- Button is disabled and hidden when all authors have been loaded
- Long names or usernames are truncated with an ellipsis

## Concepts Practiced

- Fetch API with `Promise.then()` and `.catch()` for error handling
- Pagination using `startingIndex` and `endingIndex` variables
- DOM `innerHTML` for generating card HTML from API data
- Button state management: `disabled` attribute and cursor style
- `String.slice()` for text truncation
- Asynchronous data flow: fetch, then render

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
36-fcc-authors-page/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
let startingIndex = 0;
let endingIndex = 8;
let authorData = [];

fetch("https://cdn.freecodecamp.org/curriculum/news-author-page/authors.json")
  .then((res) => res.json())
  .then((data) => {
    authorData = data;
    displayAuthors(authorData.slice(startingIndex, endingIndex));
  });

function loadMoreAuthors() {
  startingIndex += 8;
  endingIndex += 8;
  displayAuthors(authorData.slice(startingIndex, endingIndex));
  if (endingIndex >= authorData.length) {
    loadMoreBtn.disabled = true;
  }
}
```

## How It Works

On page load, the full author list is fetched and stored. The first 8 are sliced and rendered. Each time "Load More" is clicked, both indices advance by 8 and the next slice is rendered into the DOM. When `endingIndex` reaches or exceeds the total author count, the button is disabled.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Fetch authors JSON from API]
    B --> C[Store full author array]
    C --> D[displayAuthors: render slice 0 to 8]
    D --> E[User clicks Load More]
    E --> F[Advance startingIndex and endingIndex by 8]
    F --> G[displayAuthors: render next slice]
    G --> H{endingIndex >= total count?}
    H -- Yes --> I[Disable Load More button]
    H -- No --> E
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/36-fcc-authors-page
open index.html
```
