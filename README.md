# FermCommander
FermCommander is a portable, battery‑powered ESP32‑C6 fermentation monitor with a 2.4'' ILI9341 display, Home Assistant integration, smart sleep modes, live temperature/SG data, and dynamic UI. 

# Features
- ESP32‑C6 powered, ultra‑low‑energy design 
- 2.4" ILI9341 TFT display with custom UI
- Battery‑powered with smart sleep modes
- Automatic backlight timeout with wake‑on‑shake
- Home Assistant integration (temperature, gravity, ABV, power, door sensor, etc.)
- Dynamic battery icon with real voltage measurement
- WiFi power‑saving (LIGHT_SLEEP) for long runtime
- Custom icons + fonts for a polished interface
- Fermentation‑aware UI
  * Active fermentation → detailed view
  * Idle → large clock + chamber temperature

# Display UI
- Active Fermentation Mode
  * Beer tem1perature
  * Chamber temperature
  * Target temperature
  * Gravity + OG
  * ABV
  * Days running
  * Power usage
  * Door state
  * Status icons (cooling/heating/idle, battery, WiFi, HA connection)
- Idle Mode
  * Large digital clock
  * Chamber temperature
  * Status icons

# Battery Monitoring
- Real LiPo voltage measurement via ADC + resistor divider
- Calibrated multiplier for accurate readings
- Dynamic battery icons (100/80/50/20/10%)
- Optional charging detection (if CHRG/STD pins connected)

# Home Assistant Integration
Reads data directly from HA:
* Beer temperature
* Chamber temperature
* Gravity
* ABV
* Power usage
* Door sensor
* Fermentation active flag
* Target temperature
* Batch name
Time sync is also provided by Home Assistant.

# Hardware
- ESP32‑C6 DevKit
- ILI9341 240×320 TFT (SPI)
- HW‑373 / TP4056 LiPo charger
- 3.7V LiPo battery
- 3.3V LDO regulator
- Resistor divider for battery sensing
- Wake sensor (tilt/shake switch)

# Power Management
- WiFi LIGHT_SLEEP mode
- Display backlight auto‑off after 30s
- Wake on shake
- Minimal idle consumption for long battery life

# Repository Structure
/esphome

  fermcommander.yaml
  
/icons

  *.png
  
/fonts

  trebuc.ttf
  
/3dprints

  *.stl
  
README.md

LICENSE

# Installation
Copy the ESPHome config into your ESPHome folder, adjust secrets (WiFi, API key, OTA password), flash to ESP32‑C6, add to Home Assistant

# Roadmap
- Charging detection via CHRG/STD pins
- Optional animations
- Multi‑page UI
- MQTT mode

# Contributing
Feature ideas are welcome. Homebrewers helping homebrewers — that’s the spirit.

# License
MIT License — free to use, modify, and share.
