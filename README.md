# Weather App

A weather application built as part of [The Odin Project](https://www.theodinproject.com/) JavaScript curriculum. Fetches real-time weather data for any location using a weather API, with a clean UI and async/await-based data fetching.

## Features

- Search weather by city or location
- Displays temperature, conditions, humidity, and wind speed
- Weather icons loaded via dynamic imports (Webpack-bundled)
- Loading indicator while fetching data
- Error handling for invalid locations or failed requests

## Tech Stack

- Vanilla JavaScript (ES6+)
- HTML5 / CSS3
- Webpack (bundler + dynamic imports)
- Weather API (e.g. [WeatherAPI](https://www.weatherapi.com/) or [OpenWeatherMap](https://openweathermap.org/))

## Project Structure

```
weather-app/
├── src/
│   ├── index.js        # Entry point
│   ├── weather.js      # API calls and data processing
│   ├── ui.js           # DOM manipulation / display logic
│   └── style.css
├── dist/               # Webpack output (gitignored)
├── webpack.config.js
└── index.html
```

## Getting Started

### Prerequisites

- Node.js and npm installed

### Installation

```bash
git clone https://github.com/your-username/weather-app.git
cd weather-app
npm install
```

### API Key Setup

1. Sign up at your chosen weather API provider and get a free API key
2. Create a `.env` file in the root directory:

```
API_KEY=your_api_key_here
```

> ⚠️ Never commit your `.env` file. It's already in `.gitignore`.

### Running the App

```bash
# Development server with hot reload
npm run dev

# Production build
npm run build
```

## What I Learned

- Using `async`/`await` to handle API calls cleanly
- Processing and filtering JSON responses into only the data the UI needs
- Dynamic imports with Webpack for bundling weather icon assets
- Using a loading state to improve perceived performance
- Handling fetch errors gracefully with `try/catch`

## Acknowledgements

- [The Odin Project](https://www.theodinproject.com/) for the project brief
