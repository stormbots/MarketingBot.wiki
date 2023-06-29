# TShirt Cannon Control Logic

The cannon is controlled using a finite state machine. This method was chosen for clarity in the robot code and state: By strictly declaring the state of each individual mechanism in every state, we can ensure nothing is "left open" accidentally when stepping through complicated processes. This also simplifies human input, and ensures it's handled only when it's appropriate to do so.


## Current State diagram
The basic process is simply "wait for a button, fire, and then reset for the next shot".

Due to some messy hacks to facilitate reloading/repositioning the cannon, the current diagram is as follows:
```mermaid
graph TD;

STARTUP-->IDLE;

PRESSURIZING-->|Fire trigger released|IDLE;

IDLE-->|Fire Trigger|FIRING;
IDLE-->|Plate Release Unlocked|PLATE_RELEASE_UNLOCKED;
IDLE-->|Plate Release Locked|PLATE_RELEASE_LOCKED_RELATCHING;

PLATE_RELEASE_UNLOCKED-->|Plate release|IDLE;
PLATE_RELEASE_UNLOCKED-->|Plate release|PLATE_RELEASE_LOCKED_RELATCHING;

PLATE_RELEASE_LOCKED_RELATCHING-->PLATE_RELEASE_LOCKED;

PLATE_RELEASE_LOCKED-->|Plate release|IDLE;
PLATE_RELEASE_LOCKED-->|Plate release|PLATE_RELEASE_UNLOCKED;

FIRING --> RECOVERY;
RECOVERY --> RELOAD_UNLOCKED;
RELOAD_UNLOCKED --> RELOAD_LOCKED;
RELOAD_LOCKED --> PRESSURIZING
```

With a bit of code cleanup, we should be able to more properly model this as follows:

```mermaid
graph TD;

STARTUP-->IDLE;

PRESSURIZING-->|Fire trigger released|IDLE;

IDLE-->|Fire Trigger|FIRING;
IDLE-->|Plate Release Unlocked|PLATE_RELEASE_UNLOCKED;

PLATE_RELEASE_UNLOCKED-->|Plate Release Locked|PLATE_RELEASE_LOCKED_RELATCHING;
PLATE_RELEASE_LOCKED_RELATCHING-->PLATE_RELEASE_LOCKED;
PLATE_RELEASE_LOCKED-->IDLE;

FIRING --> RECOVERY;
RECOVERY --> RELOAD_UNLOCKED;
RELOAD_UNLOCKED --> RELOAD_LOCKED;
RELOAD_LOCKED --> PRESSURIZING
```

## Cannon Angle

The cannon angle operates independently outside of the state machine, since it's motion does not meaningfully impact the other processes.

The cannon's angle is determined by the joystick position: Up represents the max angle, down represents the minimum angle. This is handled by a small PID controller, which simply tracks to the appropriate position. 

However, on initial power on, the joystick may not match the robot's current position. In order to avoid surprising the driver with unexpected motions, the robot simply refuses to adjust the cannon angle until the joystick matches the relative position. 
