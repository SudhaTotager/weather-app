# Mini Weather App

A simple and elegant weather application that displays current weather information for any city using the OpenWeather API.

## Features

- Search for any city worldwide
- Display current temperature in Celsius
- Show weather description and icon
- Display additional details (feels like, humidity, wind speed)
- Responsive design with smooth animations
- Clean and modern UI

## Setup Instructions

1. Get your free API key from [OpenWeather](https://openweathermap.org/api):
   - Sign up for a free account
   - Navigate to API keys section
   - Copy your API key

2. Open `script.js` and replace `YOUR_API_KEY_HERE` with your actual API key:
   ```javascript
   const API_KEY = 'your_actual_api_key_here';
   ```

3. Open `index.html` in your web browser

## Usage

1. Enter a city name in the search box
2. Click the "Search" button or press Enter
3. View the current weather information

## Technologies Used

- HTML5
- CSS3 (with animations and gradients)
- JavaScript (ES6+)
- OpenWeather API
- Fetch API for HTTP requests

## API Reference

This app uses the OpenWeather Current Weather Data API:
- Endpoint: `https://api.openweathermap.org/data/2.5/weather`
- Documentation: https://openweathermap.org/current
