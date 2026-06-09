# Smart chicken coop

## 1. Project description
The Smart Chicken Coop is an automated safety and monitoring system designed to manage a coop door and track a chicken's movements. At its core, the project uses an ATmega328P microcontroller (eg. Arduino Nano) to handle two main jobs: automating the door based on real world conditions, and keeping the chicken safe from predators.

Instead of just opening and closing the door blindly on a simple timer, the system uses "smart" logic. It reads light levels from multiple angles to decide when it is day or night, counts when the chicken walks in or out of the coop and verifies that the chicken is safely resting on its perch before shutting the door for the night. It also includes manual control buttons that let a human take over at any time, with a built in software memory that resets back to automatic mode when the next sunrise or sunset happens.


### Architectural execution modalities
To demonstrate architectural depth, the project firmware and documentation explicitly contrast two implementation paradigms:
* **Option X (High-Level Framework):** Written utilizing standard object-oriented Arduino core library mappings (`analogRead()`, `attachInterrupt()`, `analogWrite()`) to establish an instant execution baseline.
* **Option Y (Low-Level Architecture):** Re-engineered entirely in bare-metal embedded C via direct hardware register configuration. Data acquisition and driving functions directly toggle the AVR MCU's internal internal registers (eg. `ADMUX`, `TCCR1A`, `EICRA`), optimizing execution speed and eliminating abstract software bloat.

---

## 2. Hardware architecture & signal routing block diagram
Every sensor, gate, and button utilizes its own isolated, dedicated input lane directly into the MCU to ensure high-speed state resolution and non-blocking operation.

```text
                      +---------------------------------------+
                      |         ATmega328P (8-bit MCU)        |
                      |        [Nano Board Architecture]      |
                      +---------------------------------------+
                         ^      ^      ^      ^      ^     |
         Analog Voltage  |      |      |      |      |     v
     +-------------------+      |      |      |      |  +-----------+   PWM Wave  +-----------+
     |             +------------+      |      |      |  | Hardware  |------------>| H-Bridge  |
     |             |                   |      |      |  |  Timer1   |             | (L293D IC)|
+----------+ +----------+              |      |      |  +-----------+             +-----------+
|  Light   | |  Light   |              |      |      |                                  |
| Sensor 1 | | Sensor 2 |              |      |      |                                  v
+----------+ +----------+              |      |      |                            +-----------+
                                       |      |      |                            | Coop Door |
                  Digital Edge High    |      |      |                            +-----------+
              +------------------------+      |      |
              |                               |      |
        +----------+                          |      | Hardware ISR Edge 
        | Dual IR  |                          |      |
        | Entrance |                          |      |
        +----------+   Digital High/Low Input |      |
                          +-------------------+      |
                          |                          |
                    +----------+                +----------+
                    | Perch IR |                |  Manual  |
                    |   Gate   |                |  Buttons |
                    +----------+                +----------+


```

---

## 3. Components breakdown
#### 1. ATmega328P microcontroller (Arduino Nano)
This is the central control unit of the entire project. It constantly reads data from all the sensors, performs calculations, and outputs commands to move the door motor.

#### 2. Light sensors x2 (LDRs)
These two sensors measure the brightness of the environment. Because they are placed in different spots on the coop, the microcontroller can average their readings together. 
If a bird steps in front of one sensor, or a tree casts a temporary shadow on it, the system won't get tricked into thinking it is suddenly nighttime. The software smooths out the averaged data so the door only moves when day truly transitions to night, or vice versa.

#### 3. Dual entrance infrared (IR) gates
Two infrared beams (Beam A and Beam B) are placed right at the coop's entrance door. When the chicken walks through, it breaks the beams one after the other.
If the chicken breaks Beam A then Beam B, the microcontroller knows the chicken has entered and adds +1 to a global chicken counter. If it breaks Beam B then Beam A, it means the chicken exited and subtracts 1. This allows the system to always know if the chicken is safely inside.

#### 4. Roosting perch IR gate
This is a third independent infrared beam positioned right across the bar where the chicken sleeps (the perch). Even if the entrance counter gets confused, the system checks this perch sensor when night falls. If the beam is unbroken, it means the chicken isn't on its bed yet. The system will refuse to close the door and will trigger a safety hold until the chicken is safely in place.

#### 5. 12V DC Gearmotor & L293D H-Bridge Driver
The gearmotor physically pulls the door open or drives it closed. The L293D H-Bridge is an integrated circuit that lets the low-power microcontroller safely control the high-power 12V motor, allowing it to spin both forwards and backwards.

#### 6. Manual buttons
Two physical push buttons let you manually command the door to open or close immediately, bypassing the automation and allowing human intervention.

---
## 4. The FSM breakdown

The system utilizes 5 distinct operational states:

1. **`COOP_OPEN`**: The door is fully open. The motor is off.
2. **`COOP_CLOSING`**: The motor is actively driving the door downward. Timer tracking is active.
3. **`COOP_CLOSED`**: The door is fully closed. The motor is off.
4. **`COOP_OPENING`**: The motor is actively driving the door upward. Timer tracking is active.
5. **`FORCE_REVERSE`**: The door was closing, but an entrance IR beam was blocked. The motor immediately reverses upward for safety.


#### Crucial variables for edge-triggering and safety

To make the software remember your manual buttons and ignore conflicting day/night rules until the next sunrise or sunset, your code will track these global states:

* `uint8_t chicken_count`: Global counter. Incremented by the entrance IR gate handler (A -> B) and decremented (B -> A).
* `bool target_door_state_override`: Set to `true` when a human pushes a manual button. It tells the automated logic: *"Stay in this state, a human commanded it. Do not automatically switch back until the sun changes position."*
* `bool last_light_state`: Stores whether the *previous* loop iteration was `DAY` or `NIGHT`. By comparing the new reading to this variable, you can detect the exact *edge* transition (the moment day turns to night, or night turns to day).

---

## 5. Workload distribution & task definition

### Group member 1: multi-sensor firmware stack, filtering & tracking logic
* **Task 1.1: Spatial light acquisition framework**
  * *Option X:* Implement a timed polling loop utilizing standard `analogRead()` mappings to process values from two pins.
  * *Option Y:* Write custom low-level configuration modules setting the `ADCSRA` register, enabling the ADC block, setting a 1:128 prescaler, and manipulating `ADMUX` selection lines to alternate reads between ADC0 and ADC1 pins.
* **Task 1.2: Mathematical averaging & first-order low-pass filter**
  * Construct a centralized sensor fusion function that sums the 10-bit analog integers and calculates the spatial arithmetic mean.
  * Write a discrete time-invariant low-pass filter algorithm in native C to filter out high-frequency environmental noise or sudden localized shadows.
* **Task 1.3: Dual beam entrance directional logic & perch validation**
  * *Option X:* Bind external interrupt routines using `attachInterrupt()` on Pins 2 and 3.
  * *Option Y:* Write custom hardware ISR loops handling the `INT0_vect` and `INT1_vect` entry points. Track time intervals between sequential edge breaks to mathematically verify chicken presence steps.
  * Map the perch IR gate input and integrate the safety check conditional statement into the firmware execution code.

### Group member 2: CAD design, mechanical actuation & main FSM
* **Task 2.1: 3D CAD modeling & structural fabrication**
  * Design a custom physical coop door and doorframe assembly using CAD software (e.g., Fusion360/SolidWorks) optimized for 3D printing.
  * Incorporate mounting points for the 12V DC gearmotor, the linear translation mechanism (rack-and-pinion or pulley system), and integrated structural housings for the entrance IR sensors.
* **Task 2.2: Hardware PWM actuation control**
  * *Option X:* Drive H-bridge direction lines using `digitalWrite()` pins and output velocity ramping values using `analogWrite()`.
  * *Option Y:* Initialize Timer1 inside the ATmega328P to execute Fast PWM mode with non-inverting outputs. Directly write to `OCR1A` and `OCR1B` match registers to programmatically step up/down motor velocity curves smoothly for soft-start and soft-stop operations.
* **Task 2.3: Manual overrides & core finite state machine (FSM)**
  * Configure tactile push-buttons to trigger hardware interrupts with debouncing routines for instantaneous physical system overrides.
  * Architect and program the central finite state machine handling global system modes (`COOP_OPEN`, `COOP_CLOSING`, `COOP_CLOSED`, `COOP_OPENING`, `FORCE_REVERSE`), unifying sensor inputs, directional entry logs, and mechanical limits.

---

## 6. Required materials & sourcing

| Material Component Description | Qty | Target Application / Notes | Sourcing / Cost |
| --- | --- | --- | --- |
| ATmega328P Development Board | 1 | Arduino Nano V3 Compatible Board (with CH340 chip) | €3.95 ([roboter-bausatz↗](https://www.roboter-bausatz.de/p/nano-mega328p-v3.0-usb-ch340-modul)) |
| L293D Dual H-Bridge Motor Driver IC | 1 | Standard 16-pin DIP packaging for breadboard mounting | Lab Inventory / €3,15 ([roboter-bausatz↗](https://www.roboter-bausatz.de/p/mini-motortreiber-l293d)) |
| 12V DC Gearmotor (Metal Gear) | 1 | High-torque mechanical power for the door. (Model 25GA370, 12V, 100 RPM). | €9.75 ([Roboter-Bausatz ↗](https://www.roboter-bausatz.de/p/dc-motor-mit-metallgetriebe-25ga370-12v-100-rpm)) |
| 12V DC Power Supply (Netzteil) | 1 | Essential external power source for the motor. (12V, 1A or 2A, 5.5x2.1mm plug). | ~€5.90 ([BerryBase ↗](https://www.berrybase.de/strom/netzteile/stecker-tischnetzteile-mit-hohlstecker/)) |
| DC Jack to Screw Terminal Adapter | 1 | Allows you to plug the 12V power supply directly into wires going to the L293D board without cutting cables. | ~€1.00 (Search: "DC Hohlstecker Schraubklemme" on BerryBase) |
| Active Infrared Barrier Pairs | 3 | Through-beam transmitter and receiver sets (5V logic) for the entrance counters and perch safety check. | ~€4.00/ea ([Eckstein Shop ↗](https://eckstein-shop.de/)) |
| Photoresistors (5mm LDR) | 2 | Light-dependent tracking for the dual-point spatial sensing (Day/Night transition). | ~€0.50/ea ([Roboter-Bausatz ↗](https://www.roboter-bausatz.de/projekte/lichtsensor-fotowiderstand-mit-arduino-auslesen)) |
| Tactile Input Switches | 1 | Pack of 10 micro-switches (e.g., 12x12mm) for mechanical override triggers (Manual Open/Close). | €1.29 ([Roboter-Bausatz ↗](https://www.roboter-bausatz.de/p/10x-taster-druckknopf-microtaster-12x12x7-3mm-tht)) |
| Assorted Resistors, Wires & Breadboard | 1 | Pull-ups for buttons, 1kΩ / 10kΩ resistors for the LDR voltage dividers, and general circuit routing. | Lab Inventory |
| PLA Filament (3D Printing) | 1 | Material for printing custom door and structural frames (Task 2.1). | Lab Inventory / School FabLab |

---
