# FCC Forum Leaderboard

## Overview

A web page that fetches the latest freeCodeCamp forum topics from a public API and displays them in a leaderboard-style table. Each row shows the topic title, category badge, view count, reply count, activity time, and poster avatars.

Live demo: [https://sadykovismail.github.io/Java-script/37-fcc-forum-leaderboard/](https://sadykovismail.github.io/Java-script/37-fcc-forum-leaderboard/)

## Features

- Fetches live forum topic data from the freeCodeCamp forum API
- Displays topic title, category, views, replies, and relative activity time
- Formats view counts as `1k` for thousands
- Renders up to five poster avatars per topic
- Category badges link to the corresponding forum section
- Activity time shown as minutes, hours, or days ago

## Concepts Practiced

- Fetch API with async/await and try/catch error handling
- Complex object destructuring from API response data
- Relative time formatting with date arithmetic
- URL construction with template literals for avatar images
- `Array.map()` to transform data into HTML strings
- Object lookup tables for category names and colours

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
37-fcc-forum-leaderboard/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function timeAgo(date) {
  const seconds = Math.floor((new Date() - new Date(date)) / 1000);
  const minutes = Math.floor(seconds / 60);
  const hours = Math.floor(minutes / 60);
  const days = Math.floor(hours / 24);
  if (days > 0) return `${days}d ago`;
  if (hours > 0) return `${hours}h ago`;
  return `${minutes}m ago`;
}

function viewCount(views) {
  return views >= 1000 ? `${Math.floor(views / 1000)}k` : views;
}
```

## How It Works

The forum API returns a JSON object with `topic_list.topics` and `users` arrays. Each topic is mapped to a table row using destructuring to extract title, category ID, views, replies, and poster data. Avatar URLs are constructed by replacing a placeholder in the user's avatar template. `timeAgo` converts the raw date string to a human-readable relative time.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Fetch forum topics and users from API]
    B --> C[Map topics array to HTML table rows]
    C --> D[forumCategory: build category badge link]
    C --> E[viewCount: format large numbers]
    C --> F[avatars: build avatar img tags from poster data]
    C --> G[timeAgo: calculate relative activity time]
    D --> H[Inject rows into table body]
    E --> H
    F --> H
    G --> H
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/37-fcc-forum-leaderboard
open index.html
```
