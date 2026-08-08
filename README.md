# 🌤 Python Weather Dashboard

A simple and user-friendly **Python Weather Dashboard** built with **Tkinter**.
The application displays current weather information, automatically detects the user's city, provides a 5-day forecast, and allows users to search for weather information for any city.


## 📌 Features

* 🌍 **Automatic Location Detection**

  * Detects the current city automatically using the location module.

* 🌡 **Current Weather**

  * Temperature
  * Weather condition
  * Humidity
  * Wind speed
  * Atmospheric pressure

* 🌅 **Sunrise & Sunset**

  * Displays local sunrise and sunset times.

* 📅 **Date & Time**

  * Shows the current date.
  * Live digital clock updates every second.

* 📅 **5-Day Forecast**

  * Displays upcoming forecast information.

* 🔍 **City Search**

  * Search for weather information by entering any city name.

* 🎨 **Blue Theme**

  * Uses a custom blue background theme through `theme.py`.

* 🖥️ **Resizable Window**

  * Dashboard window can be resized using the maximize/restore controls.

* 🧩 **Modular Project Structure**

  * Weather, forecast, location, search, theme, and utility functions are separated into different Python files.

---

## 🖼️ Dashboard

The application provides a simple dashboard containing:

🌤 Python Weather Dashboard

        [       Lucknow       ]

             🔍 Search

📍 City : Lucknow
🌡 Temperature : 30 °C
☁ Condition : Clear Sky
💧 Humidity : 60 %
🌬 Wind : 3.5 m/s
📊 Pressure : 1008 hPa
🌅 Sunrise : 05:30 AM
🌇 Sunset : 06:45 PM

📅 5-Day Forecast

2026-08-08 12:00:00 | 30°C | Clear
2026-08-08 15:00:00 | 31°C | Clouds
2026-08-08 18:00:00 | 29°C | Clear


## 🛠️ Technologies Used

| Technology        | Purpose                   |
| ----------------- | ------------------------- |
| 🐍 Python         | Main programming language |
| 🖼️ Tkinter       | Graphical User Interface  |
| 🌐 Weather API    | Weather data              |
| 📍 Geolocation    | Detect current city       |
| 🧩 Python Modules | Project organization      |

---

## 📂 Project Structure

```text
Python-Weather-Dashboard/
│
├── main.py
├── weather.py
├── forecast.py
├── location.py
├── search.py
├── theme.py
├── utils.py
│
│
├── README.md

```



## 📄 File Description

### `main.py`

The main application file.

It is responsible for:

* Creating the Tkinter window
* Creating the dashboard UI
* Displaying weather information
* Displaying the forecast
* Handling the search button
* Updating the live clock



### `weather.py`

Handles retrieving the **current weather information**.

## Example:

```python
weather = get_weather(city)
```

The weather data contains information such as:

```text
City
Temperature
Weather condition
Humidity
Wind
Pressure
Sunrise
Sunset
```

---

### `forecast.py`

Handles retrieving forecast information.

Example:

```python
forecast = get_forecast(city)
```

The forecast data is used to display upcoming weather information in the dashboard.

---

### `location.py`

Handles automatic city detection.

Example:

```python
city = get_current_city()
```

The detected city is then used to retrieve the current weather.

---

### `search.py`

Handles weather searches for user-entered cities.

Example:

```python
weather, forecast = search_city(city)
```

---

### `theme.py`

Contains the dashboard theme functions.

Example:

```python
def blue_theme(root):
    root.configure(bg="#D6EAF8")
```

The theme can be applied to the main window using:

```python
blue_theme(root)
```

---

### `utils.py`

Contains utility functions used throughout the application.

Examples:

```python
format_time()
current_date()
current_time()
```

These functions handle:

* Time formatting
* Current date
* Current time

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Python-Weather-Dashboard.git
```

Move into the project directory:

```bash
cd Python-Weather-Dashboard
```

---

### 2. Install Python

Make sure Python 3.x is installed.

Check your Python version:

```bash
python --version
```

or:

```bash
python3 --version
```

---

### 3. Install Required Packages

If your project uses external packages such as `requests` and `geocoder`, install them with:

pip install requests geocoder
```

## 🔑 API Configuration

This project requires weather data from a weather API.

For example, if you are using the **OpenWeather API**, create an API key and configure it inside your weather-related Python module.

Your API key should **not be uploaded directly to GitHub**.

### Recommended

Create a separate configuration file or use an environment variable.

Example:

```python
import os

API_KEY = os.getenv("OPENWEATHER_API_KEY")
```

Then set the API key in your system environment.

---

## ▶️ How to Run

After installing the dependencies, run:

```bash
python main.py
```

The Weather Dashboard window should open.

---

## 🔍 How to Search Weather

1. Open the application.
2. Enter a city name in the search box.
3. Click the **🔍 Search** button.
4. The application retrieves the weather information.
5. The dashboard updates with the selected city's weather.

Example:

```text
Delhi
Lucknow
Mumbai
London
New York
Tokyo
```

---

## 🕒 Live Clock

The dashboard includes a live clock.

The following function updates the clock every second:

```python
def update_clock():
    clock.config(text="🕒 " + current_time())
    root.after(1000, update_clock)
```

This allows the displayed time to update automatically without restarting the application.

---

## 📅 Forecast

The dashboard displays forecast information using the forecast data returned by the weather API.

The application currently displays the first five forecast entries:

```python
for item in forecast["list"][:5]:
```

Each entry displays:

```text
Date & Time
Temperature
Weather Condition
```

---

## 🎨 Theme

The project uses a custom blue background theme.

The theme is defined in:

```text
theme.py
```

Example:

```python
def blue_theme(root):
    root.configure(bg="#D6EAF8")
```

It is applied in `main.py`:

```python
blue_theme(root)
```

---

## ❗ Error Handling

The application handles invalid city searches.

If a city cannot be found, the dashboard displays:

```text
❌ City not found!
```

The search function uses exception handling:

```python
try:
    weather, forecast = search_city(city)
    display_weather(weather, forecast)

except Exception:
    cityLabel.config(text="❌ City not found!")
```

---

## 🚀 Future Improvements

Possible improvements for future versions:

* 🌙 Dark Mode
* ☀️ Light Mode
* 🌤 Weather Icons
* 📊 Weather Charts
* 🕐 Hourly Forecast
* 🌡 Feels-Like Temperature
* 🌧 Rain Probability
* 💨 Wind Direction
* 📱 Responsive UI
* 🔄 Refresh Weather Button
* 📍 Better GPS-based Location Detection
* 💾 Save Favorite Cities
* 🌐 Multiple Weather API Support
* 🎨 Modern CustomTkinter interface
* 📦 Build Windows `.exe` application

---

## 🧪 Example Workflow

Application Starts
       ↓
Detect Current City
       ↓
Get Current Weather
       ↓
Get Forecast
       ↓
Create Dashboard
       ↓
Display Weather
       ↓
Start Live Clock
       ↓
User Searches City
       ↓
Get New Weather Data
       ↓
Update Dashboard
```

---

## 🔐 Security

Never upload your API key to a public GitHub repository.

Avoid writing:

```python
API_KEY = "your-secret-api-key"
```

Instead, use environment variables or a `.env` file.

If using `.env`, add it to `.gitignore`:

```text
.env
```

---



## 🤝 Contributing

Contributions are welcome!

To contribute:

1. Fork the repository.
2. Create a new branch.

```bash
git checkout -b feature/new-feature
```

3. Make your changes.
4. Commit your changes.

```bash
git commit -m "Add new weather feature"
```

5. Push the branch.

```bash
git push origin feature/new-feature
```

6. Create a Pull Request.

---


## 👨‍💻 Author

**Shiv Sundar Maurya**

Python Weather Dashboard Project

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub!

---

### 🌤 Built with Python & Tkinter

```text
Python 🐍 + Tkinter 🖥️ + Weather API 🌐
                 =
       Weather Dashboard 🌤
```
