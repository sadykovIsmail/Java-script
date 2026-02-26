# Shopping Cart

## Overview

A front-end shopping cart app where users can browse products, add them to a cart, and see a dynamic total including a tax calculation based on the number of items. Cart contents are persisted in `localStorage`.

Live demo: [https://sadykovismail.github.io/Java-script/30-shopping-cart/](https://sadykovismail.github.io/Java-script/30-shopping-cart/)

## Features

- Product listing with name, image, and price
- Add items to the cart from the product list
- Cart displays item names, individual prices, and quantities
- Subtotal calculated using `Array.reduce()`
- Tax applied based on item count; total reflects subtotal plus tax
- Cart persisted in `localStorage`

## Concepts Practiced

- Arrays of product objects as the data source
- `Array.find()` to locate an existing cart item for quantity updates
- `Array.filter()` to remove items from the cart
- `Array.reduce()` to calculate the cart subtotal
- DOM event delegation and event listeners
- `localStorage` for cart persistence across page loads

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
30-shopping-cart/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function calculateTotal(cartItems) {
  const subtotal = cartItems.reduce(
    (acc, item) => acc + item.price * item.quantity,
    0
  );
  const tax = cartItems.length * 1.5;
  return { subtotal, tax, total: subtotal + tax };
}
```

## How It Works

Products are rendered from a JavaScript array. When a product is added to the cart, the cart array is checked for an existing entry using `Array.find()`. If found, the quantity is incremented; otherwise a new cart item is pushed. `calculateTotal` uses `reduce` to compute the subtotal, applies a flat per-item tax, and returns all three pricing values for display.

## Diagram

```mermaid
flowchart TD
    A[Page loads] --> B[Render product list from array]
    B --> C[User clicks Add to Cart]
    C --> D{Item already in cart?}
    D -- Yes --> E[Increment quantity]
    D -- No --> F[Push new cart item]
    E --> G[Re-render cart]
    F --> G
    G --> H[calculateTotal: reduce subtotal, add tax]
    H --> I[Display subtotal, tax, and total]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/30-shopping-cart
open index.html
```
