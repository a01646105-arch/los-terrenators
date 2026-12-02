# FRDM-KL25Z SPI Communication & MAX7219 Lab

This folder contains the embedded C source code for an Advanced Embedded Systems lab focused on **SPI (Serial Peripheral Interface)** communication. Using the **NXP FRDM-KL25Z** microcontroller and a **MAX7219 LED display driver**, this project progresses from basic 4-digit display control to an interactive multi-mode ADC sensor monitoring system.

---

## 📋 Table of Contents
- [Hardware Requirements](#-hardware-requirements)
- [Lab Overview & Implementation](#-lab-overview--implementation)
  - [Part 1: Basic 4-Digit SPI Control](#part-1-basic-4-digit-spi-control)
  - [Part 2: Interactive Four-Digit Counter](#part-2-interactive-four-digit-counter)
  - [Part 3: ADC Sensor Monitoring System (Option A)](#part-3-adc-sensor-monitoring-system-option-a)
- [Video Demonstrations](#-video-demonstrations)
- [How to Build & Flash](#-how-to-build--flash)

---

## 🛠 Hardware Requirements
* **Microcontroller:** NXP FRDM-KL25Z (ARM Cortex-M0+)
* **Display Driver:** MAX7219 Serially Interfaced 8-Digit LED Display Driver
* **Display:** Four 7-Segment Common-Cathode LED Displays
* **User Inputs:** 
  * 4x4 Matrix Keypad (Part 3)
  * Up to 4 Tactile Push Buttons (Internal pull-ups enabled in firmware)
* **Analog Sensor:** Potentiometer or analog sensor (0V – 3.3V) for ADC input (Part 3)
* **Passive Components:** 10 µF electrolytic capacitor, 100 nF ceramic capacitor, and an $I_{SET}$ current-limiting resistor/potentiometer for the MAX7219.

---

## 💻 Lab Overview & Implementation

### Part 1: Basic 4-Digit SPI Control
* **File:** `SPI-Part 1.c`
* **Objective:** Initialize `SPI0` as a Master at ~1 MHz and configure the MAX7219 internal registers (`DECODE`, `SCANLIMIT`, `INTENSITY`, `SHUTDOWN`, and `TEST`).
* **Functionality:** Implements a `display_number()` helper function that splits a 16-bit integer into individual ones, tens, hundreds, and thousands places to drive four 7-segment digits simultaneously. Includes commented test routines for individual digit addressing and hardware segment test mode (`TEST = 1`).

### Part 2: Interactive Four-Digit Counter
* **File:** `SPI-Part 2.c`
* **Objective:** Build a controllable 4-digit counter (`0000` to `9999`) using debounced push buttons.
* **Features:**
  * **Play/Pause (`PTA1`):** Toggles automatic counting.
  * **Direction Control (`PTA2`):** Switches between increment (up) and decrement (down) modes.
  * **Manual Adjustment (`PTA4`):** Increments or decrements the count by `1` per press while the counter is paused.
  * **Smart Reset (`PTA5`):** Resets the display to `0000` when in increment mode, or `9999` when in decrement mode.

### Part 3: ADC Sensor Monitoring System (Option A)
* **File:** `SPI-Part 3.c`
* **Objective:** Integrate SPI display control with 10-bit ADC sampling (`0`–`1023`), a 4x4 matrix keypad, push buttons, and the onboard RGB LED using a non-blocking state machine.
* **Operating Modes (Cycled via `PTA1`):**

| Mode | Display Output | Onboard RGB LED | Behavior |
| :--- | :--- | :--- | :--- |
| **1. Normal** | Current ADC reading | **OFF** (`< Threshold`)<br>**RED** (`>= Threshold`) | Continuously samples `PTE20` and compares against the configured threshold. |
| **2. Minimum** | Lowest recorded ADC value | **RED** | Displays minimum value recorded since startup or last reset (`PTA2`). |
| **3. Maximum** | Highest recorded ADC value | **GREEN** | Displays maximum value recorded since startup or last reset (`PTA2`). |
| **4. Threshold** | Active or typed threshold | **YELLOW** (Red + Green) | Enter up to 4 digits via keypad (`0`–`9`), press `#` to confirm (capped at `1023`), or `*` to cancel. |

---

## 🎥 Video Demonstrations

> **Note:** Replace the placeholder links below with your actual video links or file paths (see instructions in the chat response).

* **Part 1 – Display & Segment Test:** [Watch Demo Video](https://youtube.com/shorts/iyKzwHyol0Q)
* **Part 2 – Four-Digit Counter:** [Watch Demo Video](https://youtube.com/shorts/WFjslx-3liY)
* **Part 3 – ADC Sensor Monitoring System:** [Watch Demo Video](https://youtube.com/shorts/BZJ9M6G65lo)

---

## 🚀 How to Build & Flash
1. Open your preferred IDE (**MCUXpresso IDE**, **Keil µVision**, or **Arm GCC**).
2. Create a new project targeting the **MKL25Z128xxx4** microcontroller.
3. Add the desired `.c` source file (`SPI-Part 1.c`, `SPI-Part 2.c`, or `SPI-Part 3.c`) to your `source/` directory (ensure only one `main()` function is active in the build).
4. Compile the project and flash the `.axf` / `.bin` file to the FRDM-KL25Z via OpenSDA.