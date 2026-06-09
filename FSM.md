## FSM breakdown

The system utilizes **5 distinct operational states**:

1. **`COOP_OPEN`**: The door is fully open. The motor is off.
2. **`COOP_CLOSING`**: The motor is actively driving the door downward. Timer tracking is active.
3. **`COOP_CLOSED`**: The door is fully closed. The motor is off.
4. **`COOP_OPENING`**: The motor is actively driving the door upward. Timer tracking is active.
5. **`FORCE_REVERSE`**: The door was closing, but an entrance IR beam was blocked. The motor immediately reverses upward for safety.


### Crucial variables for edge-triggering and safety

To make the software remember your manual buttons and ignore conflicting day/night rules until the next sunrise or sunset, your code will track these global states:

* `uint8_t chicken_count`: Global counter. Incremented by the entrance IR gate handler (A -> B) and decremented (B -> A).
* `bool target_door_state_override`: Set to `true` when a human pushes a manual button. It tells the automated logic: *"Stay in this state, a human commanded it. Do not automatically switch back until the sun changes position."*
* `bool last_light_state`: Stores whether the *previous* loop iteration was `DAY` or `NIGHT`. By comparing the new reading to this variable, you can detect the exact *edge* transition (the moment day turns to night, or night turns to day).


### Complete State Transition Rules

#### 1. State: `COOP_OPEN`

* **What it does:** Motor is off. Waits for it to become night or for a manual button push.
* **Transition Logic:**
* **Natural Transition:** If a **Day -> Night** edge transition is detected **AND** `target_door_state_override == false`:
* *Check Safety:* If `chicken_count == 0` (all chickens are inside) **AND** `perch_ir_gate == LOW` (chicken is verified on the roosting bar):
* Reset travel timer.
* Transition to **`COOP_CLOSING`**.


* *Else:* Hold door open and trigger an error alert (a chicken is missing or not on its perch!).


* **Manual Trigger:** If the **Manual Close Button** is pressed:
* Set `target_door_state_override = true`.
* Reset travel timer.
* Transition to **`COOP_CLOSING`**.





#### 2. State: `COOP_CLOSING`

* **What it does:** Motor spins in the close direction.
* **Transition Logic:**
* **Time limit reached:** If `elapsed_time >= N_seconds`:
* Stop the motor.
* Transition to **`COOP_CLOSED`**.


* **Safety Intercept:** If *either* Entrance IR Beam A or Beam B is broken mid-transit:
* Stop the motor immediately.
* Reset safety timer.
* Transition to **`FORCE_REVERSE`**.





#### 3. State: `COOP_CLOSED`

* **What it does:** Motor is off. Coops are locked down for the night.
* **Transition Logic:**
* **Natural Transition:** If a **Night -> Day** edge transition is detected:
* Reset your override flag: `target_door_state_override = false`. (This clears any manual overrides from yesterday!).
* Reset travel timer.
* Transition to **`COOP_OPENING`**.


* **Manual Trigger:** If the **Manual Open Button** is pressed:
* Set `target_door_state_override = true`.
* Reset travel timer.
* Transition to **`COOP_OPENING`**.





#### 4. State: `COOP_OPENING`

* **What it does:** Motor spins in the open direction.
* **Transition Logic:**
* **Time limit reached:** If `elapsed_time >= N_seconds`:
* Stop the motor.
* Transition to **`COOP_OPEN`**.


* **Manual Intercept:** If the Manual Close Button is pressed while the door is moving up:
* Stop motor, switch direction register, reset travel timer, and transition back to **`COOP_CLOSING`**.





#### 5. State: `FORCE_REVERSE`

* **What it does:** Safety state when an entry beam is cut during closing. Spins the motor backward (opening direction) for a short safety duration (e.g., 3 seconds) to free any obstruction.
* **Transition Logic:**
* When safety reverse time is complete:
* Stop the motor.
* Transition to **`COOP_OPEN`**.
* *(Note: Because it is still nighttime, the door will safely stay open here because it will only try to auto-close when a fresh Day -> Night edge transition occurs tomorrow evening!)*





---

### What happens if you open it manually at night?

Let's trace your exact scenario through this FSM to prove it works:

1. It is night. The door is in **`COOP_CLOSED`**.
2. You press the **Manual Open Button**.
3. The system sets `target_door_state_override = true` and enters **`COOP_OPENING`**.
4. After $N$ seconds, it transitions to **`COOP_OPEN`**.
5. The loop continues to run. Because `target_door_state_override` is true, or because the Day $\rightarrow$ Night edge *already happened hours ago*, the system will **not** try to re-close the door. It stays wide open.
6. The sun rises. The system detects a **Night $\rightarrow$ Day** edge transition.
7. The sunrise logic forces `target_door_state_override = false` (resetting your override). The system enters **`COOP_OPENING`** (or stays open since it's already open) and goes back to fully automatic mode.
8. The next evening, a new **Day $\rightarrow$ Night** edge transition is detected. Since `target_door_state_override` is false, it automatically runs the safety counts and safely locks the door for the night.