# Hello World

## Overview

A simple introductory project that displays a greeting in the browser. Clicking a button triggers a JavaScript function that updates the page content, demonstrating the fundamental connection between HTML, JavaScript logic, and DOM manipulation.

## Features

- Displays a greeting message when a button is clicked
- Shows how an external JavaScript file connects to an HTML page
- Demonstrates the basic event listener pattern used in all browser JavaScript

## Concepts Practiced

- Basic HTML document structure
- Linking an external JavaScript file with `<script src="...">`
- Selecting a DOM element with `document.getElementById`
- Responding to button clicks with `addEventListener`
- Updating element content with `textContent`

## Tech Stack

- JavaScript
- HTML

## Project Structure

```
01-hello-world/
├── index.html
├── script.js
└── README.md
```

## Example Code

```js
const btn = document.getElementById("btn");
const message = document.getElementById("message");

btn.addEventListener("click", function () {
  message.textContent = "Hello, World!";
});
```

## How It Works

When the page loads, the button is rendered in the DOM. When the user clicks it, the registered event listener fires and sets the `textContent` of the target element. This demonstrates the core event-driven programming model that all browser JavaScript applications rely on.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Button rendered in DOM]
    B --> C[User clicks button]
    C --> D[Event listener fires]
    D --> E[textContent updated]
    E --> F[Greeting appears on screen]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/01-hello-world
open index.html
```
