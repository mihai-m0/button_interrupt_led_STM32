# STM32 LED Controller

A small embedded application for the Formula Student tutorial board (STM32G0B1RBT6). A push button toggles an LED, the button is debounced in software using a timer, and a second timer sends the LED status over UART every second.

It was written as a learning exercise for STM32 HAL, interrupts, timers and UART.

## Features

- Toggle an LED with a physical push button (interrupt driven, no polling)
- Software debounce using a 50 ms one-shot timer
- Periodic status message over UART every 1 second
- Status message sent immediately when the LED changes state
- Generated with STM32CubeMX (CMake project), built and flashed from VS Code

## Hardware

| Item | Details |
|------|---------|
| Board | Formula Student tutorial board |
| MCU | STM32G0B1RBT6 |
| Button | `PC1`, active high, internal pulldown, EXTI line 1 (rising edge) |
| LED | `PA8`, push-pull output |
| UART | `USART3` on `PB10` / `PB11`, through the board's UART USB-C connector |

The button is wired between 3V3 and the MCU pin with no external resistor, so the internal pulldown must be enabled and the signal must be debounced in software. See the [button schematic](docs/button_schematic.png).

## How it works

![Application architecture](docs/architecture.svg)

1. A rising edge on the button pin triggers the EXTI interrupt. Its callback only starts TIM2. If TIM2 is already running, the edge is ignored, which filters out the contact bounce.
2. After 50 ms, the TIM2 interrupt fires. The callback stops the timer and reads the button pin again. If it is still high, the press is real: the LED is toggled and a message is requested.
3. TIM3 runs continuously and requests a message every second.
4. The main loop checks the `to_send` flag and transmits the text. The slow UART transfer is kept out of the interrupt handlers.

## Peripheral configuration

Timer clock: 16 MHz (HSI), both timers use prescaler 15999 so one tick is 1 ms.

| Peripheral | Purpose | Prescaler | Period | Result |
|------------|---------|-----------|--------|--------|
| TIM2 | Debounce, started on button press | 15999 | 49 | 50 ms |
| TIM3 | Status message, started at boot | 15999 | 999 | 1 s |

| UART setting | Value |
|--------------|-------|
| Baud rate | 115200 |
| Word length / parity / stop bits | 8 / none / 1 |

## Serial output

Open a serial terminal on the board's UART USB-C port with the settings above. You should see:

```
LED OFF
LED OFF
LED ON
LED ON
```

One line appears every second, plus an extra line each time the button is pressed.

## Build and flash

The project is built with CMake in VS Code using the STM32Cube extension.

1. Generate the code with STM32CubeMX (already done in this repository).
2. Build with `Ctrl+Shift+B`.
3. Flash and debug with `F5`, using an ST-LINK probe connected over SWD.

Without a probe, the board can be flashed over USB using the built-in bootloader: hold BOOT0 high while powering the board, then program the generated `.elf` with STM32CubeProgrammer using the USB connection.

## Documentation

Project documentation:

- [Application architecture](docs/architecture.svg): interrupts, flags and the main loop
- [Button schematic](docs/button_schematic.png): active-high button with internal pulldown

Reference documentation (available from [st.com](https://www.st.com)):

- [RM0444, STM32G0x1 reference manual](https://www.st.com/resource/en/reference_manual/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf): EXTI, timers, USART, GPIO and boot configuration
- STM32G0B1 datasheet (DS13560): pinout and electrical characteristics
- UM2319, description of STM32G0 HAL and low-layer drivers
- UM1718, STM32CubeMX user manual
- AN2606, STM32 microcontroller system memory boot mode (USB DFU bootloader)

## Tools

- STM32CubeMX
- VS Code with the STM32Cube extension
- STM32CubeProgrammer
- Arm GNU toolchain (`arm-none-eabi-gcc`)
