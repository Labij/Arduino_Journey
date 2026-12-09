# 01. Digital Basics

This module covers fundamental microcontroller GPIO (General Purpose Input/Output) concepts: driving loads, managing logic voltage levels (5V / 0V), software timing modulation, and protecting circuits using series resistors.

## 🚀 Completed Experiments

### 1. [01-external-led-blink](./01-external-led-blink)
- **Concepts**: `pinMode(OUTPUT)`, `digitalWrite()`, series current protection, adapting resistor values under real-world constraints.
- **Hardware**: Arduino Pin 12, 10kΩ resistor, Red LED.

### 2. [02-emergency-strobe-controller](./02-emergency-strobe-controller)
- **Concepts**: Dual-channel GPIO control, multi-pulse strobe timing, common ground rail, emergency light pattern.
- **Hardware**: Arduino Pins 12 & 13, dual series resistors, Red & Blue LEDs.

### 3. [03-traffic-light-controller](./03-traffic-light-controller)
- **Concepts**: Multi-state sequential timing, intersection safety logic, 3-channel digital output orchestration.
- **Hardware**: Arduino Pins 8 (Red), 7 (Yellow), 4 (Green), series resistors, common ground rail.

### 4. [04-pushbutton-led-control](./04-pushbutton-led-control)
- **Concepts**: Digital input reading with `digitalRead()`, internal pull-up configuration (`INPUT_PULLUP`), active-low button logic, conditional LED control.
- **Hardware**: Arduino Pin 2 (Pushbutton to GND), Pin 12 (Red LED + series resistor).

### 5. [05-traffic-light-controller-v2](./05-traffic-light-controller-v2)
- **Concepts**: Combining `INPUT_PULLUP` button triggers with sequential traffic light states, minimum green threshold timing, default idle state handling.
- **Hardware**: Arduino Pin 2 (Pushbutton to GND), Pins 4 (Red), 5 (Yellow), 6 (Green), series resistors, common ground rail.
