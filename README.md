# 🌦️ Air Quality & Weather Dashboard (No external modules)
# Works on Programiz / SDG 13 & 11
# Using urllib instead of requests

import urllib.request
import json

API_KEY = "your_openweather_api_key"   # Replace with your API key
CITY = "Chennai"                       # Change city name if needed

try:
    # Weather data
    weather_url = f"https://api.openweathermap.org/data/2.5/weather?q={CITY}&appid={API_KEY}&units=metric"
    with urllib.request.urlopen(weather_url) as response:
        weather_data = json.loads(response.read())

    # Get coordinates
    lat = weather_data['coord']['lat']
    lon = weather_data['coord']['lon']

    # Air Quality data
    air_url = f"https://api.openweathermap.org/data/2.5/air_pollution?lat={lat}&lon={lon}&appid={API_KEY}"
    with urllib.request.urlopen(air_url) as response:
        air_data = json.loads(response.read())

    # Extract key values
    temperature = weather_data['main']['temp']
    humidity = weather_data['main']['humidity']
    weather_desc = weather_data['weather'][0]['description'].capitalize()

    aqi = air_data['list'][0]['main']['aqi']
    aqi_level = {
        1: "Good",
        2: "Fair",
        3: "Moderate",
        4: "Poor",
        5: "Very Poor"
    }.get(aqi, "Unknown")

    # Display
    print("\n🌏 AIR QUALITY & WEATHER DASHBOARD 🌦️")
    print("------------------------------------")
    print(f"City: {CITY}")
    print(f"Temperature: {temperature}°C")
    print(f"Humidity: {humidity}%")
    print(f"Weather: {weather_desc}")
    print(f"Air Quality Index (AQI): {aqi} ({aqi_level})")
    print("------------------------------------")
    print("SDG 13: Climate Action | SDG 11: Sustainable Cities & Communities\n")

except Exception as e:
    print("⚠️ Error:", str(e))
