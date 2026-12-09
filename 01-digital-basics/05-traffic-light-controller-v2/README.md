# Experiment 05: Pushbutton-Triggered Traffic Light Controller (v2)

## Overview
Building on Experiment 03, this updated version replaces the continuous fixed-timer loop with a pedestrian-activated traffic signal. By default, the road signal stays **Green** for normal traffic flow. When a user presses the tactile pushbutton, the controller holds **Green** for a minimum 3-second threshold (preventing sudden stops), transitions through a 2-second **Yellow** warning phase, and switches to **Red** for 5 seconds so people can safely cross before automatically returning to Green.

## Demonstrations
* **Interactive Simulation (Wokwi):** [Run Traffic Light v2 Simulation on Wokwi](https://wokwi.com/projects/480321284474101761)
*(Video walkthrough coming soon)*

## State Sequence & Timing Specification

| State | Condition / Phase | Active Pin | Duration | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Idle** | Button unpressed (`HIGH`) | Digital Pin 6 (Green) | Continuous | Default open-road traffic flow |
| **Phase 1** | Button pressed (`LOW`) | Digital Pin 6 (Green) | 3000 ms (3s) | Minimum green threshold before switching |
| **Phase 2** | Caution / Clear | Digital Pin 5 (Yellow) | 2000 ms (2s) | Warning buffer before stopping traffic |
| **Phase 3** | Stop / Cross | Digital Pin 4 (Red) | 5000 ms (5s) | Halts traffic for safe pedestrian crossing |

## Circuit Architecture
* **Microcontroller:** Arduino Uno
* **Outputs:**
  * **Green LED:** Digital Pin 6 → Series Resistor → Anode (`+`), Cathode (`-`) to GND rail.
  * **Yellow LED:** Digital Pin 5 → Series Resistor → Anode (`+`), Cathode (`-`) to GND rail.
  * **Red LED:** Digital Pin 4 → Series Resistor → Anode (`+`), Cathode (`-`) to GND rail.
* **Input:**
  * **Pushbutton:** Connected between Digital Pin 2 (`INPUT_PULLUP`) and the breadboard **GND** rail (active-low trigger).
* **Common Ground Return:** All LED cathodes and the pushbutton return path share the breadboard negative (`-`) rail connected back to Arduino **GND**.

## Source Code

```cpp
int redpin = 4;
int yellowpin = 5;
int greenpin = 6;


void setup() {
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(2, INPUT_PULLUP);
}

void loop() {
  int Value = digitalRead(2);
  if (Value == LOW)
  {
    digitalWrite(greenpin, HIGH);
    delay(3000);
    digitalWrite(greenpin, LOW);

    digitalWrite(yellowpin, HIGH);
    delay(2000);
    digitalWrite(yellowpin, LOW);

    digitalWrite(redpin, HIGH);
    delay(5000);
    digitalWrite(redpin, LOW);
  }
  else
  {
    digitalWrite(greenpin, HIGH);
  }
}
```
