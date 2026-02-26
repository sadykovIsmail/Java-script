# Bookmark Manager App

## Overview

A web app for saving and organising bookmarks by category. Bookmarks are stored in `localStorage` and persist across page refreshes. The user can add bookmarks with a URL, title, and category, then filter the displayed list by category.

Live demo: [https://sadykovismail.github.io/Java-script/29-bookmark-manager-app/](https://sadykovismail.github.io/Java-script/29-bookmark-manager-app/)

## Features

- Add bookmarks with URL, title, and category
- Filter bookmarks by category
- Bookmarks persisted in `localStorage` as a JSON array
- Toggle form visibility with a show/hide button
- Error handling for corrupt or missing stored data

## Concepts Practiced

- `localStorage` with `JSON.parse` and `JSON.stringify`
- `Array.filter()` for category-based filtering
- `classList.toggle` for showing and hiding the form
- `try/catch` to handle invalid JSON in storage
- Form input validation before saving
- DOM rendering from a filtered data array

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
29-bookmark-manager-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function getBookmarks() {
  try {
    const stored = localStorage.getItem("bookmarks");
    const parsed = JSON.parse(stored);
    return Array.isArray(parsed) ? parsed : [];
  } catch {
    return [];
  }
}

function displayBookmarks(category) {
  const bookmarks = getBookmarks();
  const filtered =
    category === "all"
      ? bookmarks
      : bookmarks.filter((b) => b.category === category);
  renderList(filtered);
}
```

## How It Works

`getBookmarks` retrieves and parses the stored JSON, falling back to an empty array on parse errors or missing data. When a bookmark is added, it is pushed to the array and the entire array is re-serialised and saved. Filtering passes the current category to `displayBookmarks`, which filters the array and re-renders the list.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[getBookmarks: parse from localStorage]
    B --> C[Render all bookmarks]
    C --> D[User adds a bookmark]
    D --> E[Push new bookmark to array]
    E --> F[JSON.stringify and save to localStorage]
    F --> C
    C --> G[User selects a category]
    G --> H[Filter bookmarks by category]
    H --> C
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/29-bookmark-manager-app
open index.html
```
