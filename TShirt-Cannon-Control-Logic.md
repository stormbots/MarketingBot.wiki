# TShirt Cannon Control Logic

The cannon is controlled using a finite state machine. This method was chosen for clarity in the robot code and state: By strictly declaring the state of each individual mechanism in every state, we can ensure nothing is "left open" accidentally when stepping through complicated processes. This also simplifies human input, and ensures it's handled only when it's appropriate to do so.


## Current State diagram
The T-shirt cannon has three basic states: 

```mermaid
graph TD

IDLE-->FIRING-->IDLE
IDLE-->LOADING-->IDLE

```
The controller transitions between these three basic states. 


The complete transition diagram is as follows:


```mermaid
stateDiagram-v2
direction TB

[*]--> STARTUP
STARTUP-->IDLE

IDLE-->IDLE_READY : Fire switch\ndisengaged
IDLE_READY-->FIRING : Fire Switch\n engaged
IDLE_READY-->MANUAL_LOADING : Loading Switch\n engaged



FIRING --> RECOVERY
RECOVERY --> RELOAD_UNLOCKED
RELOAD_UNLOCKED --> RELOAD_LOCKED
RELOAD_LOCKED --> PRESSURIZING
PRESSURIZING-->IDLE


MANUAL_LOADING --> MANUAL_RELOAD_UNLOCKED : Manual Load Switch
MANUAL_RELOAD_UNLOCKED-->MANUAL_RELOAD_LOCKED
MANUAL_RELOAD_LOCKED-->IDLE
```

Unless indicated, transitions between states are handled automatically, via timer or sensor. 

For safety purposes, the idle state is split in two: `IDLE` AND `IDLE_READY`. This is to ensure that if the robot enters `IDLE` with the Firing Switch engaged, the robot will _not_ fire until the user has disengaged and re-engaged the switch. This prevents repated/looping firing (leaving the switch engaged), or by accidentally setting the Firing switch during loading.


## Cannon Angle

The cannon angle operates independently outside of the state machine, since it's motion does not meaningfully impact the other processes.

The cannon's angle is follows the position of the joystick: Up represents the max angle, down represents the minimum angle. This is handled by a small PID controller, which simply tracks to the appropriate position. 

However, on initial power on, the joystick may not match the robot's current position. In order to avoid surprising the driver with unexpected motions, the robot simply refuses to adjust the cannon angle until the joystick matches the relative position.
