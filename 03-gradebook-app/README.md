# Gradebook App

## Overview

A JavaScript utility that calculates a class average from an array of scores and generates a personalised feedback message for an individual student. Given the full set of class scores and a student's score, the program returns the class average, the student's letter grade, and whether they passed or failed.

## Features

- Calculates the numerical average of any array of scores
- Maps a numerical score to a letter grade: A++, A, B, C, D, or F
- Determines pass or fail status from the assigned letter grade
- Generates a formatted summary message combining all three results

## Concepts Practiced

- Functions with parameters and return values
- `for...of` loops for array iteration
- Conditional chains with `if / else if / else`
- Template literals for string formatting
- Manual array summation as a foundation for understanding `reduce`

## Tech Stack

- JavaScript

## Project Structure

```
03-gradebook-app/
├── index.html
├── script.js
└── README.md
```

## Example Code

```js
function getAverage(scores) {
  let sum = 0;
  for (const score of scores) {
    sum += score;
  }
  return sum / scores.length;
}

function getGrade(score) {
  if (score === 100) return "A++";
  else if (score >= 90) return "A";
  else if (score >= 80) return "B";
  else if (score >= 70) return "C";
  else if (score >= 60) return "D";
  else return "F";
}

function studentMsg(totalScores, studentScore) {
  const avg = getAverage(totalScores);
  const grade = getGrade(studentScore);
  const status = grade === "F" ? "You failed the course." : "You passed the course.";
  return `Class average: ${avg}. Your grade: ${grade}. ${status}`;
}
```

## How It Works

`getAverage` iterates over the scores array and divides the accumulated total by the array length. `getGrade` maps the numeric score to a letter using a conditional chain. `studentMsg` combines both functions and appends a pass/fail determination based on whether the grade is `"F"`.

## Diagram

```mermaid
flowchart TD
    A[Input: scores array + student score] --> B[getAverage: sum divided by length]
    A --> C[getGrade: map score to letter grade]
    B --> D[Class average]
    C --> E[Letter grade]
    E --> F{Grade equals F?}
    F -- Yes --> G[You failed the course]
    F -- No --> H[You passed the course]
    D --> I[studentMsg: combine into summary]
    G --> I
    H --> I
    I --> J[Return output message]
```

## Screenshots

![Screenshot](../screenshots/03-gradebook-app.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
open Java-script/03-gradebook-app/index.html
```
