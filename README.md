## Hi, I'm Ashish 👋

I write embedded firmware for STM32 microcontrollers: register-level C drivers, Zephyr RTOS applications, and now **embedded Rust**.

### 🔧 Projects

| Project | What it is |
| --- | --- |
| [**Zephyr-STM32-Examples**](https://github.com/Ashish-v18/Zephyr-STM32-Examples) | Wi-Fi controlled LED system: Zephyr RTOS on an STM32 Nucleo-G070RB with a custom WS2812 driver, and a Raspberry Pi Pico 2W as a Wi-Fi bridge over UART. |
| [**STM32_G070RB_Driver**](https://github.com/Ashish-v18/STM32_G070RB_Driver) | Bare-metal driver library for the STM32G070RB, written at register level. GPIO and SPI done and checked with a logic analyzer; USART, I2C, timers and ADC next. |

### 🦀 Currently learning: embedded Rust

I'm working through a 26-week plan that goes from core Rust to a published driver crate:

- Core Rust: ownership, traits, generics, error handling
- STM32 with `embedded-hal` and Embassy (async)
- An `embedded-hal` driver crate for a sensor with no Rust driver yet, published on crates.io
- ESP32 with Wi-Fi and MQTT, talking to an STM32 over UART

New projects from this plan will appear here as they're finished.

### 🛠️ Tools and skills

- **Languages:** C, C++, Rust (learning)
- **Microcontrollers:** STM32 (Cortex-M0+), Raspberry Pi Pico, Arduino
- **Firmware:** bare-metal register drivers, Zephyr RTOS, PlatformIO
- **Peripherals and buses:** GPIO, SPI, UART, I2C, WS2812
- **Debugging:** logic analyzer, ST-LINK, probe-rs
