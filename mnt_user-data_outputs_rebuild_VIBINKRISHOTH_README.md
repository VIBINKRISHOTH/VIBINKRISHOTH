<div align="center">

<img src="assets/header.svg" alt="VIBINKRISHOTH - Embedded Firmware Engineer" width="100%"/>

![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![C](https://img.shields.io/badge/Embedded_C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)

<img src="assets/terminal.svg" alt="terminal" width="100%"/>

<img src="assets/divider.svg" width="100%" alt=""/>

</div>

## ⚙️ Flagship build: the Smart Kitchen Bot (roti maker)

A fully automated kitchen bot, now in its **pilot run**. I own its STM32 firmware, and an ESP32 handles the display, UI and connectivity over UART.

| At a glance | |
|---|---|
| 🎯 **My role** | Own the STM32 firmware |
| 🧠 **Controller** | STM32G071RB with an ESP32 for display, UI and connectivity |
| ⏱️ **Core** | 1 ms timer scheduler with flag and interrupt-driven sequence control |
| 🔄 **Updates** | Bootloader with OTA firmware updates |
| 🛡️ **Safety** | Over-temperature, overcurrent and overtravel interlocks, 20 ms verified stop |
| ✅ **Result** | 60-second cycle per roti |
| 📖 **Deep dive** | [Design write-up on GitHub →](https://github.com/VIBINKRISHOTH/smart-roti-maker) |

- Designed and shipped an **OTA bootloader** so machines are updated without physical reprogramming
- Built a **2-state sequence controller** that runs two mechanical sections in parallel, and solved the race conditions with a flag-based handshake
- Implemented **safety interlocks** across 10+ sensors and actuators
- Integrated **TB6600 and DRV8871** motor drivers, an MF58 thermistor, a 5 kg load cell and an ACS712 current sensor
- Defined the **STM32 to ESP32 UART protocol**

<div align="center">

<img src="assets/stepper.svg" alt="stepper motor animation" width="49%"/> <img src="assets/pwm.svg" alt="PWM animation" width="49%"/>

<img src="assets/uart.svg" alt="UART frame animation" width="100%"/>

<img src="assets/divider.svg" width="100%" alt=""/>

</div>

## 🧠 Register map (skills)

| Register | Contents |
|---|---|
| `LANG` | C (firmware), Python |
| `MCU` | STM32 (G071RB, F103C8), ESP32 (WROOM), Raspberry Pi Pico, Arduino |
| `BUS` | UART, I²C, SPI, ADC, PWM, GPIO |
| `CORE` | Timer-based scheduler, interrupt and flag-driven control, state machines, bootloader, OTA update |
| `MOTION` | TB6600 stepper drivers, DRV8871 DC motor driver |
| `SENSE` | MF58 thermistor, ACS712 current sensor, load cell, optical IR, ultrasonic transducer, vibration sensor |
| `DEBUG` | ST-Link, SWD, oscilloscope |
| `TOOLS` | STM32CubeIDE, VS Code, Git / GitHub, KiCad |

## 🔬 Builds and experiments

| Project | What it is | Status |
|---|---|---|
| **[Smart Kitchen Bot firmware](https://github.com/VIBINKRISHOTH/smart-roti-maker)** | STM32G071RB + ESP32, OTA bootloader, timer scheduler | 🟠 pilot run |
| **[Universal controller board](https://github.com/VIBINKRISHOTH/universal-cooking-bot-board)** | KiCad board with STM32H743ZIT6 and ESP32, 10 motor and 15 sensor channels | 🟠 schematic stage |
| **[Railway track crack detection](https://github.com/VIBINKRISHOTH/railway-crack-detection)** | Pico + ESP32 + GPS rover, ultrasonic, IR and vibration sensing (college project) | 🟢 prototype |
| **ESP32 + ILI9341 touchscreen login** | TFT touchscreen login application | 🟢 built |
| **EL817 optocoupler board** | Altium PCB with DRC and ECO sync debugging | 🟢 done |

## 🎓 Education and certifications

- B.E. Electronics and Communication Engineering, SNS College of Engineering (2022 to 2026)
- Linux: Software Engineering Basics for Embedded Systems
- Altium: PCB Basic Design

<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

</div>

## 🔁 main()

```c
int main(void)
{
    HAL_Init();
    SystemClock_Config();

    while (1) {
        if (tick_1ms) {
            tick_1ms = false;
            check_interlocks();   // over-temperature, overcurrent, overtravel
            run_sequence();       // parallel sections, flag handshakes
        }
    }
}
```

## 📡 Pinout (contact)

| Pin | Signal |
|---|---|
| `PA0` | 📧 [vibinkrish01@gmail.com](mailto:vibinkrish01@gmail.com) |
| `PA1` | 💼 [linkedin.com/in/vibinkrishoth-r](https://www.linkedin.com/in/vibinkrishoth-r/) |
| `PA2` | 🌐 [Portfolio](https://vibinkrishoth.github.io) |
| `PA3` | 📄 [Resume (PDF)](https://github.com/VIBINKRISHOTH/VIBINKRISHOTH.github.io/blob/main/VIBINKRISHOTH_R.pdf) |

<div align="center">

*Open to embedded firmware roles and collaborations.*

![Visitors](https://komarev.com/ghpvc/?username=VIBINKRISHOTH&label=VISITORS&color=39ff88&labelColor=0a0f1c&style=for-the-badge)

</div>
