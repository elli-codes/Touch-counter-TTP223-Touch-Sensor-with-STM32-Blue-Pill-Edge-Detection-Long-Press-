# Touch-counter-TTP223-Touch-Sensor-with-STM32-Blue-Pill-Edge-Detection-Long-Press-

## 7-Segment Display Control | Edge Detection | Long Press Detection

## 1. Project Overview

In this project, an STM32F103C8T6 (Blue Pill) microcontroller is used to interface with a TTP223 capacitive touch sensor and control a 7-segment display.

The project demonstrates how to read a digital input signal, detect touch events, distinguish between pressing and releasing events, and implement a basic long-press detection mechanism.

The main functionality is:

- A short touch increments the displayed digit.
- The display counts from 0 to 9 and returns to 0 after 9.
- A long touch resets the displayed digit to 0.
- Rising Edge Detection ensures that holding the sensor does not continuously increment the counter.
- Falling Edge Detection identifies when the touch is released.

This project is also an introduction to event detection and digital input processing in embedded systems.

## 2. Hardware Requirements

| Component         | Description                    |
| ----------------- | ------------------------------ |
| STM32F103C8T6     | Blue Pill development board    |
| TTP223            | Capacitive touch sensor module |
| 7-Segment Display | Single-digit display           |
| Breadboard        | Circuit assembly               |
| Jumper Wires      | Electrical connections         |

## 3. Pin Connections

### TTP223 Touch Sensor

| TTP223 Pin | STM32 Pin |
| ---------- | --------- |
| OUT        | PA0       |
| GND        | GND       |
| VCC        | 3.3V      |

**Important electrical note:** The STM32F103 GPIO pins operate with 3.3V logic. If the TTP223 module is powered from 5V, its output voltage may also reach 5V, depending on the module's output configuration. Do not connect a potentially 5V output directly to PA0. Powering the module from 3.3V is the recommended arrangement for this project, provided the module supports that supply voltage.

### 7-Segment Display

The seven segment control signals are connected to GPIO pins PA5–PA11.

| STM32 Pin | Function       |
| --------- | -------------- |
| PA5       | Segment output |
| PA6       | Segment output |
| PA7       | Segment output |
| PA8       | Segment output |
| PA9       | Segment output |
| PA10      | Segment output |
| PA11      | Segment output |

The segment bit patterns in the code assume a particular display wiring and segment order. Verify the common-anode/common-cathode type and segment connections before using the patterns.

## 4. How Does the TTP223 Work?

The TTP223 is a capacitive touch sensor IC. It detects changes in capacitance when a finger approaches or touches its sensing area.

Instead of requiring the microcontroller to measure capacitance directly, the TTP223 processes the touch internally and provides a digital output signal.

In this project, the STM32 reads the sensor's output through PA0.

The program treats this output similarly to a digital push button:

- `GPIO_PIN_SET` (HIGH): Touch detected.
- `GPIO_PIN_RESET` (LOW): No touch detected.

This description assumes the module is configured for active-HIGH operation.

## 5. Understanding the Main Variables

Three variables are used to detect touch events and measure how long the sensor remains active.

### `cur` — Current State

Stores the current logic level read from the TTP223 output.

```c
cur = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0);
```

It represents the sensor's present state:

- `1`: Touch detected.
- `0`: No touch detected.

### `pre` — Previous State

Stores the sensor state from the previous loop iteration.

By comparing `cur` and `pre`, the program can determine whether the input signal has changed.

### `t` — Touch Duration Counter

Counts how many loop iterations occur while the sensor output remains HIGH.

```c
if (cur == 1)
{
    t++;
}
```

When the sensor is released, the counter is reset:

```c
if ((cur == 0) && (pre == 1))
{
    t = 0;
}
```

**Important:** `t` counts loop iterations, not actual milliseconds. Although the program includes `HAL_Delay(1)`, other instructions and execution overhead affect the loop period. Therefore, the current implementation provides a basic long-press demonstration rather than precise time measurement.

## 6. Edge Detection

### What Is Edge Detection?

Edge Detection is a technique used in embedded systems to detect a transition in a digital signal rather than continuously reacting to its logic level.

A digital signal has two possible states:

- LOW (0)
- HIGH (1)

There are two important transitions:

\<details> \<summary>Rising Edge (LOW → HIGH)\</summary>

A Rising Edge occurs when a digital signal changes from LOW to HIGH.

For example, when a finger touches the TTP223 sensor, its output changes from LOW to HIGH.

```text
LOW  ─────────┐
              │
              └──────── HIGH

              ↑
          Rising Edge
```

In this project:

```c
if ((cur == 1) && (pre == 0))
{
    i++;
    i = i > 9 ? 0 : i;
}
```

The condition checks two things:

1. `cur == 1`: The current sensor state is HIGH.
2. `pre == 0`: The previous sensor state was LOW.

Both conditions must be true.

Therefore, the counter increments only when the signal changes from LOW to HIGH.

**Why is this useful?**

Without edge detection, the counter could increment repeatedly while the finger remains on the sensor.

With Rising Edge Detection, one continuous touch produces one increment.

\</details>

\<details>
\<summary>Falling Edge (HIGH → LOW)\</summary>

A Falling Edge occurs when a digital signal changes from HIGH to LOW.

For example, when the finger is removed from the TTP223 sensor, its output returns to LOW.

```text
HIGH ─────────┐
              │
              └──────── LOW

              ↓
          Falling Edge
```

In this project:

```c
if ((cur == 0) && (pre == 1))
{
    t = 0;
}
```

The condition identifies the transition from HIGH to LOW.

It means:

1. The current state is LOW.
2. The previous state was HIGH.

When this transition occurs, the touch-duration counter is reset.

\</details>

### Understanding the Four Possible Transitions

| Previous (`pre`) | Current (`cur`) | Meaning                             |
| ---------------- | --------------- | ----------------------------------- |
| 0                | 0               | No change; sensor remains untouched |
| 0                | 1               | Rising Edge; touch begins           |
| 1                | 1               | No change; finger remains on sensor |
| 1                | 0               | Falling Edge; touch ends            |

This comparison is the foundation of edge detection.

### Why Must We Update `pre`?

At the end of every loop iteration, the program executes:

```c
pre = cur;
```

This is essential.

It saves the current state so that it becomes the previous state in the next iteration.

Without this assignment, the program would not have an updated previous state, and edge detection would not work correctly.

## 7. Long Press Detection

### What Is a Long Press?

A Long Press occurs when an input remains active continuously for a specified duration.

Unlike a normal touch event, which is detected at the moment the signal changes from LOW to HIGH, a long press depends on how long the signal stays HIGH.

In this project, the following code is used:

```c
if (cur == 1)
{
    t++;
}
```

Every time the loop runs while the sensor is HIGH, `t` increases.

When the counter reaches 1000:

```c
if (t == 1000)
{
    i = 0;
}
```

The displayed digit is reset to zero.

### Long Press Logic

The overall process is:

1. The finger touches the sensor.
2. The output changes from LOW to HIGH.
3. Rising Edge Detection increments the digit once.
4. While the finger remains on the sensor, `t` continues increasing.
5. When `t` reaches 1000, the displayed digit is reset to zero.
6. When the finger is released, Falling Edge Detection resets `t` to zero.

### Short Touch vs. Long Press

| Input Action     | Program Behavior              |
| ---------------- | ----------------------------- |
| Short touch      | Increment the digit once      |
| Continuous touch | Keep counting loop iterations |
| Long touch       | Reset the digit to zero       |
| Release          | Reset the duration counter    |

**Note:** For accurate long-press timing, a hardware timer or `HAL_GetTick()` should be used instead of counting loop iterations. A more robust implementation should also prevent repeated long-press actions while the sensor remains active.

## 8. Debouncing and Touch Stability

### What Is Debouncing?

Debouncing is a technique used to prevent multiple detections caused by unstable transitions in a digital input signal.

Mechanical push buttons can produce rapid HIGH/LOW fluctuations when pressed or released. These fluctuations are called contact bounce.

A capacitive touch sensor such as the TTP223 does not have mechanical contacts, but its output may still be affected by noise, sensitivity, or unstable touch conditions.

In this project, the following delay is used:

```c
HAL_Delay(20);
```

It introduces a short delay after detecting a touch.

This is a simple approach, but it is important to understand that a delay alone is not a complete debouncing solution. A more reliable implementation would verify that the input remains stable for a defined period before accepting the event.

## 9. 7-Segment Display Logic

The following array stores the segment patterns for digits 0–9:

```c
unsigned char digit[10] =
{
    0x3f, 0x06, 0x5b, 0x4f, 0x66,
    0x6d, 0x7d, 0x07, 0x7f, 0x6f
};
```

Each hexadecimal value represents a combination of segment states.

The current digit is displayed using:

```c
HAL_GPIO_WritePin(GPIOA, (0x7f << 5), GPIO_PIN_RESET);
HAL_GPIO_WritePin(GPIOA, (digit[i] << 5), GPIO_PIN_SET);
```

The first instruction clears the seven segment outputs.

The second instruction sets the outputs according to the bit pattern corresponding to the current digit.

The counter is limited to the range 0–9:

```c
i++;
i = i > 9 ? 0 : i;
```

The conditional operator `?:` checks whether `i` is greater than 9. If it is, the counter returns to zero.

## 10. Program Flow

```text
             Start
               |
          Initialize HAL
               |
       Configure System Clock
               |
          Initialize GPIO
               |
          Enter While Loop
               |
       Read TTP223 Output
               |
        Is Current State HIGH?
          /           \
        Yes            No
         |              |
      t = t + 1         |
         |              |
         └──────┬───────┘
                |
      Is Rising Edge Detected?
          /           \
        Yes            No
         |              |
    Increment Digit     |
         |              |
         └──────┬───────┘
                |
      Is Falling Edge Detected?
          /           \
        Yes            No
         |              |
       Reset t          |
         |              |
         └──────┬───────┘
                |
          Is t == 1000?
          /           \
        Yes            No
         |              |
     Reset Digit        |
         |              |
         └──────┬───────┘
                |
          Update `pre`
                |
          Repeat Loop
```

## 11. Key Embedded Systems Concepts

This project introduces several important concepts:

- **Digital Input:** Reading a HIGH or LOW signal from a GPIO pin.
- **GPIO Configuration:** Configuring PA0 as an input and PA5–PA11 as push-pull outputs.
- **Rising Edge Detection:** Detecting the transition from LOW to HIGH.
- **Falling Edge Detection:** Detecting the transition from HIGH to LOW.
- **Long Press Detection:** Identifying an input that remains active for a specified duration.
- **Debouncing:** Handling unstable input transitions.
- **State Comparison:** Comparing current and previous input states to detect events.

## 12. Possible Improvements

The project can be extended with:

- Accurate long-press timing using `HAL_GetTick()` or a hardware timer.
- A more reliable software debouncing method.
- Separate actions for short press and long press.
- External interrupt-based input detection.
- Support for multiple touch sensors.
- A more modular GPIO and display-control structure.

## 13. Conclusion

This project demonstrates how a simple digital input can be used to create event-based control logic in an STM32 microcontroller.

The most important concept is the difference between detecting a signal level and detecting a signal transition.

By comparing the current and previous states, the microcontroller can identify the exact moment a touch begins or ends. This makes it possible to implement features such as single-touch counting and long-press detection.

Understanding these techniques is useful for developing embedded systems involving buttons, touch sensors, switches, user interfaces, and other digital input devices.

---

**Microcontroller:** STM32F103C8T6 (Blue Pill)
**Sensor:** TTP223 Capacitive Touch Sensor
**Development Environment:** STM32CubeMX / STM32 HAL
**Programming Language:** C

🎥 Video tutorial:https://youtu.be/WFBcTwCO9nk
