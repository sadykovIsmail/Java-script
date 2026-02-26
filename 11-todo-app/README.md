# Todo App

## Overview

A task management web app that allows users to create, edit, and delete todo items, each with a title, due date, and description. All tasks are saved to `localStorage` so the list persists across page refreshes.

Live demo: [https://sadykovismail.github.io/Java-script/11-todo-app/](https://sadykovismail.github.io/Java-script/11-todo-app/)

## Features

- Add new tasks with a title, due date, and description
- Edit existing tasks in place
- Delete individual tasks
- All data persisted in `localStorage` using JSON serialisation
- Tasks list renders automatically on page load from stored data

## Concepts Practiced

- `localStorage` for client-side data persistence
- `JSON.stringify` and `JSON.parse` for serialising and deserialising data
- Array methods: `findIndex`, `splice`, and `unshift` for CRUD operations
- Dynamic DOM rendering: generating task cards from an array of objects
- Event delegation and button click handling
- Unique ID generation for task identification

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
11-todo-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function addOrUpdateTask() {
  const title = titleInput.value.trim();
  const date = dateInput.value;
  const description = descriptionInput.value.trim();

  const task = { title, date, description, id: `${title}-${Date.now()}` };
  const existingIndex = taskData.findIndex((t) => t.id === currentTask.id);

  if (existingIndex !== -1) {
    taskData[existingIndex] = { ...task, id: currentTask.id };
  } else {
    taskData.unshift(task);
  }

  localStorage.setItem("data", JSON.stringify(taskData));
  updateTaskContainer();
}
```

## How It Works

Tasks are stored as an array of objects in `localStorage`. On page load, the stored data is parsed and rendered into the DOM. Adding a task creates a new object and prepends it to the array using `unshift`. Editing replaces the existing object at the found index. Deleting uses `splice` to remove the item by index.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Read taskData from localStorage]
    B --> C[Render all task cards to DOM]
    C --> D[User adds or edits a task]
    D --> E[Update taskData array]
    E --> F[JSON.stringify and save to localStorage]
    F --> G[Re-render task cards]
    C --> H[User clicks delete]
    H --> I[splice task from array]
    I --> F
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/11-todo-app
open index.html
```
