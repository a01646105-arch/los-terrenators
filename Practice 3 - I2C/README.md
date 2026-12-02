# FRDM-KL25Z I²C & SPI Environmental Monitoring Station

This repository contains the embedded C source code for an Advanced Embedded Systems lab focused on integrating **I²C (Inter-Integrated Circuit)** and **SPI (Serial Peripheral Interface)** protocols on the **NXP FRDM-KL25Z** microcontroller. The project progresses through six incremental development stages and three extra challenges to build a complete real-time clock, alarm, and environmental monitoring station.

---

## 📋 Table of Contents
- [Hardware Requirements](#-hardware-requirements)
- [Keypad Controls & State Machine](#-keypad-controls--state-machine)
- [Lab Progression & Source Files](#-lab-progression--source-files)
  - [Core Steps (Steps 1–6)](#core-steps-steps-16)
  - [Extra Challenges](#extra-challenges)
- [Video Demonstrations](#-video-demonstrations)
- [How to Build & Flash](#-how-to-build--flash)

---

## 🛠 Hardware Requirements

* **Microcontroller:** NXP FRDM-KL25Z (ARM Cortex-M0+)
* **Real-Time Clock (RTC):** DS3231 I²C RTC Module (Address: `0x68`)
* **Environmental Sensor:** Bosch BME280 I²C Sensor (Address: `0x76`, `SDO` tied to `GND`)
* **Display 1 (Time):** MAX7219 SPI Display Driver + 4-Digit Common-Cathode 7-Segment Display (`5461BS`)
* **Display 2 (System UI):** 16x2 Character LCD (4-bit parallel interface)
* **User Input:** 4x4 Matrix Keypad
* **Alarm Indicators:** Active Buzzer + Status LED
* **Extra Challenge Sensor:** HC-SR04 Ultrasonic Distance Sensor (`Extra 2.c`)
* **Misc:** Breadboard, jumper wires, and current-limiting resistors.

---

## ⌨️ Keypad Controls & State Machine

In the completed Monitoring Station (`Step 6.c` and Extra Challenges), the system operates using a non-blocking state machine navigated via the 4x4 keypad:

| Key | Normal Mode Action | Configuration Mode Action |
| :--- | :--- | :--- |
| **`A`** | Enter **Set Time** (`HH:MM`) | — |
| **`B`** | Enter **Set Date** (`DD/MM/YY`) *(Step 6 / Extra 3)* | **Cancel** and return to Normal Mode |
| **`C`** | Enter **Set Alarm** (`HH:MM`) | — |
| **`D`** | Toggle **Alarm ON/OFF** *(Step 6 / Extra 3)* or **Cycle LCD Pages** *(Extra 1 & 2)* | **Confirm & Save** configuration |
| **`*`** | Enter **Set Date** *(Extra 1 & 2)* or **Set Temp Limit** *(Extra 3)* | **Backspace** (delete last digit) |
| **`#`** | Toggle **Alarm ON/OFF** *(Extra 1 & 2)* | **Acknowledge / Silence** active alarm |
| **`0`–`9`** | — | Enter numeric values |

---

## 💻 Lab Progression & Source Files

### Core Steps (Steps 1–6)

* **`Step 1.c` — DS3231 RTC & I²C Communication:**
  * Initializes `I2C1` on `PTE0`/`PTE1` and implements BCD-to-Decimal conversions.
  * Performs burst reads from the DS3231 (`0x68`) to retrieve hours, minutes, seconds, and date without register rollover desynchronization, displaying them on the 16x2 LCD.
* **`Step 2.c` — SPI Display Integration (MAX7219):**
  * Initializes `SPI0` and configures the MAX7219 in Code-B decode mode for 4 digits.
  * Displays real-time `HH:MM` on the 7-segment display (using the digit 2 decimal point as a separator) while the LCD shows full date and seconds.
* **`Step 3.c` — Keypad Configuration Mode:**
  * Adds matrix keypad scanning on `PORTB` and introduces a state machine (`MODE_NORMAL`, `MODE_CONFIG_TIME`, `MODE_CONFIG_DATE`) so users can set the RTC time and date interactively.
* **`Step 4.c` — RTC Hardware Alarm & Interrupts:**
  * Programs DS3231 Alarm 1 registers (`0x07`–`0x0A`) and enables `INTCN` + `A1IE`.
  * Connects the DS3231 `INT/SQW` pin to `PTD4` configured for falling-edge interrupts (`PORTD_IRQHandler`), triggering the buzzer (`PTE2`) and LED (`PTE3`) without software polling until acknowledged with `#`.
* **`Step 5.c` — Shared-Bus I²C Temperature Monitoring (BME280):**
  * Connects the BME280 (`0x76`) to the existing `I2C1` bus alongside the DS3231.
  * Reads factory trimming parameters (`0x88`–`0x8D`), applies Bosch's fixed-point temperature compensation formula, and displays Celsius readings on the LCD.
* **`Step 6.c` — Complete Monitoring Station Integration:**
  * Combines all peripherals into a unified system with date/time validation (leap year and days-per-month checks), alarm enable/disable toggling, and clean multi-screen LCD status reporting.

### Extra Challenges

* **`Extra 1.c` — Additional Environmental Measurements (BME280 Humidity & Pressure):**
  * Implements **Extra Challenge 2 (+5 pts)** by reading the full BME280 calibration memory (`0x88`–`0xA1` and `0xE1`–`0xE7`) and burst-reading `0xF7`–`0xFE`.
  * Computes compensated **Temperature ($^\circ\text{C}$)**, **Relative Humidity ($\%$)**, and **Atmospheric Pressure ($\text{hPa}$)**, allowing the user to toggle LCD data pages using key `D`.
* **`Extra 2.c` — Additional Sensor Using Another Interface (HC-SR04 Ultrasonic):**
  * Implements **Extra Challenge 5 (+5 pts)** by integrating an HC-SR04 ultrasonic distance sensor using `SysTick` hardware timing (`PTA12` Trigger, `PTA13` Echo) with anti-lockup timeouts.
  * Expands the LCD view into three selectable pages (`D` key): Temperature/Alarm, Humidity/Pressure, and Distance ($\text{cm}$).
* **`Extra 3.c` — Programmable Temperature Threshold Alarm:**
  * Implements **Extra Challenge 3 (+5 pts)** by adding a `MODE_CONFIG_TEMP` state (accessed via `*`) where the user configures a 2-digit temperature limit (default `30 °C`).
  * Continuously compares live BME280 readings against the limit, automatically triggering a `WARNING` message on the LCD and activating the buzzer and LED when exceeded.

---

## 🎥 Video Demonstrations

* **Step 1 – RTC: Time and Date:** [Watch Video](https://youtube.com/shorts/8E3jyVIw-yI)
* **Step 2 – MAX7219 Time Display:** [Watch Video](https://youtube.com/shorts/1_OYgBVPorg)
* **Step 3 – Keypad Configuration:** [Watch Video](https://youtube.com/shorts/GAbVKqZVwtE)
* **Step 4 – Hardware Alarm Interrupt:** [Watch Video](https://youtube.com/shorts/NIZrc7qPIAY)
* **Step 5 & 6 – Complete I²C/SPI Monitoring Station:** [Watch Video](https://youtube.com/shorts/U4i3_f2l7WM)
* **Extra Challenges 1 – BME280 Full Weather:** [Watch Video](https://youtube.com/shorts/qpHXUzgN_bc)
* **Extra Challenge 2 – HC-SR04 Integration:** <img width="960" height="1280" alt="Extra2" src="https://github.com/user-attachments/assets/88021ea2-d77b-413a-ae89-358acd13d7de" />
* **Extra Challenge 3 – Temp Threshold Warning:** [Watch Video](https://youtube.com/shorts/IWAq3VrA7vI)

---

## 🚀 How to Build & Flash

1. Open **MCUXpresso IDE** (or Keil uVision / ARM GCC toolchain) and create a project targeting the **MKL25Z128xxx4** microcontroller.
2. Ensure the NXP CMSIS/SDK headers (`MKL25Z4.h`, `board.h`, `pin_mux.h`) are included in your project paths.
3. Copy the desired `.c` file (e.g., `Step 6.c` or `Extra 2.c`) into your `source/` folder as the active `main` file.
4. Build the project (`Ctrl + B`) and flash it to the **FRDM-KL25Z** board via the OpenSDA USB debug port.
