# 🏠 BCA152 Smart Home with ESP32, FreeRTOS and ESP RainMaker

![ESP32](https://img.shields.io/badge/ESP32-DevKit%20V1-blue)
![ESP32-S3](https://img.shields.io/badge/ESP32--S3-N16R8-blue)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-6.0.1-red)
![RainMaker](https://img.shields.io/badge/ESP%20RainMaker-v2.1.0-green)
![PlatformIO](https://img.shields.io/badge/PlatformIO-ready-orange)
![Unit tests](https://img.shields.io/badge/unit%20tests-21%20passing-brightgreen)
![cppcheck](https://img.shields.io/badge/cppcheck-no%20defects-brightgreen)

> A two-device smart home: a **Smart Switch** you can control by button, phone or voice, and a **Multisensor** that watches temperature, humidity and light. Both run FreeRTOS, talk to the cloud, and can be updated over the air (OTA).

</div>

---
## 📌 Project Overview

This project is my Smart Home laboratory for BCA152. I based it on Chapter 9 of *Developing IoT Projects with ESP32, 2nd Edition* (Packt), but I made some changes to match the hardware I had available.

The project consists of two devices:

| Device | Board | Description |
|---|---|---|
| 🔌 **Smart Switch** | ESP32 DevKit V1 | Controls a relay through a button, the RainMaker app, Alexa and other smart home features |
| 🌡️ **Multisensor** | ESP32-S3 N16R8 | Monitors temperature, humidity and light, with a warning for high humidity |

Both devices connect to Wi-Fi, talk to ESP RainMaker over MQTT, and can be updated over the air (OTA).

I documented the development process through Git commits, including the changes and fixes I made along the way. More details about these are available in [docs/lab-notes.md](docs/lab-notes.md).

---
## ✨ Features

**🔌 Smart Switch**
- Relay control through the BOOT button, app, Alexa, schedules, scenes and automations
- Button debounce to prevent multiple toggles from a single press
- LED indicator for relay status
- OTA firmware updates through RainMaker

**🌡️ Multisensor**
- Temperature and humidity readings from DHT11, and light readings from LDR
- Sends sensor data to the app every 5 seconds
- Humidity monitoring using a state machine (INIT, NORMAL, WARNING, FAULT)
- Detects DHT11 reading failures
- OTA firmware updates through RainMaker

**✅ Both Devices**
- 21 unit tests and cppcheck analysis
- Alexa integration for both devices

---
## 🎯 Learning Objectives

Through this project, I aimed to:

- Organize code into FreeRTOS tasks and use queues, mutexes and event groups for communication
- Read temperature, humidity and light sensors using the ESP32
- Implement and test a state machine without requiring hardware
- Connect devices to ESP RainMaker and control them through a phone and Alexa
- Perform OTA firmware updates
- Practice Git through commits, branches and merges
- Check code quality using unit tests and cppcheck

---
## 🏗️ System Architecture

Both devices connect to ESP RainMaker through Wi-Fi and MQTT. The cloud also handles OTA firmware updates.

```mermaid
flowchart TD
    A["RainMaker App"] 
    B["Alexa"]
    C["ESP RainMaker Cloud"]

    D["Smart Switch<br/>ESP32 DevKit V1<br/>Relay, LED, BOOT Button"]
    E["Multisensor<br/>ESP32-S3 N16R8<br/>DHT11, LDR"]

    D <-->|"Wi-Fi / MQTT"| C
    E <-->|"Wi-Fi / MQTT"| C
    A <-->|"Control / Monitoring"| C
    B <-->|"Voice Control"| C

    C -.->|"OTA Updates"| D
    C -.->|"OTA Updates"| E
```

> Note: The devices do not communicate directly with each other. ESP RainMaker connects them through the cloud, allowing automations to use sensor readings to control the Smart Switch.

---
## ⚙️ FreeRTOS Architecture

| FreeRTOS Feature | 🔌 Smart Switch | 🌡️ Multisensor |
|---|---|---|
| Tasks | `button_task`, `relay_task` | `dht_task`, `ldr_task`, `report_task`, `state_task` |
| Queue | Relay control events (toggle, on, off) | Sensor readings |
| Mutex | Protects serial output | Protects serial output |
| Event Group | Not used | Sensor status and humidity limit events |
| State Machine | Not used (on/off is one flag in relay_task) | INIT, NORMAL, WARNING, FAULT |

> Note: Each device uses FreeRTOS tasks to handle its functions. The Multisensor also uses an event group to manage sensor events.

---
## 🔧 Hardware Setup

The project uses two ESP32 boards connected to actual hardware.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/91e2da73-e99e-42c1-9e90-740f8b90e365"
    alt="Multisensor ESP32-S3 and Smart Switch ESP32 DevKit V1 hardware setup"
    width="850"
  />
</p>

<p align="center">
  <em>Multisensor and Smart Switch hardware setup.</em>
</p>


> Note: I used actual hardware for both devices instead of a simulator.

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 (ESP32-WROOM-32) | Smart Switch |
| ESP32-S3 N16R8 | Multisensor |
| 2-channel relay module (channel 1, active-low) | Relay control |
| DHT11 (3-pin module) | Temperature and humidity readings |
| LDR module (VCC, GND, AO, DO) | Light detection |
| LED and 330-ohm resistor | Relay status indicator |
| Phone with ESP RainMaker (3.19.0) and Alexa app | Device control and monitoring |

### What I Changed from the Book

| Book | My Hardware | Reason |
|---|---|---|
| ESP32-C3 DevKitM-1 | ESP32 DevKit V1 | I used direct button and LED control since the board setup was different |
| ESP32-S3 Box Lite | ESP32-S3 N16R8 | My board has no display, so I used the serial monitor and app |
| BME280 | DHT11 | I used the available sensor for temperature and humidity |
| TSL2561 | LDR module | I used an analog light sensor and mapped its readings from 0 to 100 |

---
## 🔌 Pin Configuration

### 🔌 Smart Switch (ESP32 DevKit V1)

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/e8e9920a-2c81-4f77-9a81-6bfaa52e2b31"
    alt="Smart Switch ESP32 DevKit V1"
    width="700"
  />
</p>

<p align="center">
  <em>ESP32 DevKit V1 Smart Switch device.</em>
</p>

| Component | Pin |
|---|---|
| Relay IN1 (active-low) | GPIO19 |
| LED (with resistor) | GPIO4 |
| BOOT button | GPIO0 |
| Relay VCC | VIN (5 V) |
| Relay GND | GND |

### 🌡️ Multisensor (ESP32-S3 N16R8)

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/bffd52ae-e2f0-4fcd-bd94-33b5c9bbc4bd"
    alt="Multisensor ESP32-S3 N16R8"
    width="700"
  />
</p>

<p align="center">
  <em>ESP32-S3 N16R8 Multisensor device.</em>
</p>

| Component | Pin |
|---|---|
| DHT11 data | GPIO5 |
| LDR module AO (ADC1 channel 3) | GPIO4 |
| DHT11 and LDR VCC and GND | 3V3 and GND |

---
## 📋 Task Design

### 🔌 Smart Switch

| Task | Responsibility | Stack Size | Priority |
|---|---|---:|---:|
| `button_task` | Reads and debounces the BOOT button, then sends a toggle event to the queue | 3072 | 5 |
| `relay_task` | Handles queue events, controls the relay and LED, and updates RainMaker | 3072 | 5 |

### 🌡️ Multisensor

| Task | Responsibility | Stack Size | Priority |
|---|---|---:|---:|
| `dht_task` | Reads the DHT11 every 2 seconds and sends sensor status and readings | 4096 | 5 |
| `ldr_task` | Reads the LDR every second and sends mapped light values | 4096 | 5 |
| `report_task` | Collects readings, reports them to RainMaker every 5 seconds, and updates humidity event bits | 4096 | 5 |
| `state_task` | Handles state machine transitions based on event group bits | 4096 | 5 |

> Note: I placed logic that does not depend on hardware into separate C files (`debounce.c`, `state_machine.c` and `light_map.c`) so I could test them on my laptop.

---
## 🔄 Inter-Task Communication

### 🔌 Smart Switch

The button and RainMaker commands use the same queue. The `relay_task` handles relay and LED control, so both sources use the same task.

```mermaid
flowchart LR
    A["BOOT Button"] --> B["button_task"]
    C["RainMaker App / Alexa"] --> D["Queue"]
    B --> D
    D --> E["relay_task"]
    E --> F["Relay"]
    E --> G["LED"]
    E --> H["RainMaker"]
```

### 🌡️ Multisensor

The sensor tasks send readings to `report_task` through a queue. The event group also tracks sensor status and humidity conditions for `state_task`.

```mermaid
flowchart TD
    A["dht_task"] --> C["Queue"]
    B["ldr_task"] --> C
    C --> D["report_task"]
    D --> E["RainMaker<br/>Every 5 seconds"]
    D --> F["Humidity Limit Bits"]
    F --> G["Event Group"]
    A --> H["Sensor Status / Fault Bits"]
    B --> H
    H --> G
    G --> I["state_task"]
```

| Tool | Purpose |
|---|---|
| **Queue** (length 10) | Sends sensor readings to `report_task` |
| **Event group** | Stores sensor status, fault and humidity-limit bits. `state_task` waits for these events |
| **Mutex** (`log_mutex`) | Prevents multiple tasks from printing at the same time |

> Note: Queues pass data between tasks, event groups signal conditions, and mutexes protect shared resources like serial output.

---
## 🔄 State Machine

The Multisensor uses a state machine to monitor sensor status and humidity conditions. It switches between INIT, NORMAL, WARNING and FAULT states based on the received event bits.

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> NORMAL: Both sensors reported
    NORMAL --> WARNING: Humidity 85 percent or more
    WARNING --> NORMAL: Humidity below 80 percent
    INIT --> FAULT: Sensor fault
    NORMAL --> FAULT: Sensor fault
    WARNING --> FAULT: Sensor fault
    FAULT --> NORMAL: DHT11 reads again
```
| State | Description |
|---|---|
| **INIT** | Initial state before normal monitoring begins |
| **NORMAL** | Sensors are operating normally and humidity is below the warning threshold |
| **WARNING** | Humidity has reached or exceeded 85% |
| **FAULT** | DHT11 reading failures are detected |

---
## 📂 Repository Structure 

The project is organized into separate folders for each device, its configuration, source code and documentation.

```text
BCA152_SmartHome_FreeRTOS/
├── .gitignore
├── .gitmodules                      points to the ESP RainMaker submodule
├── README.md
│
├── components/
│   └── ch9_common/                  shared RainMaker code
│       ├── CMakeLists.txt
│       ├── app_driver.c             Wi-Fi and storage setup (used by the Multisensor)
│       ├── app_node.c               RainMaker node, OTA and services (used by the Multisensor)
│       └── include/
│           ├── app_driver.h
│           ├── app_node.h
│           ├── AppDriver.hpp        C++ version (used by the Smart Switch)
│           └── AppNode.hpp          C++ version (used by the Smart Switch)
│
├── external/
│   └── esp-rainmaker/               ESP RainMaker v2.1.0 (git submodule)
│
├── smart_switch/                    🔌 ESP32 DevKit V1
│   ├── CMakeLists.txt
│   ├── platformio.ini               build settings and the native test environment
│   ├── partitions.csv               two OTA slots
│   ├── version.txt                  firmware version
│   ├── dependencies.lock            exact versions of the downloaded components
│   ├── include/
│   │   └── debounce.h
│   ├── pio_src/                     tiny placeholder so PlatformIO builds the CMake project
│   │   ├── CMakeLists.txt
│   │   └── main.c
│   ├── src/
│   │   ├── CMakeLists.txt
│   │   ├── main.cpp                 starts the Smart Switch
│   │   ├── AppPlug.hpp              the plug: button task, relay task, queue, RainMaker
│   │   └── debounce.c               button debounce logic
│   └── test/
│       └── test_debounce/
│           └── test_debounce.c      6 unit tests
│
├── multisensor/                     🌡️ ESP32-S3 N16R8
│   ├── CMakeLists.txt
│   ├── platformio.ini               build settings and the native test environment
│   ├── partitions.csv               two OTA slots and a factory NVS partition
│   ├── sdkconfig.defaults           Bluetooth, RainMaker and flash settings
│   ├── version.txt                  firmware version
│   ├── dependencies.lock            exact versions of the downloaded components
│   ├── include/
│   │   ├── dht11.h
│   │   ├── light_map.h
│   │   └── state_machine.h
│   ├── src/
│   │   ├── CMakeLists.txt
│   │   ├── main.c                   tasks, queue, event group, mutex
│   │   ├── app_multisensor.c        RainMaker device and sensor parameters
│   │   ├── app_multisensor.h
│   │   ├── dht11.c                  my own DHT11 driver
│   │   ├── light_map.c              LDR value to 0-100
│   │   └── state_machine.c          INIT, NORMAL, WARNING, FAULT
│   └── test/
│       ├── test_light_map/
│       │   └── test_light_map.c     6 unit tests
│       └── test_state_machine/
│           └── test_state_machine.c 9 unit tests
│
└── docs/
    ├── lab-notes.md                 every mistake and fix
    ├── smart-plug-testing.md
    ├── multisensor-testing.md
    ├── rainmaker-features-testing.md
    └── images/                      photos and screenshots
```

> Note: Each device has its own source code, configuration and tests, while `docs/` contains project images and development notes.

---
## 🚀 Getting Started

### 📋 Requirements

**Software**

- [Visual Studio Code](https://code.visualstudio.com/) with the
  [PlatformIO IDE](https://platformio.org/install/ide?install=vscode) extension
- ESP-IDF 6.0.1 (PlatformIO downloads it for you)
- Git
- A C compiler on your computer, for the unit tests (I used GCC from MSYS2 on Windows)

**Accounts and apps**

- An ESP RainMaker account, made inside the ESP RainMaker phone app (I used version 3.19.0)
- The Amazon Alexa app, if you want voice control

**Network and phone**

- A **2.4 GHz** Wi-Fi network (the ESP32 cannot connect to 5 GHz)
- Bluetooth turned on, on the phone, for provisioning (Android also needs location turned on)

**Hardware**

- ESP32 DevKit V1 and ESP32-S3 N16R8
- 2-channel relay module, DHT11 module, LDR module, LED and 330 ohm resistor
- USB data cables (some cables only charge)

### 📥 Clone the Repository

```bash
git clone --recursive https://github.com/candiceguinoo/BCA152_SmartHome_FreeRTOS.git
cd BCA152_SmartHome_FreeRTOS
```

> Note: `--recursive` downloads ESP RainMaker, which is a submodule. If you already cloned without
> it, run `git submodule update --init --recursive`.

### 📱 Provisioning

On the first start, the serial monitor shows a QR code. In the RainMaker app, tap **+**, scan the
code and enter your Wi-Fi. The device uses Bluetooth for provisioning.

> 🔒 Note: The QR code contains a one-time password. Don't share screenshots of it.

### 🔄 OTA Updates

To update the firmware over the air:

1. Increase the version number in `version.txt`. For the Multisensor, also check that
   `multisensor/CMakeLists.txt` has no `set(PROJECT_VER ...)` line with an older number, because
   that line overrides `version.txt`.
2. Rebuild the firmware.
3. Upload `firmware.bin` to the RainMaker dashboard as a firmware image.
4. Start an OTA job for the target node.

> Note: The board checks the version inside the firmware file before it accepts an update, so the
> new version must be higher than the current one.

---
## 🛠️ Building the Project

Run these commands from the repository root. The first build downloads ESP-IDF and the RainMaker
components, so it takes several minutes.

```bash
# Smart Switch (ESP32 DevKit V1)
pio run -d smart_switch -e esp32dev
pio run -d smart_switch -e esp32dev -t upload --upload-port <your port>

# Multisensor (ESP32-S3)
pio run -d multisensor -e esp32-s3-devkitc-1
pio run -d multisensor -e esp32-s3-devkitc-1 -t upload --upload-port <your port>

# Serial monitor
pio device monitor -d multisensor --port <your port> -b 115200
```

> Note: Use `pio device list` to find the COM port of each board, and don't upload one board's
> firmware to the other board's port.

---
## 📸 Project Documentation

### 📱 ESP RainMaker Device Status

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/60dcb74c-be70-4090-9141-1934023b5b5f"
    alt="ESP RainMaker dashboard showing Smart Switch and Multisensor device status and firmware versions"
    width="750"
  />
</p>

<p align="center">
  <em>ESP RainMaker dashboard showing both devices and their firmware versions.</em>
</p>

---
### 🔌 Smart Switch

The Smart Switch was tested successfully using the ESP RainMaker mobile app. The relay responds to ON/OFF commands, and Alexa voice control is also working.

#### ESP RainMaker App

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/d1acda68-bdea-4059-8f8f-a1b82502a37a"
    alt="Smart Switch control through ESP RainMaker app"
    width="450"
  />
</p>

<p align="center">
  <em>Controlling the Smart Switch through the ESP RainMaker app.</em>
</p>

#### Terminal Output

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/9b69d67f-95de-4ab1-9312-498194d5dbc8"
    alt="Smart Switch terminal output showing command response"
    width="600"
  />
</p>

<p align="center">
  <em>Terminal output after receiving the switch command.</em>
</p>

#### Alexa Voice Control

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/2543b99d-c981-4b75-bde1-f5cd3c218df0"
    alt="Alexa voice command to turn off the Smart Switch plug"
    width="350"
  />
</p>

<p align="center">
  <em>Using Alexa to turn off the Smart Switch.</em>
</p>

> **Result:** The Smart Switch responds to ESP RainMaker commands and Alexa voice control.

### OTA (Over-the-Air) Update

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/e878f4f4-9dd9-4e1c-a3e0-862a85d9c9f6"
    alt="Smart Switch OTA update completed"
    width="700"
  />
</p>

<p align="center">
  <em>Smart Switch OTA update completed successfully (v1.0.1).</em>
</p>

---
### 🌡️ Multisensor

The Multisensor was tested successfully using the ESP RainMaker mobile app. Temperature, humidity, and light readings are reported to the app and terminal. Alexa integration was also tested, but it currently displays only the temperature.

#### ESP RainMaker App

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/10a945b0-7c15-4d9a-8ce2-3ce6a612c866"
    alt="Greenhouse Sensors device card showing temperature"
    width="600"
  />
  <br/>
  <img
    src="https://github.com/user-attachments/assets/007aa31e-8243-4aef-b806-5626d4e70a0a"
    alt="ESP RainMaker mobile app showing multisensor readings"
    width="350"
  />
</p>

<p align="center">
  <em>Multisensor readings displayed in the ESP RainMaker app.</em>
</p>

#### Terminal Output

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/982ebe74-2723-4fae-bbe9-b674f5e5e94f"
    alt="Multisensor terminal output"
    width="600"
  />
</p>

<p align="center">
  <em>Sensor readings reported through the terminal.</em>
</p>

#### Alexa Integration

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/c25a6c38-3333-457c-9ae7-a546b2b9c96d"
    alt="Alexa displaying the multisensor temperature"
    width="350"
  />
</p>

<p align="center">
  <em>Alexa currently displays the temperature reading only.</em>
</p>

> **Result:** The Multisensor successfully reports readings through ESP RainMaker. Alexa integration is working for temperature, while humidity and light are not displayed.

### OTA (Over-the-Air) Update

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/4cb03167-875f-458a-9dd4-d727b5e8c19d"
    alt="Multisensor OTA update completed"
    width="700"
  />
</p>

<p align="center">
  <em>Multisensor OTA update completed successfully (v1.0.1).</em>
</p>


---
## Unit Testing

```powershell
pio test -d multisensor -e native
pio test -d smart_switch -e native
```

| Project | Module | Tests | What they check |
|---|---|---|---|
| multisensor | `state_machine.c` | 9 | Every state change and the ignored events |
| multisensor | `light_map.c` | 6 | 0, 4095, middle value, inverted, out of range |
| smart_switch | `debounce.c` | 6 | Stable press, one report per press, glitches, bouncing, release, second press |

### 🧪 Test Results

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/7494b57b-693f-4daf-bae2-bc9edbb75813"
    alt="Unit test results - first screenshot"
    width="420"
  />
  <img
    src="https://github.com/user-attachments/assets/0cc28be2-1b67-46fb-8f2d-a7e5e5517fd7"
    alt="Unit test results - second screenshot"
    width="420"
  />
</p>

<p align="center">
  <strong>✅ All 21 unit tests passed.</strong>
</p>

---
## 🔍 Static Code Analysis

I used PlatformIO's Cppcheck integration to check both devices for possible code issues.

### 🔌 Smart Switch

```powershell
pio check -d smart_switch -e esp32dev
```

### 🌡️ Multisensor

```powershell
pio check -d multisensor -e esp32-s3-devkitc-1
```

### 🔍 Cppcheck Results

<p align="center">
  <strong>Smart Switch</strong>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <strong>Multisensor</strong>
</p>

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/1af0d3e9-dfd9-4f07-a888-d54f901d5ff9"
    alt="Smart Switch Cppcheck result - no defects found"
    width="300"
  />
  <img
    src="https://github.com/user-attachments/assets/f48a80f2-bf41-49a9-be6b-44fbdf04689e"
    alt="Multisensor Cppcheck result - no defects found"
    width="300"
  />
</p>

<p align="center">
  ✅ Both devices passed Cppcheck analysis through PlatformIO with no defects found.
</p>

---
## ✅ Functional Verification

I tested both devices to verify their functions, controls and communication with ESP RainMaker.

**🔌 Smart Switch**

| Test | Result |
|---|---|
| BLE provisioning and MQTT connection | ✅ Passed |
| On and off from the RainMaker app | ✅ Passed |
| BOOT button toggles the relay once per press | ✅ Passed |
| LED follows the relay | ✅ Passed |
| OTA update to version 1.0.1 | ✅ Passed |
| App control still works after OTA | ✅ Passed |

**🌡️ Multisensor**

| Test | Result |
|---|---|
| DHT11 temperature and humidity | ✅ Passed |
| LDR light reading (covered about 25, flashlight about 90) | ✅ Passed |
| State machine: INIT to NORMAL, NORMAL to WARNING and back, NORMAL to FAULT and back | ✅ Passed |
| Values shown in the RainMaker app | ✅ Passed |
| OTA update from 1.0.2 to 1.0.3 (job result 1 of 1) | ✅ Passed |

**☁️ RainMaker and Alexa**

| Test | Result |
|---|---|
| Schedule turns the plug on | ✅ Passed |
| Scene controls the plug | ✅ Passed |
| Automation: light above 50 turns the plug off | ✅ Passed |
| Alexa lists Plug and Greenhouse Sensors | ✅ Passed |
| "Alexa, turn on / off the plug" | ✅ Passed |
| Alexa temperature question | ✅ Passed |
| Alexa humidity question | ⚠️ Not supported by Alexa |

---
## 💡 Engineering Decisions

| Decision | Why |
|---|---|
| **Separate logic into C files** (`debounce.c`, `state_machine.c`, `light_map.c`) | Allows testing without the ESP32 hardware |
| **Custom DHT11 driver** | The `esp-idf-lib` library was too heavy for PlatformIO |
| **One relay queue** | Both button and app commands use the same queue, so only one task controls the relay |
| **Humidity hysteresis (85% / 80%)** | Prevents the warning state from switching back and forth too often |
| **FAULT after 3 failed reads** | Avoids triggering a fault from a single failed DHT11 reading |
| **Custom partition table with two OTA slots** | Supports OTA firmware updates |
| **LDR inverted mapping** | The LDR module gives lower readings when the light is brighter |

> Note: These decisions were made to adapt the project to my hardware and PlatformIO setup.

---
## ⚠️ Limitations

- **Alexa support:** Alexa does not support voice commands for the Multisensor's humidity and light readings. Both are visible in RainMaker.
- **DHT11 accuracy:** Readings have about ±2 °C accuracy, and the sensor needs at least 1 second between reads.
- **No display:** The ESP32-S3 has no screen, so readings are viewed through the Serial Monitor and app.
- **Smart Switch:** It has no state machine or event group. Only the Multisensor uses them.
- **Re-provisioning:** Provisioning again creates a new node ID, so schedules, scenes and automations must be set up again.
- **No real load:** No mains appliance was connected to the relay during testing.
- **Testing and time sync:** Unit tests cover only hardware-independent logic. The Serial Monitor may also show a time-sync warning before the clock syncs, but readings are still reported.

> Note: These limitations are based on the hardware, software and testing setup used in the project.

---
## 🚀 Future Improvements

- Add an OLED display to the Multisensor
- Implement a state machine and event group for the Smart Switch
- Replace the sensors with BME280 and TSL2561 for better readings
- Display humidity warnings in the RainMaker app
- Enable secure OTA firmware signing
- Test with a real appliance using a proper enclosure and safe relay setup
- Automate unit tests and cppcheck through GitHub Actions

---
## 📚 References and Acknowledgments

- *Developing IoT Projects with ESP32, 2nd Edition*, Chapter 9, Packt Publishing: [GitHub](https://github.com/PacktPublishing/Developing-IoT-Projects-with-ESP32-2nd-edition)
- [ESP RainMaker](https://rainmaker.espressif.com/)
- [ESP-IDF](https://docs.espressif.com/projects/esp-idf)
- [PlatformIO](https://docs.platformio.org)
- [Unity](https://github.com/ThrowTheSwitch/Unity)
- [Cppcheck](https://cppcheck.sourceforge.io)

**Acknowledgments:** AI assistance (Claude) was used for explanations, code suggestions and help with build errors. Both devices were wired, flashed, tested and verified by the author.

