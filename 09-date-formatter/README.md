# Date Formatter

## Overview

A simple web app that displays today's date and allows the user to switch between different date formats using a dropdown selector. The date is retrieved once on page load using the JavaScript `Date` object, and the selected format is applied whenever the dropdown changes.

Live demo: [https://sadykovismail.github.io/Java-script/09-date-formatter/](https://sadykovismail.github.io/Java-script/09-date-formatter/)

## Features

- Displays the current date on page load in the default format: `DD-MM-YYYY`
- Offers selectable formats via a dropdown: `YYYY-MM-DD` and `MM-DD-YYYY h Hours m Minutes`
- Updates the displayed date instantly when the format selection changes
- No external libraries required

## Concepts Practiced

- JavaScript `Date` object: `getDate()`, `getMonth()`, `getFullYear()`, `getHours()`, `getMinutes()`
- `switch` statement for handling multiple format options
- Template literals for constructing formatted date strings
- String methods: `split`, `reverse`, `join` for rearranging date parts
- `addEventListener` with the `change` event on a `<select>` element

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
09-date-formatter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
const date = new Date();
const day = date.getDate();
const month = date.getMonth() + 1;
const year = date.getFullYear();

const formattedDate = `${day}-${month}-${year}`;
currentDateParagraph.textContent = formattedDate;

dateOptionsSelectElement.addEventListener("change", () => {
  switch (dateOptionsSelectElement.value) {
    case "yyyy-mm-dd":
      currentDateParagraph.textContent = formattedDate
        .split("-").reverse().join("-");
      break;
    case "mm-dd-yyyy-h-mm":
      currentDateParagraph.textContent =
        `${month}-${day}-${year} ${date.getHours()} Hours ${date.getMinutes()} Minutes`;
      break;
    default:
      currentDateParagraph.textContent = formattedDate;
  }
});
```

## How It Works

The `Date` object is instantiated once on page load to capture the current date and time components. The default format `DD-MM-YYYY` is displayed immediately. When the user changes the dropdown, a `switch` statement selects the appropriate formatting logic and updates the paragraph element.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[new Date - capture day, month, year, hours, minutes]
    B --> C[Display default format: DD-MM-YYYY]
    C --> D[User changes dropdown]
    D --> E{Selected format?}
    E -- yyyy-mm-dd --> F[Split, reverse, join date parts]
    E -- mm-dd-yyyy-h-mm --> G[Build string with hours and minutes]
    E -- default --> H[Restore default format]
    F --> I[Update paragraph textContent]
    G --> I
    H --> I
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/09-date-formatter
open index.html
```
