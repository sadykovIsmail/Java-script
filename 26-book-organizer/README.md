# Book Organizer

## Overview

A web app for managing a personal book collection. Only books published after 1950 are displayed. The user can search by title, and sort the visible list by newest or oldest publication year. All rendering is done dynamically from a JavaScript data array.

Live demo: [https://sadykovismail.github.io/Java-script/26-book-organizer/](https://sadykovismail.github.io/Java-script/26-book-organizer/)

## Features

- Displays only books published after 1950, filtered at render time
- Search by title with real-time filtering
- Sort books by newest or oldest release year
- Books rendered as list items appended to the DOM
- No external libraries or backend required

## Concepts Practiced

- `Array.filter()` for year-based and search-based filtering
- `Array.sort()` with a comparison function for ascending and descending order
- `document.createElement` and `appendChild` for DOM node construction
- `input` event listener for real-time search
- String `toLowerCase()` and `includes()` for case-insensitive search matching
- Clearing and re-rendering the list on each filter or sort change

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
26-book-organizer/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function displayBooks(books) {
  bookList.innerHTML = "";
  books
    .filter((book) => book.year > 1950)
    .forEach(({ title, author, year }) => {
      const li = document.createElement("li");
      li.textContent = `${title} — ${author} (${year})`;
      bookList.appendChild(li);
    });
}

function sortBooks(order) {
  const sorted = [...filteredBooks].sort((a, b) =>
    order === "newest" ? b.year - a.year : a.year - b.year
  );
  displayBooks(sorted);
}
```

## How It Works

`displayBooks` receives an array, filters it to books after 1950, and renders each one as a list item. When the search input changes, the books array is filtered by whether the title includes the search term (case-insensitive). When a sort button is clicked, the current filtered set is sorted by year and passed back to `displayBooks`.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Filter books: year greater than 1950]
    B --> C[Render book list to DOM]
    C --> D[User types in search box]
    D --> E[Filter by title includes search term]
    E --> C
    C --> F[User clicks sort button]
    F --> G[Sort filtered books by year]
    G --> C
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/26-book-organizer
open index.html
```
