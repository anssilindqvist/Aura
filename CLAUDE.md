# CLAUDE.md - Aura ESP32 Weather Widget

## Project Overview

Aura is an ESP32-based weather display widget for **ESP32-2432S028R ILI9341** hardware (2.8" TFT LCD, also called "CYD" / Cheap Yellow Display). It shows current weather, 7-day and 7-hour forecasts using LVGL for the UI, with touchscreen settings, multilingual support, and night mode.

Complete project with 3D-printable case: https://makerworld.com/en/models/1382304-aura-smart-weather-forecast-display

## Critical Constraints

- **Hardware-only builds**: No Makefile, no CLI build tools, no PlatformIO. Compilation requires Arduino IDE with a physical ESP32 connected via USB.
- **No automated tests**: No unit tests, CI/CD, or simulators. All validation is manual on-device.
- **3MB app size limit**: Partition scheme is "Huge App (3MB No OTA/1MB SPIFFS)". Watch binary size when adding assets.
- **No API keys needed**: Uses free Open-Meteo APIs for weather and geocoding.

## Repository Structure

```
aura/
  weather.ino            # Main sketch - all application logic (~1,330 lines)
  translations.h         # Localized strings for 7 languages
  extract_unicode_chars.py  # Utility: find non-ASCII chars for font generation
  icon_*.c (x26)         # Small weather icons (~7KB each) for forecasts
  image_*.c (x26)        # Large weather images (~150KB each) for main display
  lv_font_montserrat_latin_*.c  # LVGL fonts: 12, 14, 16, 20, 42pt

TFT_eSPI/
  User_Setup.h           # Display driver pin config (ILI9341, SPI @ 55MHz)

lvgl/src/
  lv_conf.h              # LVGL config (RGB565, 130 DPI, Arduino tick source)
```

## Architecture

### Single-sketch design

All application logic lives in `aura/weather.ino`. There is no separate .h/.cpp split beyond `translations.h`. The sketch follows this flow:

1. `setup()` - Init hardware (SPI, touchscreen, backlight PWM), connect WiFi via captive portal, configure NTP, create LVGL UI, fetch initial weather
2. `loop()` - Run `lv_timer_handler()` and refresh weather every 10 minutes (`UPDATE_INTERVAL = 600000ms`)

### Key functions

| Function | Purpose |
|---|---|
| `create_ui()` | Builds main weather display (temp, icon, forecast sections, clock) |
| `fetch_and_update_weather()` | Calls Open-Meteo API, parses JSON, updates all UI elements |
| `create_settings_window()` | Settings modal: brightness, night mode, units, language, location, WiFi reset |
| `create_location_dialog()` | City search via geocoding API with results dropdown |
| `do_geocode_query()` | Calls Open-Meteo Geocoding API |
| `choose_image()` / `choose_icon()` | Maps WMO weather codes to image/icon assets (day/night variants) |
| `touchscreen_read()` | LVGL input driver callback for XPT2046 touch |
| `update_clock()` | 1-second LVGL timer callback; updates time display and checks night mode |
| `night_mode_should_be_active()` | Returns true between 10pm-6am |

### APIs

- **Weather**: `http://api.open-meteo.com/v1/forecast` - current, daily (7-day), hourly (7-hour)
- **Geocoding**: `https://geocoding-api.open-meteo.com/v1/search` - location search, up to 15 results
- **NTP**: `pool.ntp.org`, `time.nist.gov` - time sync with auto timezone from API offset

### Persistent settings (ESP32 NVS via Preferences library)

Keys: `latitude`, `longitude`, `location`, `useFahrenheit`, `use24Hour`, `useNightMode`, `language`, `brightness`

## Required Libraries (exact versions)

| Library | Version | Purpose |
|---|---|---|
| ArduinoJson | 7.4.1 | JSON parsing |
| HttpClient | 2.2.0 | HTTP requests |
| TFT_eSPI | 2.5.43_ | ILI9341 display driver |
| WifiManager | 2.0.17 | Captive portal WiFi setup |
| XPT2046_Touchscreen | 1.4 | Touchscreen input |
| lvgl | 9.2.2 | UI framework |

## Hardware Pin Map

| Signal | GPIO |
|---|---|
| TFT MISO | 12 |
| TFT MOSI | 13 |
| TFT SCLK | 14 |
| TFT CS | 15 |
| TFT DC | 2 |
| Touch CS | 33 |
| Touch IRQ | 36 |
| Touch MOSI | 32 |
| Touch MISO | 39 |
| Touch CLK | 25 |
| Backlight | 21 (PWM) |

## Coding Conventions

### Naming patterns
- `lbl_*` - LVGL label objects
- `img_*` - LVGL image objects
- `box_*` - LVGL container objects
- `btn_*` - LVGL button objects
- `use_*` - boolean preference flags
- `*_cb` / `*_event_handler` - callback functions
- `strings->` - access to current locale's text
- `get_font_*()` - font accessor functions

### Style rules
- Colors as hex: `lv_color_hex(0xRRGGBB)` or LVGL palette constants
- LVGL event pattern: `lv_event_get_target(e)`, `lv_event_get_user_data(e)`
- Static variables for UI objects that persist across function calls
- `#define` constants in UPPER_SNAKE_CASE at top of file
- All user-facing strings go in `translations.h`, never hardcoded in weather.ino

### Memory
- JSON documents use pre-allocated sizes: 8KB for geocoding, 32KB for weather
- Draw buffer is 10% of screen area: `SCREEN_WIDTH * SCREEN_HEIGHT / 10`
- LVGL manages its own memory pool (configured in lv_conf.h)
- Use `PROGMEM` for new static data when possible

## Common Tasks

### Adding a new language
1. Add entry to `enum Language` in `translations.h`
2. Create a new `static const LocalizedStrings strings_xx = { ... }` struct with all fields
3. Update `get_strings()` switch/case in `weather.ino` to return the new struct
4. Add the language name to the dropdown options string in `create_settings_window()`
5. Run `python3 aura/extract_unicode_chars.py aura/translations.h` to check for new Unicode chars
6. If new characters are needed, regenerate LVGL fonts with the expanded character set

### Adding a weather condition
1. Add new `LV_IMAGE_DECLARE()` for the asset at the top of weather.ino
2. Add the WMO code mapping in `choose_image()` (large) and `choose_icon()` (small)
3. Provide both day and night variants where applicable

### Modifying UI layout
- All layout is in `create_ui()` and related `create_*` functions
- Screen is 240x320 pixels, portrait orientation
- LVGL flex layout is used for forecast rows
- Fonts available: 12, 14, 16, 20, 42pt Montserrat Latin

### Changing display/touch hardware
- Edit `TFT_eSPI/User_Setup.h` for display driver and pin config
- Edit pin `#define` constants at top of weather.ino for touch pins
- Copy updated `User_Setup.h` to Arduino libraries folder before compiling

## Build & Flash (Arduino IDE only)

1. Board: "ESP32 Dev Module"
2. Partition Scheme: "Huge App (3MB No OTA/1MB SPIFFS)"
3. Copy `TFT_eSPI/User_Setup.h` to `~/Documents/Arduino/libraries/TFT_eSPI/User_Setup.h`
4. Copy `lvgl/src/lv_conf.h` to `~/Documents/Arduino/libraries/lvgl/src/lv_conf.h`
5. Copy `aura/` folder to `~/Documents/Arduino/aura/`
6. Open `weather.ino` in Arduino IDE, click Verify (~2-3 min), then Upload (~1-2 min)
7. Serial monitor at 115200 baud for debug output

## Debugging Tips

- Serial output at 115200 baud shows WiFi status, API responses, memory info
- Blank display: check `User_Setup.h` pin mapping and SPI frequency
- Touch not responding: verify XPT2046 pin defines and SPI bus (VSPI)
- Weather not updating: check WiFi connectivity and serial output for HTTP errors
- Build too large: audit image assets (each `image_*.c` is ~150KB)

## License

Code (`weather.ino`) is GPL 3.0. Weather icons have separate licensing - see README.md credits.
