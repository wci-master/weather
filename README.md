# Weather Forecast App

A simple client-side weather forecast app that fetches current weather data for a given city and displays temperature, condition, humidity and a weather icon. The UI supports fetching by pressing Enter or clicking the send button inside the input field. Built with plain HTML, CSS and JavaScript so it runs easily on any static server or XAMPP.

## Features
- Search weather by city name
- Clickable send button or press Enter to fetch data
- Displays:
  - City name and date
  - Weather icon (from API)
  - Temperature
  - Condition description
  - Humidity
- Clean modern UI with customizable background and styles

## Requirements
- Modern web browser (Chrome, Edge, Firefox)
- XAMPP (optional) or any static web server. Project path used in examples: `c:\xampp\htdocs\weather`
- OpenWeatherMap API key (recommended) for production-quality data

## Installation / Setup
1. Clone or copy the project folder into your web server directory. Example with XAMPP:
   - Place the project folder at `c:\xampp\htdocs\weather`
2. Start Apache (and PHP if needed) from the XAMPP control panel.
3. Open the app in your browser:
   - http://localhost/weather

## Configuration (OpenWeatherMap)
1. Sign up at https://openweathermap.org and get an API key.
2. Open `script.js` and find the placeholder for the API key (usually a variable like `API_KEY` or similar).
3. Replace the placeholder string with your API key:
   ```js
   const API_KEY = "YOUR_OPENWEATHERMAP_API_KEY";
   ```
4. Save changes and reload the page.

Note: If you prefer not to use an API key locally, you can mock responses for development, but to get real icons and data you need the key.

## How to use the app
1. In the input box at the top, type the city name (e.g., "London").
2. Either:
   - Press Enter; or
   - Click the send button (paper-plane icon) located directly to the right of the input field.
3. The app will fetch and display current weather details in the main card:
   - City name
   - Date / day
   - Weather icon
   - Temperature
   - Weather description
   - Humidity

If nothing appears:
- Check the browser console (F12 → Console) for network or JavaScript errors.
- Confirm the API key is set correctly in `script.js`.
- Verify your network connection and that the OpenWeatherMap service is reachable.

## File structure
- index.html — main HTML
- styles.css — app styling (input container, weather card, icons, background)
- script.js — app logic and fetch requests to weather API
- images/
  - bg.jpg — background image
  - weather-icon.png — header/app logo (customizable)
- README.md — this file

## Styling and assets
- Customize the background by replacing `images/bg.jpg`.
- Icons are taken from the API by default (OpenWeatherMap provides icon codes). You can replace or extend icons by mapping conditions in `script.js`.
- Input and send button are grouped in `.input-container` (flex). If the send button is not visible, check `.input-container` and `#send-btn` styles in `styles.css`.

## Development notes
- The input and send button are joined visually using border-radius on left and right and placed inside a flex container:
  - Input: `.input-container input`
  - Button: `.input-container button`
- The current design uses a glass-card style for `main .info-container` with backdrop-filter; if you need to support older browsers, remove or fallback those properties.

## Troubleshooting
- Send button not visible:
  - Ensure `#send-btn` exists in `index.html`.
  - Inspect CSS for conflicting selectors that might hide the button (display, visibility, opacity, or z-index).
- CORS / Network errors:
  - If using a direct browser fetch to OpenWeatherMap and you see CORS errors, verify the request URL and that the API endpoint supports browser calls. OpenWeatherMap does support public browser calls with an API key.
- Wrong data shown:
  - Make sure the city name is spelled correctly.
  - Check console for API errors (invalid API key, exceeded limits).

## Future enhancements (suggestions)
- Add 5-day forecast cards
- Persist last searched city in localStorage
- Add unit toggle (Celsius / Fahrenheit)
- Allow geolocation to fetch local weather
- Improve accessibility (ARIA labels, keyboard focus styles)

## Contribution
- Feel free to open issues, propose changes or create pull requests.
- For local changes: modify files, test in the browser and push your commits to your repository.

## License
- This project is provided as-is for development and learning. Add a license file (e.g., MIT) if you plan to distribute or publish publicly.

## Contact / Credits
- Built for educational/demo purposes.
- Icons and weather data courtesy of OpenWeatherMap (if used).

Enjoy developing and customizing the Weather Forecast App!
```// filepath: c:\xampp\htdocs\weather\README.md
# Weather Forecast App

A simple client-side weather forecast app that fetches current weather data for a given city and displays temperature, condition, humidity and a weather icon. The UI supports fetching by pressing Enter or clicking the send button inside the input field. Built with plain HTML, CSS and JavaScript so it runs easily on any static server or XAMPP.

## Features
- Search weather by city name
- Clickable send button or press Enter to fetch data
- Displays:
  - City name and date
  - Weather icon (from API)
  - Temperature
  - Condition description
  - Humidity
- Clean modern UI with customizable background and styles

## Requirements
- Modern web browser (Chrome, Edge, Firefox)
- XAMPP (optional) or any static web server. Project path used in examples: `c:\xampp\htdocs\weather`
- OpenWeatherMap API key (recommended) for production-quality data

## Installation / Setup
1. Clone or copy the project folder into your web server directory. Example with XAMPP:
   - Place the project folder at `c:\xampp\htdocs\weather`
2. Start Apache (and PHP if needed) from the XAMPP control panel.
3. Open the app in your browser:
   - http://localhost/weather

## Configuration (OpenWeatherMap)
1. Sign up at https://openweathermap.org and get an API key.
2. Open `script.js` and find the placeholder for the API key (usually a variable like `API_KEY` or similar).
3. Replace the placeholder string with your API key:
   ```js
   const API_KEY = "YOUR_OPENWEATHERMAP_API_KEY";
   ```
4. Save changes and reload the page.

Note: If you prefer not to use an API key locally, you can mock responses for development, but to get real icons and data you need the key.

## How to use the app
1. In the input box at the top, type the city name (e.g., "London").
2. Either:
   - Press Enter; or
   - Click the send button (paper-plane icon) located directly to the right of the input field.
3. The app will fetch and display current weather details in the main card:
   - City name
   - Date / day
   - Weather icon
   - Temperature
   - Weather description
   - Humidity

If nothing appears:
- Check the browser console (F12 → Console) for network or JavaScript errors.
- Confirm the API key is set correctly in `script.js`.
- Verify your network connection and that the OpenWeatherMap service is reachable.

## File structure
- index.html — main HTML
- styles.css — app styling (input container, weather card, icons, background)
- script.js — app logic and fetch requests to weather API
- images/
  - bg.jpg — background image
  - weather-icon.png — header/app logo (customizable)
- README.md — this file

## Styling and assets
- Customize the background by replacing `images/bg.jpg`.
- Icons are taken from the API by default (OpenWeatherMap provides icon codes). You can replace or extend icons by mapping conditions in `script.js`.
- Input and send button are grouped in `.input-container` (flex). If the send button is not visible, check `.input-container` and `#send-btn` styles in `styles.css`.

## Development notes
- The input and send button are joined visually using border-radius on left and right and placed inside a flex container:
  - Input: `.input-container input`
  - Button: `.input-container button`
- The current design uses a glass-card style for `main .info-container` with backdrop-filter; if you need to support older browsers, remove or fallback those properties.

## Troubleshooting
- Send button not visible:
  - Ensure `#send-btn` exists in `index.html`.
  - Inspect CSS for conflicting selectors that might hide the button (display, visibility, opacity, or z-index).
- CORS / Network errors:
  - If using a direct browser fetch to OpenWeatherMap and you see CORS errors, verify the request URL and that the API endpoint supports browser calls. OpenWeatherMap does support public browser calls with an API key.
- Wrong data shown:
  - Make sure the city name is spelled correctly.
  - Check console for API errors (invalid API key, exceeded limits).

## Future enhancements (suggestions)
- Add 5-day forecast cards
- Persist last searched city in localStorage
- Add unit toggle (Celsius / Fahrenheit)
- Allow geolocation to fetch local weather
- Improve accessibility (ARIA labels, keyboard focus styles)

## Contribution
- Feel free to open issues, propose changes or create pull requests.
- For local changes: modify files, test in the browser and push your commits to your repository.

## License
- This project is provided as-is for development and learning. Add a license file (e.g., MIT) if you plan to distribute or publish publicly.

## Contact / Credits
- Built for educational/demo purposes.
- Icons and weather data courtesy of OpenWeatherMap (if used).

Enjoy developing and customizing the Weather Forecast App!