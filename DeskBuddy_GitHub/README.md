# DeskBuddy Robot

A small ESP32-C3-based desktop companion robot with animated OLED eyes, expressive moods, sound effects, Wi-Fi connectivity, and a browser-based control dashboard.

The firmware also includes clock, weather, status, alarm, stopwatch/countdown, notification, and OTA-update functionality. The dashboard communicates with the robot over a WebSocket connection on the local network.

## Project preview

- **Firmware:** `firmware/DeskBuddy.ino`
- **Web dashboard:** `dashboard/index.html`
- **Project overview:** `docs/Project_Overview.pdf`
- **Presentation:** `docs/Project_Presentation.pptx`
- **Demo video:** `media/demo.mp4`

## Features

- Animated OLED eyes with blinking and directional-looking behavior.
- Multiple expressions and moods, including happy, excited, sad, surprised, sleepy, angry, love, curious, proud, and scared.
- Buzzer sound effects for moods, notifications, alarms, and interface actions.
- Wi-Fi setup through WiFiManager.
- Browser dashboard for remote interaction over WebSockets.
- Clock synchronization using NTP.
- Current weather retrieval using the Open-Meteo API.
- OLED pages for eyes, clock, weather, statistics, and Wi-Fi information.
- Touch input, sleep behavior, volume settings, and EEPROM persistence.
- Alarm, stopwatch, countdown, and notification/event features.
- OTA firmware update support.

## Hardware

The project presentation lists the following main components:

| Component | Purpose |
|---|---|
| ESP32-C3 Super Mini | Main microcontroller |
| 1.3-inch OLED display | Robot expressions and information |
| Buzzer | Sound effects and alerts |
| TTP223 touch sensor | Touch input |
| 3.7 V battery | Portable power |
| Battery charging module | Battery charging |

> Check the exact pinout and electrical requirements of your specific board and modules before wiring. The firmware currently defines SDA on GPIO 9, SCL on GPIO 8, buzzer output on GPIO 6, and touch input on GPIO 3.

## Software requirements

- Arduino IDE
- ESP32 board support package
- A compatible ESP32-C3 board
- The following Arduino libraries:
  - Adafruit GFX Library
  - Adafruit SSD1306
  - ArduinoJson
  - WiFiManager
  - WebSockets (WebSocketsServer)

The firmware also uses ESP32/core libraries such as `WiFi`, `HTTPClient`, `WebServer`, `ArduinoOTA`, `Update`, `EEPROM`, and `Wire`.

Install the external libraries using **Arduino IDE → Library Manager**. Make sure the ESP32 board package is installed and select the correct ESP32-C3 board and upload settings for your hardware.

## Getting started

### 1. Prepare the firmware

1. Open `firmware/DeskBuddy.ino` in Arduino IDE.
2. Install the required libraries listed above.
3. Select the correct ESP32-C3 board and COM port.
4. Review the pin definitions near the top of the sketch and adjust them if your wiring differs.
5. Upload the firmware to the board.

### 2. Connect the robot to Wi-Fi

1. Power on the robot.
2. On first setup, the device starts a Wi-Fi access point named `EMO_ROBOT_SETUP`.
3. Connect to that network from a phone or computer.
4. Follow the WiFiManager captive-portal instructions to select your Wi-Fi network.
5. Once connected, the robot displays its local IP address on the OLED screen.

### 3. Open the dashboard

1. Open `dashboard/index.html` in a modern web browser.
2. Enter the robot's local IP address in the dashboard connection field.
3. Connect. The dashboard uses `ws://<ROBOT_IP>:81` to communicate with the firmware.
4. Keep the computer/phone and robot on the same local network.

The dashboard is a standalone HTML file; no build step or web server is required for basic local use.

## Network services

| Service | Port | Purpose |
|---|---:|---|
| WebSocket server | `81` | Dashboard commands and robot communication |
| HTTP server | `80` | OTA update endpoint |

The firmware fetches weather information from Open-Meteo and synchronizes time using public NTP servers. The default weather coordinates in the sketch are set to Cairo; update `WX_LAT`, `WX_LON`, and the timezone offset if you are using the robot elsewhere.

## Security notes

- **Change the default OTA password** in the firmware before using the device on a network you do not fully trust. The current source contains a default password.
- Use the robot only on a trusted local network. The dashboard's WebSocket connection is not encrypted (`ws://`).
- Do not expose the device's HTTP or WebSocket ports directly to the public internet.
- Review Wi-Fi, OTA, and update settings before sharing a production build.

## Repository structure

```text
DeskBuddy/
├── firmware/
│   └── DeskBuddy.ino
├── dashboard/
│   └── index.html
├── docs/
│   ├── Project_Overview.pdf
│   └── Project_Presentation.pptx
├── media/
│   └── demo.mp4
├── .gitignore
└── README.md
```

## Notes and limitations

- Weather and time features require internet access.
- The weather location and timezone are configured in the firmware source.
- Hardware wiring diagrams and a complete bill of materials are not included in this repository yet; confirm connections against your actual modules.
- Features and behavior may depend on the ESP32 Arduino core and library versions installed in Arduino IDE.

## Contributors

Project team:

- Adam Mohamed Nabil
- Abdullah Nader Elsayde
- Abdelrahman Ahmed Saleh
- Mahmoud Youssef Ibrahim
- Yasser Khaled Elsayed

## License

No license has been specified for this project. Unless a license is added, the repository remains under the default copyright restrictions.
