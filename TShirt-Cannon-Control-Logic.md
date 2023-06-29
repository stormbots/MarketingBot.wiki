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
PLATE_RELEASE_LOCKED-->|Plate release|IDLE;

FIRING --> RECOVERY;
RECOVERY --> RELOAD_UNLOCKED;
RELOAD_UNLOCKED --> RELOAD_LOCKED;
RELOAD_LOCKED --> PRESSURIZING
```


