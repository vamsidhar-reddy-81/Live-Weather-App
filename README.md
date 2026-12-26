# Live Weather App

A simple weather web app. Type any city name and instantly see its current temperature, weather condition, humidity and wind speed.

**Live demo:** https://vamsidhar-reddy-81.github.io/Live-Weather-App/

---

## Features

- Search  weather by city name (button click or **Enter** key)
- Shows city and country, temperature in °C, weather description and icon
- Shows humidity (%) and wind speed (km/h)
- **Refresh** button to reload the latest weather for the current city
- Loading message and friendly error messages (empty input, city not found, API errors)
- Loads **Hyderabad** weather by default
- Clean, responsive card design

## Tech stack

| Technology | Use |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and layout |
| JavaScript (`fetch`, `async/await`) | Calling the weather API and updating the page |
| [Weatherstack API](https://weatherstack.com/) | Real-time weather data |

## Project structure

```
Live-Weather-App/
├── index.html    # Search box and weather card
├── style.css     # Styles
├── script.js     # API call and UI updates
└── README.md
```

## Setup

The app needs a free Weatherstack API key.

1. Create a free account at [weatherstack.com](https://weatherstack.com/) and copy your **API access key**.
2. Open `script.js` and put your key here:
   ```js
   const API_KEY = "YOUR_API_KEY_HERE";
   ```
3. Open `index.html` in your browser.

> **Security tip:** an API key placed in front-end JavaScript is visible to everyone who opens the site. Use a free-plan key only and do not reuse it anywhere important.

## How it works

1. You enter a city and press **Search**.
2. `script.js` sends a request to the Weatherstack `current` endpoint.
3. The JSON response (`location` and `current`) is read and shown in the weather card.

## Deploy on GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save.

## Author

**Vamsidhar Reddy**
GitHub: [vamsidhar-reddy-81](https://github.com/vamsidhar-reddy-81) | LinkedIn: [Vamsidhar Reddy](https://www.linkedin.com/in/morreddy-gari-vamsidharreddy-4b0640378/)
