# Chassis Hardware

The device connectivity diagram is as follows:
```mermaid
graph LR;

subgraph power [Power Distribution]
    direction LR

    Battery-->Breaker
    Breaker-->PDP[Power\nDistribution\nPanel\n\n\n\n\n\n];

    PDP-->|12V|Compressor;

    PDP-->|12V|MD1(Motor Driver 1)
    PDP-->|12V|MD2(Motor Driver 2)
    PDP-->|12V|MD3(Motor Driver 3)
    PDP-->|12V|MD4(Motor Driver 4)

    MD1-->M1(Motor 1)
    MD2-->M2(Motor 2)
    MD3-->M3(Motor 3)
    MD4-->M4(Motor 4)

    M1-->LeftWheel((Left Wheel))
    M2-->LeftWheel((Left Wheel))
    M3-->RightWheel((Right Wheel))
    M4-->RightWheel((Right Wheel))
end

subgraph pnuematics90 ["Pnuematic Routing (120psi)"]
    direction LR
    Compressor -.-> tank([Pressure Tank])

    tank -.-> Regulator(60PSI Regulator)
    tank -.-> dumpvalve[Dump Valve]
    tank -.-> gauge[Pressure Gauge]
end

subgraph pnuematics60 ["Pnuematic Routing (60psi)"]
    direction LR
    shiftervalve["Shifting Valve\n(not connected)"]
    Regulator -.-> shiftervalve
    shiftervalve -.->shiftSolenoidLeft>Left Shifter]
    shiftervalve -.->shiftSolenoidRight>Left Shifter]     
    
    %%shiftSolenoidLeft ==> LeftWheel
    %%shiftSolenoidRight ==> RightWheel

    regulator-.->modulevalve[Module Valve]
end

subgraph moduleconnector
    ModularConnector[[Connector to\ntop mudule]]

    modulevalve --> ModularConnector
    radioout --> ModularConnector
    breaker-->ModularConnector
end


subgraph control [Control + Low Power Circuits]
    controlboard[[Teensy Control Board]]
    transciever[Radio Transciever]

    controlboard-->MD1
    controlboard-->MD2
    controlboard-->MD3
    controlboard-->MD4

    controlboard-- Radio Out --> ModularConnector

    controlboard-->transciever

    %% Not currently connected
    %%controlboard ---x shiftervalve
end

```

