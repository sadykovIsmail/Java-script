# Customer Complaint Form

## Overview

A multi-field web form with real-time client-side validation. Each field is validated against a specific rule as the user interacts with it, with visual feedback provided by toggling the field border colour between red and green. The form can only be submitted when all fields pass validation.

Live demo: [https://sadykovismail.github.io/Java-script/24-customer-complaint-form/](https://sadykovismail.github.io/Java-script/24-customer-complaint-form/)

## Features

- Validates name, email, order number, product code, and return reason fields
- Real-time border colour feedback (red for invalid, green for valid)
- Email validated using the native `checkValidity()` method
- Order number and product code validated against specific regex patterns
- Return reason checkbox toggles additional conditional validation
- Form submission blocked until all active validations pass

## Concepts Practiced

- Regular expressions for structured field formats
- `email.checkValidity()` for native browser email validation
- Object literal to accumulate validation results per field
- `toggleBorderColor` helper for consistent visual feedback
- Event listeners on individual fields for real-time validation
- Conditional validation logic based on checkbox state

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
24-customer-complaint-form/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
function toggleBorderColor(element, isValid) {
  element.style.borderColor = isValid ? "green" : "red";
}

function validateForm() {
  const results = {};
  results.name = /^[A-Za-z]+ [A-Za-z]+/.test(nameInput.value);
  results.email = emailInput.checkValidity();
  results.orderNumber = /^[0-9]{6}$/.test(orderInput.value);
  return results;
}

function isValid(results) {
  return Object.values(results).every(Boolean);
}
```

## How It Works

Each field has an event listener that calls `validateForm` and updates border colours on every change. The `validateForm` function returns an object mapping field names to boolean validation results. When the submit button is clicked, `isValid` checks that every value in the results object is `true` before allowing submission.

## Diagram

```mermaid
flowchart TD
    A[User types in a field] --> B[validateForm called]
    B --> C[Test each field against its rule]
    C --> D[Toggle border colour for each field]
    D --> E[User clicks Submit]
    E --> F{isValid: all fields pass?}
    F -- No --> G[Show error feedback, block submission]
    F -- Yes --> H[Form submitted successfully]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/24-customer-complaint-form
open index.html
```
