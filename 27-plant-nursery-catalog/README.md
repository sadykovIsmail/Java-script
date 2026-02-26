# Plant Nursery Catalog

## Overview

A JavaScript program that manages a plant nursery inventory using `Map` and `Set` data structures. Plants are stored in a `Map` keyed by plant objects, with sizes and pot quantities as values. The catalog supports selling plants, removing plants, and displaying a unique set of plant names.

Live demo: [https://sadykovismail.github.io/Java-script/27-plant-nursery-catalog/](https://sadykovismail.github.io/Java-script/27-plant-nursery-catalog/)

## Features

- Plant inventory stored as a `Map` with plant objects as keys
- `sellPlants` function updates the inventory by reducing pot counts after a sale
- `removePlant` function deletes a plant entry from the `Map`
- `displayCatalog` formats the full inventory as a readable string
- `displayPlantsSet` returns a `Set` of unique common plant names

## Concepts Practiced

- `Map` data structure: `set`, `get`, `delete`, `forEach`
- `Set` data structure for collecting unique values
- Object destructuring for accessing plant properties
- `forEach` iteration over `Map` entries
- Mutating `Map` values (nested object properties) by reference

## Tech Stack

- JavaScript
- HTML

## Project Structure

```
27-plant-nursery-catalog/
├── index.html
├── script.js
└── README.md
```

## Example Code

```js
const plantCatalog = new Map();

function sellPlants(plant, size, potsNo) {
  const inventory = plantCatalog.get(plant);
  inventory[size] -= potsNo;
}

function removePlant(plant) {
  plantCatalog.delete(plant);
}

function displayPlantsSet() {
  const names = new Set();
  plantCatalog.forEach((_, plant) => names.add(plant.commonName));
  return names;
}
```

## How It Works

Plants are represented as objects with properties like `commonName` and `scientificName`. These objects are used directly as `Map` keys. When a sale occurs, `sellPlants` retrieves the inventory object for that plant key and decrements the count for the specified size. `displayPlantsSet` iterates the `Map` keys and adds each `commonName` to a `Set`, automatically deduplicating entries.

## Diagram

```mermaid
flowchart TD
    A[Plant objects added to Map] --> B[Inventory stored per plant per size]
    B --> C[User sells plants]
    C --> D[Retrieve inventory from Map using plant key]
    D --> E[Decrement pot count for given size]
    E --> F[Display updated catalog]
    B --> G[User removes plant]
    G --> H[Map.delete with plant key]
    H --> F
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/27-plant-nursery-catalog
open index.html
```
