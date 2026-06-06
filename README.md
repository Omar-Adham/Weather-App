# Weather App

A simple desktop weather application built with **PyQt5**. Enter a city name and get the
current temperature, a weather emoji, and a short description, powered by the
[OpenWeatherMap API](https://openweathermap.org/api).

![Weather icon](weather_icon.png)

## Features

- Clean, fixed-size GUI built with PyQt5
- Search weather by city name
- Temperature displayed in Fahrenheit
- Weather condition shown with a matching emoji (☀️, 🌧️, ❄️, ⛈, etc.)
- Friendly error messages for invalid input, network issues, and API errors
- Press **Enter** or click **Get Weather** to search

## Requirements

- Python 3.13 (works on 3.10+ thanks to the `match` statement)
- See [requirements.txt](requirements.txt):
  - `PyQt5`
  - `requests`
  - `python-dotenv`

## Installation

```powershell
# (Optional) create and activate a virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## API Key

The app reads your OpenWeatherMap API key from an environment variable, so no
secret is stored in the code.

1. Sign up for a free key at [openweathermap.org](https://openweathermap.org/api).
2. Copy [.env.example](.env.example) to a new file named `.env`.
3. Put your key in it:

   ```
   OPENWEATHER_API_KEY=your_actual_key_here
   ```

The `.env` file is git-ignored, so your key never gets committed.

## Usage

```powershell
python weather_app.py
```

1. Type a city name (e.g. `New York`) into the input box.
2. Press **Enter** or click **Get Weather**.
3. The temperature, emoji, and description will appear.

## Building a Standalone Executable

The project includes a [PyInstaller](https://pyinstaller.org/) spec file
([WeatherApp.spec](WeatherApp.spec)) for creating a Windows `.exe`:

```powershell
pip install pyinstaller
pyinstaller WeatherApp.spec
```

The built executable will be placed in the `dist/` folder as `WeatherApp.exe`.

## Project Structure

```
Weather app/
├── weather_app.py      # Main application
├── weather_icon.ico    # App / window icon
├── weather_icon.png    # Icon (PNG version)
├── WeatherApp.spec     # PyInstaller build spec
├── requirements.txt    # Python dependencies
├── .env.example        # Template for your API key
├── .gitignore
└── README.md
```
