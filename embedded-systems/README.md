# Embedded Systems & IoT

STM32 + FreeRTOS firmware, ESP32 IoT over MQTT, and PIC18 labs, tested in simulation and CI.

| Project | What it does | Tech |
|---|---|---|
| **[STM32 FreeRTOS Sensor Node](https://github.com/abdullah-bin-masaud/STM32-FreeRTOS-Sensor-Node)** | STM32F407 + FreeRTOS: register-level I2C/UART drivers, Si7021 sensor with CRC, alarms with hysteresis, CLI and binary telemetry. 272 host unit checks and a full Renode board simulation in CI. | `STM32` `FreeRTOS` `Embedded C` `I2C` `Renode` |
| **[ESP32 IoT Monitoring](https://github.com/abdullah-bin-masaud/ESP32-IoT-Monitoring)** | ESP32 + Si7021 over MQTT (Last Will, back-off, watchdog), FastAPI server with alert rules and offline detection, live WebSocket dashboard, simulator and Docker Compose. | `ESP32` `MQTT` `FastAPI` `WebSocket` `PlatformIO` |
| **[PIC18 & Microcontroller Labs](https://github.com/abdullah-bin-masaud/Embedded-Labs)** | IR attendance counter with interrupts and EEPROM, UART signal unit, and sensor alert circuits; Embedded C on PIC18F4550, Proteus, logic simulations in CI. | `Embedded C` `PIC18` `Proteus` `UART` |

[Back to all fields](../README.md)
