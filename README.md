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

| Component | Purpose |
|---|---|
| STM32F103C8T6 Blue Pill | Main embedded controller |
| HC-SR04 × 3 | Ultrasonic distance measurement |
| Front Ultrasonic Sensor | Forward obstacle detection |
| Left Ultrasonic Sensor | Left-side monitoring |
| Right Ultrasonic Sensor | Right-side monitoring |
| UART Interface | Serial communication and diagnostics |
| ST-Link | Firmware programming and debugging |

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

\[
Distance = \frac{Echo\ Time \times Speed\ of\ Sound}{2}
\]

The division by two accounts for the round-trip travel of the ultrasonic pulse.

#### Sensor Processing Flow

```mermaid
flowchart TD
    A[Start Sensor Measurement] --> B[Trigger Sensor
