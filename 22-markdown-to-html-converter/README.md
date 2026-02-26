# Markdown to HTML Converter

## Overview

A browser-based tool that converts Markdown syntax to HTML in real time. As the user types in the Markdown input area, the converted HTML is displayed as rendered output on the same page. Conversion is handled entirely with regular expressions and string replacement — no external parsing library is used.

Live demo: [https://sadykovismail.github.io/Java-script/22-markdown-to-html-converter/](https://sadykovismail.github.io/Java-script/22-markdown-to-html-converter/)

## Features

- Real-time conversion as the user types
- Supports headings (h1-h3), bold, italic, links, images, and unordered lists
- Displays the rendered HTML output live
- No external libraries required

## Concepts Practiced

- Regular expressions with multiline (`m`) and global (`g`) flags
- `String.replace` with capture groups (`$1`, `$2`) for substitution
- Sequential regex passes to convert one Markdown element at a time
- `innerHTML` for rendering converted HTML
- `input` event listener for live conversion

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
22-markdown-to-html-converter/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function convertMarkdown(md) {
  return md
    .replace(/^### (.+)$/gm, "<h3>$1</h3>")
    .replace(/^## (.+)$/gm, "<h2>$1</h2>")
    .replace(/^# (.+)$/gm, "<h1>$1</h1>")
    .replace(/\*\*(.+?)\*\*/g, "<strong>$1</strong>")
    .replace(/\*(.+?)\*/g, "<em>$1</em>")
    .replace(/\[(.+?)\]\((.+?)\)/g, '<a href="$2">$1</a>')
    .replace(/^- (.+)$/gm, "<li>$1</li>");
}

markdownInput.addEventListener("input", () => {
  previewOutput.innerHTML = convertMarkdown(markdownInput.value);
});
```

## How It Works

The `convertMarkdown` function chains multiple `replace` calls, each targeting one Markdown pattern. Patterns are processed from most specific to least specific (headings before general text) to avoid partial replacements. The result is assigned to `innerHTML` which causes the browser to render the HTML immediately.

## Diagram

```mermaid
flowchart TD
    A[User types Markdown] --> B[input event fires]
    B --> C[convertMarkdown called]
    C --> D[Replace heading patterns]
    D --> E[Replace bold and italic patterns]
    E --> F[Replace link and image patterns]
    F --> G[Replace list item patterns]
    G --> H[Assign result to previewOutput.innerHTML]
    H --> I[Browser renders HTML in preview pane]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/22-markdown-to-html-converter
open index.html
```
