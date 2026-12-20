# Weather-WebApp
A responsive weather web app built with HTML, CSS, and JavaScript that fetches real-time weather data, temperature, humidity, and dynamic weather emojis for any city using the OpenWeatherMap API.
Weather WebApp

A clean, responsive web application that delivers real-time weather updates for cities around the world. Powered by the OpenWeatherMap API, it displays current temperatures, humidity levels, weather descriptions, and dynamic condition emojis inside a centered card layout.

Features

• Real-Time City Search: Look up current weather conditions for any city worldwide.
• Dynamic Weather Emojis: Automatically maps OpenWeatherMap condition codes to intuitive weather emojis.
• Detailed Metrics: Displays temperature, humidity percentage, and sky conditions at a glance.
• Input Validation & Error Handling: Alerts users clearly if a city field is left blank or a location cannot be found.
• Responsive Card UI: Clean, flexbox-centered layout designed for both desktop and mobile screens.

Tech Stack

• Frontend: HTML5, CSS3, Vanilla JavaScript (ES6+ async/await, Fetch API)
• API: OpenWeatherMap Current Weather & Geocoding APIs

Project Structure
Weather-WebApp/
├── weather.html      # Main HTML structure
├── weather.css         # Styling and responsive card layout
├── weather.js        # API fetching and DOM manipulation logic
├── config.js         # Local API key configuration (ignored by Git)
└── .gitignore        # Excludes config.js from version control


Getting Started

Prerequisites

• A modern web browser
• A free API key from OpenWeatherMap

Installation

1. Clone the repository:bash
git clone https://github.com/nikhilkr12/Weather-WebApp.git
Use code with caution.
2. Navigate to the project folder:bash
cd Weather-WebApp
Use code with caution.
3. Create a config.js file in the root folder and add your OpenWeatherMap API key:javascript
const CONFIG = {
  API_KEY: "YOUR_OPENWEATHERMAP_API_KEY"
};
Use code with caution.
4. Open weather.html in your browser (or launch it with a local server such as VS Code Live Server).

Future Improvements

• Add a toggle between Celsius (metric) and Fahrenheit (imperial) units

• Include a 5-day weather forecast view

• Detect the user's current location automatically via the browser Geolocation API
