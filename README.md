# 42 Paris — Embedded Systems Module (Bare-Metal AVR)

Bare-metal C programming exercises on **AVR / ATmega** microcontrollers completed during the 42 Paris Embedded Systems module — written directly against hardware registers without Arduino abstractions.

---

## Topics Covered

| Module | Key Concepts & Peripherals |
| :--- | :--- |
| **`d00` – `d04`** | Digital GPIO, bit manipulation, hardware timers/PWM, external & timer interrupts, UART basics |
| **`d05`** | Analog-to-Digital Converter (`adc.c`), timers (`timer.c`), UART (`uart.c`), RGB LED control (`rgb.c`) |
| **`d06`** | I2C / TWI bus communication (`i2c.c`) with external sensors & serial diagnostics |
| **`d07`** | Non-volatile internal EEPROM read/write operations (`eeprom.c`) |
| **`d08`** | SPI protocol (`spi.c`), RGB output, timers, and UART |

---

## Build & Flash

### Prerequisites
- `make`, `avr-gcc`, `avr-objcopy`, `avrdude`

### Example
```bash
cd d05/ex04
make
```