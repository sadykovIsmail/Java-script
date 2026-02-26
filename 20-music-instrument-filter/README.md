# Music Instrument Filter

## Overview

A web app that displays a catalog of musical instruments and allows the user to filter them by category using a dropdown selector. Filtered results are rendered as product cards showing each instrument's name and price.

Live demo: [https://sadykovismail.github.io/Java-script/20-music-instrument-filter/](https://sadykovismail.github.io/Java-script/20-music-instrument-filter/)

## Features

- Displays all instruments on page load
- Filter instruments by category: woodwinds, brass, or percussion
- Product cards generated dynamically from a data array
- Instant re-render when the filter selection changes

## Concepts Practiced

- Array of objects as the data source for the catalog
- `Array.filter()` to subset data based on the selected category
- Template literals with `Array.map()` to generate HTML card strings
- `Array.join("")` to combine card strings into a single HTML block
- `innerHTML` to inject the generated HTML into the DOM
- `addEventListener` with the `change` event on a `<select>` element

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
20-music-instrument-filter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function instrumentCards(category) {
  const filtered =
    category === "all"
      ? instruments
      : instruments.filter((inst) => inst.category === category);

  container.innerHTML = filtered
    .map(
      ({ name, price }) =>
        `<div class="instrument-card">
           <h2>${name}</h2>
           <p>$${price}</p>
         </div>`
    )
    .join("");
}

categorySelect.addEventListener("change", () =>
  instrumentCards(categorySelect.value)
);
```

## How It Works

The instruments data array contains objects with `name`, `price`, and `category` fields. When the dropdown changes, `instrumentCards` filters the array to the selected category (or returns all items when `"all"` is selected). The filtered array is mapped to card HTML strings, joined, and assigned to `innerHTML`.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Render all instrument cards]
    B --> C[User changes category dropdown]
    C --> D{Category is all?}
    D -- Yes --> E[Use full instruments array]
    D -- No --> F[Array.filter by category]
    E --> G[Map to HTML card strings]
    F --> G
    G --> H[Join and assign to innerHTML]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/20-music-instrument-filter
open index.html
```
