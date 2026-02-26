# Weather App

## Overview

A browser-based weather app that fetches and displays current weather data for a user-supplied city name. The app uses `async/await` with the Fetch API and handles network errors and missing data with appropriate user feedback.

Live demo: [https://sadykovismail.github.io/Java-script/38-weather-app/](https://sadykovismail.github.io/Java-script/38-weather-app/)

## Features

- Enter a city name to fetch current weather conditions
- Displays temperature, weather description, humidity, and wind speed
- Shows a weather icon corresponding to the current conditions
- Displays an error message if the city is not found or the request fails
- Clean, minimal UI with a button click trigger

## Concepts Practiced

- `async/await` for asynchronous Fetch API calls
- `try/catch` for error handling around network requests
- Nullish coalescing operator (`??`) for fallback values
- Optional chaining (`?.`) for safely accessing nested response properties
- DOM text content and `src` attribute updates
- Event listener on button click

## Tech Stack

- JavaScript
- HTML
- CSS

## Project Structure

```
38-weather-app/
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Example Code

```js
async function getWeather(city) {
  const response = await fetch(
    `https://weather-proxy.freecodecamp.rocks/api/city/${city}`
  );
  if (!response.ok) throw new Error("City not found");
  return response.json();
}

async function showWeather(city) {
  try {
    const data = await getWeather(city);
    temperatureEl.textContent = `${data.main?.temp ?? "N/A"}°C`;
    descriptionEl.textContent = data.weather?.[0]?.description ?? "N/A";
    weatherIcon.src = `https://openweathermap.org/img/wn/${data.weather?.[0]?.icon}.png`;
  } catch (err) {
    errorEl.textContent = err.message;
  }
}
```

## How It Works

`getWeather` makes an async fetch call to the freeCodeCamp weather proxy and throws an error if the response is not OK. `showWeather` awaits the result and populates the DOM with the relevant fields. Optional chaining and nullish coalescing ensure the UI degrades gracefully if any field is absent from the API response.

## Diagram

```mermaid
flowchart TD
    A[User enters city and clicks Get Weather] --> B[getWeather: async fetch to proxy API]
    B --> C{Response OK?}
    C -- No --> D[Throw Error: City not found]
    C -- Yes --> E[Parse JSON response]
    E --> F[Update temperature, description, icon in DOM]
    D --> G[catch: display error message in DOM]
```

## Screenshots

![Screenshot](./screenshot.png)

## Run Locally

```bash
git clone https://github.com/sadykovIsmail/Java-script.git
cd Java-script/38-weather-app
open index.html
```
