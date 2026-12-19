# Smart Study Helper 🌌

An ESP32-based smart desktop assistant designed to create a better study environment. It combines environmental monitoring, timekeeping, and an interactive display in a custom 3D-printed enclosure.

The device monitors temperature, humidity, atmospheric pressure, and ambient light. It also provides an RTC-based clock and a joystick-controlled TFT interface.

---

## 1. Features

- 🌡️ **Environmental Monitoring:** Measures temperature, humidity, and atmospheric pressure using the BME280.
- 💡 **Light Monitoring:** Measures ambient light intensity in lux using the BH1750.
- 🕒 **Real-Time Clock:** Keeps track of time and date using the DS3231 RTC.
- 🕹️ **Interactive Interface:** Navigate the interface using a two-axis joystick.
- 🖥️ **TFT Display:** Displays sensor readings and device information on a 1.8-inch color display.
- 🛠️ **Custom 3D Design:** A custom-designed enclosure created in Autodesk Fusion 360.

## 2. Hardware Requirements

You will need the following components to reproduce this project.

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 DevKit V1 | 1 | Main microcontroller |
| BME280 | 1 | Temperature, humidity and pressure |
| BH1750 | 1 | Ambient light measurement |
| DS3231 RTC (ZS-042 module) | 1 | Real-time clock |
| KY-023 Joystick | 1 | User input and navigation |
| ST7735 1.8-inch TFT | 1 | Graphical display |
| Jumper wires | As needed | Electrical connections |
| Breadboard / prototyping board | 1 | Circuit assembly |
| USB cable | 1 | Programming and power |
| CR2032 battery | 1 | RTC backup power |
| 3D-printed enclosure | 1 | Project housing |

**Important:** Check the RTC chip on your ZS-042 board before purchasing. This project uses the DS3231-compatible version.

## 3. Wiring and Pin Configuration

### 3.1 ESP32 and I2C Devices

The BME280, BH1750, and RTC communicate with the ESP32 through the I2C protocol.

All three devices share the same SDA and SCL connections.

| ESP32 Pin | Connected Component | Component Pin |
|---|---|---|
| 3.3V | BME280 | VCC |
| GND | BME280 | GND |
| GPIO 21 | BME280 | SDA |
| GPIO 22 | BME280 | SCL |
| 3.3V | BH1750 | VCC |
| GND | BH1750 | GND |
| GPIO 21 | BH1750 | SDA |
| GPIO 22 | BH1750 | SCL |
| 3.3V | RTC | VCC |
| GND | RTC | GND |
| GPIO 21 | RTC | SDA |
| GPIO 22 | RTC | SCL |

### 3.2 Joystick KY-023

The joystick uses two analog signals and one digital button signal.

| Joystick Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| VRx | GPIO 34 |
| VRy | GPIO 35 |
| SW | GPIO 27 |

GPIO 34 and GPIO 35 are used to read the horizontal and vertical joystick positions.

GPIO 27 detects joystick button presses.

### 3.3 TFT Display (ST7735)

The TFT display communicates with the ESP32 using SPI.

Connect the display according to the pin definitions in the Arduino sketch and the labels printed on your particular display module.

| Display Pin | Function |
|---|---|
| GND | Ground |
| VCC | Power |
| SCL | SPI Clock (SCK) |
| SDA | SPI Data (MOSI) |
| RES | Reset |
| DC | Data / Command |
| CS | Chip Select |
| BL | Backlight |

**Note:** The exact GPIO assignments for the TFT control pins depend on the project configuration. Check the source code before connecting them. Do not confuse the TFT's SPI SCL/SDA labels with the I2C SCL/SDA connections.

### 3.4 Electrical Safety

- Use 3.3V-compatible connections for the ESP32 GPIO and sensor signals.
- Check the power requirements of your display module before connecting it.
- Double-check VCC and GND before powering the circuit.
- Avoid connecting 5V signals directly to ESP32 GPIO pins.
- Use a suitable power supply for the complete system.

## 4. Software Requirements

The project was developed using the following programs:

| Software | Purpose |
|---|---|
| Arduino IDE | ESP32 programming and code compilation |
| Autodesk Fusion 360 | 3D modeling and enclosure design |
| Adobe Photoshop | Creating and editing wiring diagrams and project visuals |

### 4.1 Arduino IDE

Download Arduino IDE:

https://www.arduino.cc/en/software

Install the ESP32 board package:

1. Open Arduino IDE.
2. Navigate to File → Preferences.
3. Add the official Espressif ESP32 board manager URL to Additional Boards Manager URLs.
4. Open Tools → Board → Boards Manager.
5. Search for ESP32.
6. Install the Espressif Systems ESP32 package.
7. Select ESP32 Dev Module (or the matching ESP32 DevKit V1 board).

Official instructions:

https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html

### 4.2 Required Arduino Libraries

Open Arduino IDE → Sketch → Include Library → Manage Libraries.

Search for and install the following libraries:

| Library | Purpose |
|---|---|
| Adafruit BME280 Library | BME280 sensor communication |
| Adafruit Unified Sensor | Common sensor interface |
| BH1750 | BH1750 light sensor |
| Adafruit GFX Library | Graphics and text rendering |
| Adafruit ST7735 and ST7789 Library | TFT display control |
| RTClib by Adafruit | RTC communication |

Some libraries require additional dependencies. Install them when Arduino IDE requests them.

### 4.3 Autodesk Fusion 360

Download:

https://www.autodesk.com/products/fusion-360

Used for:
- Designing the project enclosure.
- Creating component holders and mounting structures.
- Preparing 3D models for printing.
- Exporting STL files.

### 4.4 Adobe Photoshop

Download:

https://www.adobe.com/products/photoshop.html

Used for:
- Creating wiring diagrams.
- Editing project images.
- Preparing visual documentation.

## 5. Installation and Setup

1. Download or clone this repository.
2. Assemble the electronic components according to the wiring tables.
3. Install Arduino IDE and the required libraries.
4. Install the ESP32 board package.
5. Open the project Arduino sketch from the `src` folder.
6. Check the GPIO definitions against your physical wiring.
7. Connect the ESP32 to your computer using USB.
8. Select the correct board and COM port.
9. Upload the code.
10. Verify that the sensors and display are working correctly.

## 6. Repository Structure

```text
smart-study-helper/
│
├── src/
│   └── main.ino
│
├── hardware/
│   └── wiring-diagram.png
│
├── 3d-models/
│   └── enclosure.step
│
├── images/
│   ├── project-front.jpg
│   ├── project-back.jpg
│   └── interface.jpg
│
├── documentation
└── README.md
```

Some example filenames may differ from the actual files included in the repository.

## 7. How It Works

The ESP32 acts as the central controller.

- The BME280 collects environmental measurements.
- The BH1750 measures ambient illumination.
- The DS3231 maintains the current time and date.
- The joystick provides navigation commands.
- The TFT displays the information and interface.

The sensors communicate through I2C, while the TFT uses SPI. The ESP32 processes the received data and controls the user interface.

## 8. Future Improvements

Possible future developments include:

- Improved graphical interface.
- Pomodoro study timer.
- Study statistics and tracking.
- Additional study environment analysis.
- Improved enclosure and internal cable management.

## 9. License

This project is available for personal, educational, and non-commercial use only.

Commercial use requires prior written permission from the author.

See the [LICENSE](LICENSE) file for complete terms.

## 10. Author

**Allohyorbek Ortiqov**

Mechanical Engineering Student  
New Uzbekistan University

GitHub: https://github.com/Ortiqov-Allohyorbek

---

If you find this project useful for learning or personal experimentation, feel free to explore the repository and build your own version!