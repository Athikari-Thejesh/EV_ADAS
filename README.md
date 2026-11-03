# Real-Time EV Monitoring & ADAS Warning System

## Overview

A modular embedded firmware project built using the **STM32F103C8T6 (ARM Cortex-M3)** for real-time electric vehicle monitoring and Advanced Driver Assistance System (ADAS) warning functionality.

The system integrates ultrasonic distance measurement, vehicle parameter monitoring, collision warning logic, fault management, UART-based diagnostics, and a Python monitoring dashboard.

The firmware follows a modular architecture, separating sensor acquisition, vehicle monitoring, ADAS processing, fault handling, and communication into independent modules.

## Features

- Real-time EV parameter monitoring
- Three-channel ultrasonic distance measurement
- Forward Collision Warning (FCW)
- Blind Spot Detection (BSD)
- Time-to-Collision (TTC) warning logic
- Fault monitoring and handling
- UART-based diagnostic shell
- Sensor data acquisition and processing
- Modular embedded firmware architecture
- Python-based monitoring dashboard

## Hardware Requirements

| Component               | Purpose                              |
| ----------------------- | ------------------------------------ |
| STM32F103C8T6 Blue Pill | Main embedded controller             |
| HC-SR04 × 3             | Ultrasonic distance measurement      |
| Front Ultrasonic Sensor | Forward obstacle detection           |
| Left Ultrasonic Sensor  | Left-side monitoring                 |
| Right Ultrasonic Sensor | Right-side monitoring                |
| UART Interface          | Serial communication and diagnostics |
| ST-Link                 | Firmware programming and debugging   |

## Software and Development Tools

- STM32CubeIDE
- STM32CubeMX
- STM32 HAL
- CMSIS
- Embedded C
- Python
- Git and GitHub

## System Architecture

The system consists of multiple independent modules that communicate to perform vehicle monitoring and ADAS warning operations.

```mermaid
flowchart TD
    A[STM32F103C8T6<br/>ARM Cortex-M3]

    A --> B[EV Control Module]
    A --> C[Ultrasonic Module]
    A --> D[Fault Manager]

    C --> E[Front Sensor]
    C --> F[Left Sensor]
    C --> G[Right Sensor]

    E --> H[Sensor Data]
    F --> H
    G --> H

    B --> I[ADAS Module]
    H --> I

    I --> J[Forward Collision Warning]
    I --> K[Time-to-Collision]
    I --> L[Blind Spot Detection]

    J --> M[Warning and Status]
    K --> M
    L --> M

    D --> N[Fault Status]
    M --> O[UART Diagnostics]
    N --> O

    O --> P[Python Monitoring Dashboard]
```

## Firmware Architecture

The firmware is organized into separate modules instead of implementing the entire application inside `main.c`.

```mermaid
flowchart TD
    A[Application Layer]

    A --> B[EV Control]
    A --> C[ADAS Logic]

    C --> D[FCW]
    C --> E[TTC]
    C --> F[BSD]

    B --> G[Sensor Processing]
    D --> G
    E --> G
    F --> G

    G --> H[Ultrasonic Interface]
    H --> I[STM32 Hardware]
```

This modular architecture improves code organization, debugging, testing, and future development.

## Firmware Modules

### 1. EV Control Module

**Files:**

- `Core/Inc/ev_control.h`
- `Core/Src/ev_control.c`

The EV control module handles vehicle monitoring functionality and maintains the software representation of vehicle operating parameters.

It separates vehicle monitoring operations from ADAS decision-making logic, making both modules easier to maintain independently.

### 2. ADAS Module

**Files:**

- `Core/Inc/adas.h`
- `Core/Src/adas.c`

The ADAS module processes sensor information and evaluates warning conditions.

It contains three primary warning functions.

#### Forward Collision Warning (FCW)

The front ultrasonic sensor monitors the distance between the vehicle and an obstacle.

**Working flow:**

```mermaid
flowchart TD
    A[Front Ultrasonic Sensor] --> B[Distance Measurement]
    B --> C[ADAS Evaluation]
    C --> D{Warning Criteria Met?}
    D -->|Yes| E[Generate Collision Warning]
    D -->|No| F[Normal Operation]
```

The system evaluates measured distance and generates a warning condition when configured criteria are satisfied.

#### Blind Spot Detection (BSD)

The left and right ultrasonic sensors monitor the side regions around the vehicle.

- Left sensor: Left-side monitoring.
- Right sensor: Right-side monitoring.

```mermaid
flowchart TD
    A[Left Ultrasonic Sensor] --> C[ADAS Processing]
    B[Right Ultrasonic Sensor] --> C
    C --> D[Evaluate Side Distances]
    D --> E{Object Detected?}
    E -->|Yes| F[Generate BSD Warning]
    E -->|No| G[Normal Side Monitoring]
```

#### Time-to-Collision (TTC)

The system contains TTC-related warning logic to evaluate collision risk using available vehicle and distance information.

```mermaid
flowchart TD
    A[Vehicle Information] --> C[TTC Evaluation]
    B[Distance Information] --> C
    C --> D[Evaluate Collision Risk]
    D --> E{Warning Condition?}
    E -->|Yes| F[Generate TTC Warning]
    E -->|No| G[Normal Operation]
```

### 3. Ultrasonic Sensor Module

**Files:**

- `Core/Inc/ultrasonic.h`
- `Core/Src/ultrasonic.c`

Three HC-SR04 ultrasonic sensors are used to monitor the front, left, and right areas around the vehicle.

**Sensor arrangement:**

```text
                 FRONT
                   |
                   v
            +-------------+
            |   HC-SR04   |
            +-------------+
                   |
        +----------+----------+
        |                     |
        v                     v
  +-------------+       +-------------+
  | Left Sensor |       |Right Sensor |
  |   HC-SR04   |       |   HC-SR04   |
  +-------------+       +-------------+
```

The firmware generates an ultrasonic trigger signal and measures the returning echo duration to determine the distance.

#### Distance Calculation

The distance is calculated using the time taken by the ultrasonic pulse to travel to an obstacle and return.

[
Distance = \frac{Echo\ Time \times Speed\ of\ Sound}{2}
]

The division by two accounts for the round-trip travel of the ultrasonic pulse.

#### Sensor Processing Flow

```mermaid
flowchart TD
    A[Start Sensor Measurement] --> B[Trigger Sensor]
    B --> C[Generate Ultrasonic Pulse]
    C --> D[Measure Echo Duration]
    D --> E[Calculate Distance]
    E --> F[Update Sensor Data]
    F --> G[ADAS Processing]
    G --> H[Generate Warning or Status]
```

Sensor acquisition is separated from ADAS decision logic to maintain independent sensing and application layers.

### 4. Fault Management Module

**Files:**

- `Core/Inc/fault.h`
- `Core/Src/fault.c`

The fault-management module provides a dedicated location for handling system fault conditions.

Instead of distributing fault-handling functionality throughout the application, fault-related processing is maintained separately.

```mermaid
flowchart TD
    A[Hardware or Software Event] --> B[Fault Detection]
    B --> C[Fault Manager]
    C --> D[Fault State]
    D --> E[Diagnostic Output]
```

This structure supports future expansion of system diagnostics and error handling.

### 5. UART Diagnostic Shell

**Files:**

- `Core/Inc/uart_shell.h`
- `Core/Src/uart_shell.c`

A UART-based diagnostic shell is included for interacting with and monitoring the embedded firmware during development and testing.

```mermaid
flowchart TD
    A[PC or Serial Terminal] -->|UART Communication| B[UART Shell]
    B --> C[Firmware Modules]
    C --> D[System Information]
    D --> B
    B --> A
```

The diagnostic interface provides a practical method for observing system behavior without depending entirely on the debugger.

### 6. Python Monitoring Dashboard

**File:**

- `ev_dashboard.py`

A Python-based dashboard is included for higher-level monitoring of the embedded system.

It provides a convenient way to observe system information received from the STM32 through the UART interface.

```mermaid
flowchart TD
    A[STM32F103C8T6] -->|UART| B[Python Dashboard]
    B --> C[System Monitoring]
```

## Interrupt and Peripheral Integration

The project uses the STM32 peripheral and interrupt infrastructure.

**Relevant files:**

- `Core/Src/stm32f1xx_hal_msp.c`
- `Core/Src/stm32f1xx_it.c`

The firmware integrates multiple STM32 peripherals and embedded concepts:

- GPIO
- Hardware timers
- UART communication
- ADC-related functionality
- Interrupt handling
- Ultrasonic sensor interfaces

Peripheral configuration is maintained through STM32CubeIDE and the CubeMX project configuration.

## Overall System Data Flow

The following flow represents how sensor information moves through the application.

```mermaid
flowchart TD
    A[Ultrasonic Sensors] --> B[Front Sensor]
    A --> C[Left Sensor]
    A --> D[Right Sensor]

    B --> E[Distance Data]
    C --> E
    D --> E

    E --> F[ADAS Module]

    F --> G[FCW]
    F --> H[TTC]
    F --> I[BSD]

    G --> J[Warning and Status]
    H --> J
    I --> J

    J --> K[UART Shell]
    K --> L[Python Dashboard]

    M[EV Control Module] --> N[Vehicle Monitoring]
    N --> K

    O[Fault Manager] --> P[Fault Status]
    P --> K
```

Vehicle monitoring information is handled through the EV control module, while diagnostic and warning information is made available through the UART interface.

## Project Structure

```text
EV_ADAS/
│
├── ev_dash/
│   ├── Core/
│   │   ├── Inc/
│   │   │   ├── adas.h
│   │   │   ├── common.h
│   │   │   ├── ev_control.h
│   │   │   ├── fault.h
│   │   │   ├── main.h
│   │   │   ├── stm32f1xx_hal_conf.h
│   │   │   ├── stm32f1xx_it.h
│   │   │   ├── uart_shell.h
│   │   │   └── ultrasonic.h
│   │   │
│   │   ├── Src/
│   │   │   ├── adas.c
│   │   │   ├── ev_control.c
│   │   │   ├── fault.c
│   │   │   ├── main.c
│   │   │   ├── stm32f1xx_hal_msp.c
│   │   │   ├── stm32f1xx_it.c
│   │   │   ├── syscalls.c
│   │   │   ├── sysmem.c
│   │   │   ├── system_stm32f1xx.c
│   │   │   ├── uart_shell.c
│   │   │   └── ultrasonic.c
│   │   │
│   │   └── Startup/
│   │
│   ├── Drivers/
│   │   ├── CMSIS/
│   │   └── STM32F1xx_HAL_Driver/
│   │
│   ├── STM32F103C8TX_FLASH.ld
│   └── ev_dash.ioc
│
├── ev_dashboard.py
├── .gitignore
└── README.md
```

Build output such as the STM32CubeIDE `Debug/` directory is intentionally excluded from version control.

## Testing and Validation

The system can be tested in multiple stages.

### 1. Ultrasonic Sensor Testing

Verify:

- Ultrasonic trigger generation.
- Echo measurement.
- Distance calculation.
- Front sensor response.
- Left sensor response.
- Right sensor response.

### 2. ADAS Testing

Test different obstacle positions and distances.

```mermaid
flowchart TD
    A[Start Testing] --> B{Obstacle Detected?}
    B -->|No| C[Normal Operation]
    B -->|Yes| D[Distance Evaluation]
    D --> E[ADAS Decision]
    E --> F[Warning Condition]
```

### 3. Fault Testing

Test expected fault and error conditions and verify that the fault-management module reports the corresponding system state.

### 4. UART Testing

Verify:

- UART communication.
- Diagnostic output.
- Shell interaction.
- Runtime system information.

### 5. Dashboard Testing

Verify that the Python dashboard receives and displays the expected information from the embedded system.

## Build and Run

### 1. Clone the Repository

```bash
git clone https://github.com/Athikari-Thejesh/EV_ADAS.git
```

### 2. Open the Project

Open the following directory using STM32CubeIDE:

```text
ev_dash/
```

### 3. Import the Project

The project includes its STM32CubeIDE and CubeMX configuration file:

```text
ev_dash.ioc
```

Import or open the project in STM32CubeIDE.

### 4. Build the Firmware

In STM32CubeIDE:

```text
Project → Build Project
```

### 5. Program the STM32

Connect the STM32F103C8T6 board using an appropriate ST-Link programming/debugging interface and flash the generated firmware.

### 6. Monitor the System

Connect the UART interface to a serial terminal and observe the diagnostic information generated by the firmware.

The Python dashboard can also be used for higher-level system monitoring.

## Engineering Approach

The project follows a layered firmware architecture:

```text
+-----------------------------------+
|        Application Logic          |
|       EV Control + ADAS           |
+-----------------------------------+
|        Sensor Processing          |
|        Ultrasonic Module          |
+-----------------------------------+
|       Diagnostics / Faults        |
|        UART Shell + Fault         |
+-----------------------------------+
|          STM32 HAL / CMSIS        |
+-----------------------------------+
|           STM32F103C8T6           |
|           ARM Cortex-M3            |
+-----------------------------------+
```

This separation keeps hardware interaction, sensor processing, application logic, and diagnostics independently manageable.

## Embedded Concepts Demonstrated

- Embedded C programming
- ARM Cortex-M firmware development
- STM32 peripheral programming
- STM32 HAL and CMSIS
- GPIO control
- Timer-based measurement
- Interrupt handling
- UART communication
- Ultrasonic sensor interfacing
- Real-time sensor processing
- Modular firmware architecture
- Fault handling
- Diagnostic interfaces
- Sensor-to-application data flow
- Hardware-software integration
- Python-based embedded-system monitoring
- Git and GitHub version control

## Limitations

This project is a prototype embedded-system implementation and is not intended for deployment in a production vehicle.

The ultrasonic sensing and ADAS functionality are intended for embedded-system development and demonstration purposes.

A production automotive ADAS system requires more advanced sensing, redundancy, diagnostics, validation, cybersecurity, functional-safety processes, and automotive-grade hardware.

## Future Improvements

- CAN-based vehicle communication
- Advanced sensor fusion
- Additional vehicle parameters
- Improved collision prediction
- More robust fault diagnostics
- Data logging
- Hardware-in-the-loop testing
- Automated firmware testing
- Additional diagnostic commands
- Production-oriented bootloader
- Firmware update mechanism
- Advanced vehicle communication interfaces

## Technologies Used

| Category        | Technologies               |
| --------------- | -------------------------- |
| Microcontroller | STM32F103C8T6              |
| Processor       | ARM Cortex-M3              |
| Programming     | Embedded C, Python         |
| Firmware        | STM32 HAL, CMSIS           |
| Communication   | UART                       |
| Sensors         | HC-SR04 Ultrasonic Sensors |
| Development     | STM32CubeIDE, STM32CubeMX  |
| Version Control | Git, GitHub                |
