# STM32 BME280 I2C Driver

Interfacing the Bosch BME280 environmental sensor with an STM32F103C8T6 (Blue Pill) microcontroller over I2C using STM32 HAL. Reads temperature, humidity, and pressure with full calibration/compensation applied per the Bosch datasheet.

## Features

- I2C communication with the BME280 sensor
- Reads and applies factory calibration (trimming) parameters
- 32-bit compensation formulas for temperature, pressure, and humidity
- Configurable oversampling, IIR filter, standby time, and operating mode
- Chip ID verification before every read cycle
  
### PIN CONFIGURATION 
<img width="1012" height="702" alt="image" src="https://github.com/user-attachments/assets/323788ee-6791-412d-84a3-541783dec533" />



## Hardware

| Component        | Details                     |
|-------------------|------------------------------|
| MCU               | STM32F103C8T6 (Blue Pill)   |
| Sensor            | BME280 (I2C mode)           |
| Programmer        | ST-Link V2                  |

### Wiring

###wiring diagram
<img width="725" height="866" alt="image" src="https://github.com/user-attachments/assets/c58b125c-ab76-47a9-bbb7-e4a3562b0b67" />




| BME280 Pin | STM32 Pin | Function          |
|------------|-----------|-------------------|
| VCC        | 3.3V      | Power supply      |
| GND        | GND       | Ground            |
| SCK        | PB6       | I2C Clock (SCL)   |
| SDI        | PB7       | I2C Data (SDA)    |
| SDO        | GND       | I2C address select|

> **Note:** SDO must be tied to GND to select I2C mode and set the device address to `0xEC`. If you're not getting a response, add 4.7kΩ pull-up resistors on SDA/SCL.

As per the datasheet, the BME280 I2C address is `111011X0`, where `X` is set by the SDO pin state. With SDO tied to GND, the address becomes `11101100` = **0xEC**.

## Register Configuration

Before reading data, the sensor must be configured via its control registers. Each measurement type (humidity, pressure, temperature) supports oversampling from ×1 to ×16, or can be skipped entirely.

### Humidity — CTRL_HUM Register (`osrs_h[2:0]`)

| osrs_h | Oversampling | Result              |
|--------|--------------|----------------------|
| 000    | Skipped      | Humidity disabled    |
| 001    | ×1           | 16-bit resolution    |
| 010    | ×2           | Reduced noise        |
| 011    | ×4           | Higher accuracy      |
| 100    | ×8           | Very stable reading  |
| 101    | ×16          | Maximum averaging    |

### Pressure — CTRL_MEAS Register (`osrs_p[2:0]`)

| osrs_p | Oversampling | Resolution (Filter Off) | Resolution (Filter On) |
|--------|--------------|---------------------------|---------------------------|
| 000    | Skipped      | Disabled                  | Disabled                  |
| 001    | ×1           | 16-bit                    | 20-bit                    |
| 010    | ×2           | 17-bit                    | 20-bit                    |
| 011    | ×4           | 18-bit                    | 20-bit                    |
| 100    | ×8           | 19-bit                    | 20-bit                    |
| 101    | ×16          | 20-bit                    | 20-bit                    |

### Temperature — CTRL_MEAS Register (`osrs_t[2:0]`)

| osrs_t | Oversampling | Resolution (Filter Off) | Resolution (Filter On) |
|--------|--------------|---------------------------|---------------------------|
| 000    | Skipped      | Disabled                  | Disabled                  |
| 001    | ×1           | 16-bit                    | 20-bit                    |
| 010    | ×2           | 17-bit                    | 20-bit                    |
| 011    | ×4           | 18-bit                    | 20-bit                    |
| 100    | ×8           | 19-bit                    | 20-bit                    |
| 101    | ×16          | 20-bit                    | 20-bit                    |

### CONFIG Register (0xF5)

Controls standby time, IIR filter coefficient, and SPI wire mode.

| Bits | Function            | Options                                                                 |
|------|----------------------|--------------------------------------------------------------------------|
| 7–5  | Standby Time (t_sb)  | `000`=0.5ms, `001`=62.5ms, `010`=125ms, `011`=250ms, `100`=500ms, `101`=1000ms, `110`=10ms, `111`=20ms |
| 4–2  | Filter Coefficient   | `000`=Off, `001`=2, `010`=4, `011`=8, `100`=16                          |
| 0    | SPI Mode             | `0`=4-wire, `1`=3-wire SPI                                               |

> **Note:** Writes to the CONFIG register while the sensor is in Normal mode may be ignored. Always configure it in Sleep mode for guaranteed updates.

Standby time combines with measurement time to define the sensor's output data rate (ODR) — shorter standby means faster updates but higher power draw; longer standby means slower updates but lower power consumption.

## Project Structure

```
TUT_BME280_I2C/
├── Core/
│   ├── Inc/
│   │   ├── BME280_STM32.h       # BME280 driver header
│   │   ├── main.h
│   │   └── ...
│   └── Src/
│       ├── BME280_STM32.c       # BME280 driver implementation
│       ├── main.c               # Application entry point
│       └── ...
├── Drivers/
│   ├── CMSIS/                   # ARM CMSIS core headers
│   └── STM32F1xx_HAL_Driver/    # ST HAL drivers
├── STM32F103C8TX_FLASH.ld       # Linker script
├── TUT_BME280_I2C.ioc           # STM32CubeMX configuration
└── README.md
```

## Getting Started

### Prerequisites

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- ST-Link drivers/utility installed
- BME280 sensor module (I2C variant)

### Build & Flash

1. Clone the repository:
   ```bash
   git clone https://github.com/himanshu17890/TUT_BME280_I2C-2.git
   ```
2. Open **STM32CubeIDE** → File → Open Projects from File System → select the cloned folder.
3. Build the project (Project → Build All, or the hammer icon).
4. Connect the ST-Link and flash (Run → Debug, or the bug icon).

### Configuration

The `.ioc` file can be opened directly in STM32CubeMX to modify pin assignments, clock configuration, or peripheral settings, then regenerate code from within STM32CubeIDE.

Sensor measurement settings (oversampling, filter, standby time, mode) are configured in `main.c` via:

```c
BME280_Config(OSRS_2, OSRS_16, OSRS_1, MODE_NORMAL, T_SB_0p5, IIR_16);
```

## Usage

Call `BME280_Measure()` inside your main loop to get the latest readings:

```c
float Temperature, Pressure, Humidity;

BME280_Measure(&Temperature, &Pressure, &Humidity);
```

- **Temperature** — output in °C
- **Pressure** — output in Pa (divide by 100 for hPa)
- **Humidity** — output in %RH

## Troubleshooting

| Issue                          | Possible Fix                                          |
|----------------------------------|--------------------------------------------------------|
| All readings are zero            | Check I2C wiring; confirm SDO is tied to GND           |
| No response from sensor          | Add 4.7kΩ pull-up resistors on SDA/SCL                 |
| Chip ID read fails               | Verify I2C address (`0xEC`) and power supply (3.3V)    |

## Reference

Based on the [ControllersTech BME280 STM32 I2C tutorial](https://controllerstech.com).

## License

This project is provided as-is for educational purposes. HAL drivers and CMSIS headers are © STMicroelectronics/ARM under their respective licenses (see `Drivers/*/License.md`).
