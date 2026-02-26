# Bank Account Management Program

## Overview

A browser-based bank account simulator built with ES6 classes. The `BankAccount` class supports deposits, withdrawals with balance validation, and maintains a full transaction history. All data is persisted in `localStorage`.

Live demo: [https://sadykovismail.github.io/Java-script/32-bank-account-management-program/](https://sadykovismail.github.io/Java-script/32-bank-account-management-program/)

## Features

- Deposit funds and update the displayed balance
- Withdraw funds with a guard against overdraft
- View full transaction history with type, amount, and running balance
- List all deposits or all withdrawals separately
- All data persisted in `localStorage`

## Concepts Practiced

- ES6 class syntax with a constructor and instance methods
- Array of transaction objects for audit history
- `Array.filter()` to separate deposits from withdrawals
- `Array.map()` to format transactions for display
- Input validation: amount must be positive, withdrawal must not exceed balance
- DOM text content updates after each operation

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
32-bank-account-management-program/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
class BankAccount {
  constructor(owner, initialBalance = 0) {
    this.owner = owner;
    this.balance = initialBalance;
    this.transactions = [];
  }

  deposit(amount) {
    if (amount <= 0) return;
    this.balance += amount;
    this.transactions.push({ type: "deposit", amount, balance: this.balance });
  }

  withdraw(amount) {
    if (amount <= 0 || amount > this.balance) return;
    this.balance -= amount;
    this.transactions.push({ type: "withdrawal", amount, balance: this.balance });
  }

  listAllDeposits() {
    return this.transactions.filter((t) => t.type === "deposit");
  }
}
```

## How It Works

`BankAccount` stores the current balance and an array of transaction records. Each deposit or withdrawal appends an object to `transactions` containing the type, amount, and resulting balance. `listAllDeposits` and `listAllWithdrawals` use `filter` to return the relevant subset of transactions for display.

## Diagram

```mermaid
flowchart TD
    A[User enters amount and clicks Deposit or Withdraw] --> B{Operation type?}
    B -- Deposit --> C[Validate: amount greater than 0]
    B -- Withdraw --> D[Validate: amount greater than 0 and not more than balance]
    C --> E[Update balance]
    D --> E
    E --> F[Push transaction object to history array]
    F --> G[Update balance and history display in DOM]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/32-bank-account-management-program
open index.html
```
