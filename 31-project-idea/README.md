# Project Idea Board

## Overview

An object-oriented project idea manager that uses ES6 classes to model individual ideas and a board that manages them. Ideas can be pinned to move them to the top of the list. The `ProjectIdeaBoard` class provides methods for adding, pinning, unpinning, and counting ideas.

Live demo: [https://sadykovismail.github.io/Java-script/31-project-idea/](https://sadykovismail.github.io/Java-script/31-project-idea/)

## Features

- Add new project ideas with a title, description, and status
- Pin ideas to move them to the front of the board
- Unpin ideas to return them to their original position
- Count the total number of ideas on the board
- Format all ideas as a readable string for display

## Concepts Practiced

- ES6 class syntax with constructors and methods
- Object status values as an enumeration pattern
- `Array.unshift` to prepend pinned items
- `Array.shift` to remove and return the first element
- Template literals for formatting multi-line output
- Separating data modelling (`ProjectIdea`) from collection management (`ProjectIdeaBoard`)

## Tech Stack

- JavaScript
- HTML

## Project Structure

```
31-project-idea/
├── index.html
├── script.js
└── README.md
```

## Example Code

```js
class ProjectIdea {
  constructor(title, description) {
    this.title = title;
    this.description = description;
    this.status = "active";
  }
}

class ProjectIdeaBoard {
  constructor() {
    this.ideas = [];
  }

  addIdea(idea) {
    this.ideas.push(idea);
  }

  pinIdea(idea) {
    this.ideas = this.ideas.filter((i) => i !== idea);
    this.ideas.unshift(idea);
    idea.status = "pinned";
  }

  getCount() {
    return this.ideas.length;
  }
}
```

## How It Works

`ProjectIdea` models a single idea as an object with a title, description, and mutable status. `ProjectIdeaBoard` holds an array of ideas and provides methods to manipulate it. Pinning an idea removes it from the array and prepends it using `unshift`, placing it visually at the top of the list.

## Diagram

```mermaid
flowchart TD
    A[User adds new idea] --> B[new ProjectIdea with title and description]
    B --> C[board.addIdea: push to ideas array]
    C --> D[Render board]
    D --> E[User pins an idea]
    E --> F[Filter out pinned idea from array]
    F --> G[Unshift idea to front of array]
    G --> H[Set idea.status to pinned]
    H --> D
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/31-project-idea
open index.html
```
