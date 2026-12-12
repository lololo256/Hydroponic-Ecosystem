# Hydroponic Ecosystem

English | [ภาษาไทย](README.th.md)

**An ESP32-S3 controller that measures and corrects the water in a hydroponic farm, with a mobile app to monitor and control it from anywhere.**

The board reads pH, EC/TDS, water temperature and tank level, sends them to the cloud, and runs five pumps to keep the water inside the range the grower sets. This repository holds the whole system: firmware, circuit schematic, mobile app and sign-up server.

**[Download the Android app](https://lololo256.github.io/Hydroponic-Ecosystem/)** ·
[Firmware source](firmware/smart_water_farm_esp32/smart_water_farm_esp32.ino) ·
[Circuit schematic (PDF)](firmware/Schematic_Hydroponic.pdf) ·
[Project report (PDF)](https://lololo256.github.io/Hydroponic-Ecosystem/report/Hydroponic_Ecosystem_Report_TH.pdf) ·
[App source](Application/src) ·
[Server source](server)

| Home | Water quality | Automatic dosing | History |
| --- | --- | --- | --- |
| <img src="docs/images/app-home.png" width="200" alt="Home screen with pH, EC, TDS and temperature cards"> | <img src="docs/images/app-water-quality.png" width="200" alt="Water quality screen with target ranges"> | <img src="docs/images/app-auto-dosing.png" width="200" alt="Pump screen during an automatic dosing cycle"> | <img src="docs/images/app-history.png" width="200" alt="24-hour pH history chart"> |

<sub>The app interface is in Thai. These screenshots use our test board (FARM-TEST01), which sends simulated readings.</sub>

## What the board can do

| Capability | How it works |
| --- | --- |
| **Measure the water** | Reads pH, EC/TDS, temperature and main-tank level every 5 seconds. pH and TDS go through a 16-bit ADC, with a 9-sample median to reject noise. |
| **Dose automatically** | Checks the water every 5 minutes. If pH is out of range or EC is too low, it doses one pump at a time for 2 seconds each, circulates for 5 minutes, then measures again. |
| **Run pumps on command** | Drives 5 pumps: circulation, nutrient A, nutrient B, pH up and pH down. The app can start and stop each one remotely. |
| **Fail safe** | Every pump has its own timer cut-off. Chemical pumps stop after 10 seconds at most, only one pump runs at a time, and the circulation pump stops when the tank is low. |
| **Keep data when offline** | Logs one row per minute to flash while the cloud is unreachable, then uploads it with the original timestamps. Capacity is 200,000 rows, about 138 days. |
| **Pair with a phone** | Shows a QR code on its OLED. The app connects over Bluetooth LE, confirms a 6-digit code and sends the Wi-Fi details. Repeated wrong codes lock pairing for 5 minutes. |
| **Recover by itself** | Reconnects to Wi-Fi and MQTT with increasing delays, and a 20-second watchdog restarts the board if the firmware hangs. |
| **Report only real readings** | If a sensor is disconnected or its signal is unstable, the board leaves that value out and the app shows `--`. |

## What the app can do

- Show live readings, online status and history charts
- Switch between automatic and manual mode, and control each pump
- Set target ranges from built-in plant profiles, or look up other plants with Gemini using your own API key
- Send push notifications when a value is out of range, the tank is low or the board goes offline
- Restart the board and change its Wi-Fi

## How it works

```mermaid
flowchart LR
    S["Sensors: pH, EC/TDS, temperature, level"] --> B["ESP32-S3 board"]
    B --> P["5 pumps"]
    B <-->|"MQTT: telemetry and commands"| T["ThingsBoard Cloud"]
    T <-->|"REST API"| A["Mobile app"]
    A <-->|"Bluetooth LE: pairing and Wi-Fi setup"| B
    T -->|"Alerts via Firebase Cloud Messaging"| A
    A -->|"Sign-up only"| R["Node.js server on Render"]
    R -->|"Create account"| T
```

The dosing logic runs on the board itself, not in the cloud or on the phone.

## Hardware

| Part | Role | Connection |
| --- | --- | --- |
| ESP32-S3-WROOM-1 N16R8 | Main controller (16 MB flash, 8 MB PSRAM) | |
| ADS1115 | 16-bit ADC for the pH and TDS modules | I2C `0x48` |
| DS18B20 | Water temperature | GPIO39, 1-Wire |
| Float switch | Main-tank level | GPIO40 |
| 5 relays | Nutrient A, nutrient B, pH up, pH down, circulation | GPIO10 to GPIO14 |
| 128x64 OLED | QR code, readings and status | I2C `0x3C` |
| RGB LED | Board status | GPIO4 to GPIO6 |

## Tech stack

| Layer | Technology |
| --- | --- |
| Firmware | C++ (Arduino), MQTT, Bluetooth LE, FATFS |
| Cloud | ThingsBoard Cloud (telemetry, RPC, rule chains), Firebase Cloud Messaging |
| Mobile app | React 19, TypeScript, Vite, Tailwind CSS, Capacitor 8 |
| Server | Node.js, Express, hosted on Render |

## Run it yourself

**App** (a recent Node.js LTS version)

```bash
cd Application
npm install
npm run dev                             # open http://localhost:8443
npx tsx --test src/services/*.test.ts   # unit tests
```

For an Android build, run `npm run build && npx cap sync android`, then open `Application/android` in Android Studio.

**Server**

```bash
cd server
npm install
cp .env.example .env                    # add your ThingsBoard administrator account
npm start
node --test tests/accounts.test.js      # sign-up tests
```

**Firmware**

1. In `firmware/smart_water_farm_esp32`, copy `secrets.example.h` to `secrets.h` and add your ThingsBoard device token.
2. Open the sketch in Arduino IDE and select **ESP32S3 Dev Module**.
3. Use the board settings listed at the top of the `.ino` file, then upload.

## Repository structure

| Folder | Contents |
| --- | --- |
| [`firmware/`](firmware) | Board firmware, schematic and pH calibration tools |
| [`Application/`](Application) | Mobile app with Android and iOS projects |
| [`server/`](server) | Sign-up server |
| [`docs/`](docs) | Download page, APK file and project report |

The [firmware walkthrough](firmware/smart_water_farm_esp32/README.md) explains the code section by section (in Thai).

## Current limitations

- The nutrient and pH bottles have no level sensors. The app estimates what is left from pump run time.
- The board connects to ThingsBoard over MQTT without TLS. Adding TLS is the next security step.
- Only the Android app is published. The iOS project is included but has no release.

## Further reading

- [ESP32-S3 overview](https://www.espressif.com/en/products/socs/esp32-s3) (Espressif)
- [ADS1115 ADC](https://www.ti.com/product/ADS1115) (Texas Instruments)
- [ThingsBoard MQTT device API](https://thingsboard.io/docs/reference/mqtt-api/)
- [Capacitor documentation](https://capacitorjs.com/docs)

## Team

We built this project as second-year students at Sripatum University, Thailand: Phumiphat Suksai (ภูมิภัทร สุขใส), ภูมิพศิน รัตนวิจิตร and รัตนกร พูลถม.

The [full project report](https://lololo256.github.io/Hydroponic-Ecosystem/report/Hydroponic_Ecosystem_Report_TH.pdf) (PDF, 447 pages, in Thai with an English abstract) covers the design, testing and user manuals.

Contact: [@lololo256 on GitHub](https://github.com/lololo256)
