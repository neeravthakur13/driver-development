# STM32F407 Driver Development

Bare-metal peripheral drivers for the **STM32F407 (ARM Cortex-M4)**, written from the reference manual with no HAL. Each driver exposes a small, consistent API (config struct, handle struct, init/de-init, blocking and interrupt-driven transfers) and is exercised by example programs on the STM32F407 Discovery board.

Built while working through the Udemy *Mastering Microcontroller* course, then extended and debugged.

## Drivers

| Peripheral | Files | Features |
|------------|-------|----------|
| MCU header | `stm32f407xx.h` | Register structs, base addresses, clock-enable and reset macros, IRQ numbers, bit positions |
| GPIO | `stm32f407xx_gpio_driver` | Input/output/alternate/analog modes, push-pull/open-drain, pull-up/down, speed, EXTI interrupts |
| SPI | `stm32f407xx_spi_driver` | Master/slave, full/half duplex, 8/16-bit frames, blocking and interrupt TX/RX, OVR handling |
| I2C | `stm32f407xx_i2c_driver` | Master TX/RX (blocking and interrupt), slave callbacks, repeated start, error handling |
| USART | `stm32f407xx_usart_driver` | 8/9-bit words, parity, stop bits, hardware flow control, baud-rate calculation, blocking and interrupt TX/RX |
| RCC | `stm32f407xx_rcc_driver` | PCLK1/PCLK2 calculation from the clock tree |

## Repository layout

```
drivers/
  Inc/                          Driver headers (.h)
  Src/                          Driver sources (.c)
Resources/
  Source_code/Workspace/        STM32CubeIDE project: drivers, BSP (LCD, DS1307) and example apps
  Source_code/Legacy/           Earlier HAL-based examples (GPIO, LED, SPI, I2C, UART)
  Arduino/                      Arduino sketches used as SPI / I2C / USART peer devices
  Eclipse-ARM-Cortex-M/         Eclipse toolchain demo
  Documents/                    Datasheets, reference manual (RM0090), board manuals and schematics
```

## Example applications

The project in `Resources/Source_code/Workspace/stm32f4xx_drivers/src/` contains numbered examples, for instance LED toggle, button input, button interrupt, SPI TX and command handling against an Arduino, interrupt-based SPI receive, and I2C master transmit.

## Usage

```c
#include "stm32f407xx.h"

GPIO_Handle_t led = {0};
led.pGPIOx = GPIOD;
led.GPIO_PinConfig.GPIO_PinNumber  = GPIO_PIN_NO_12;
led.GPIO_PinConfig.GPIO_PinMode    = GPIO_MODE_OUT;
led.GPIO_PinConfig.GPIO_PinSpeed   = GPIO_SPEED_FAST;
led.GPIO_PinConfig.GPIO_PinOPType  = GPIO_OP_TYPE_PP;
led.GPIO_PinConfig.GPIO_PinPuPdControl = GPIO_NO_PUPD;

GPIO_Init(&led);
GPIO_ToggleOutputPin(GPIOD, GPIO_PIN_NO_12);
```

## Building

1. Open `Resources/Source_code/Workspace` in STM32CubeIDE (or any ARM GCC toolchain).
2. Import the `stm32f4xx_drivers` project.
3. Build and flash to an STM32F407 Discovery board.

Linker scripts for flash and RAM targets are included.

## Known limitations

- `RCC_GetPLLOutputClock()` is a stub that returns 0, so clock calculations are only correct when the system runs from HSI or HSE.
- Clock-disable macros and several `DeInit` functions are not implemented yet.
- Drivers are not DMA-based and assume a single-threaded application.

## Hardware and references

- STM32F407G-DISC1 Discovery board
- RM0090 reference manual and the STM32F407 datasheet (in `Resources/Documents/`)
- I2C specification UM10204

## Author

Neerav Thakur, embedded software engineer.
Based on the Udemy *Mastering Microcontroller* course by FastBit Embedded Brain Academy.
