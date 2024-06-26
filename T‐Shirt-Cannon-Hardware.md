```mermaid
graph LR

subgraph connector
    pnuematics[Pnuematics in]
    pwm(PWM Radio Control)
    12vinput[12V Battery Power]
end

12vinput-->12v
12v[12V Fuse Box]


5vreg[5v Regulator]
12v-->5vreg
5vreg-->teensy

teensy-->anglemotordriver
teensy-->revolvermotordriver
angleencoder --> teensy

12v-->relay1
12v-->relay2
12v-->relay3

teensy--> relay1 --> highflowvalve 
teensy--> relay2 --> firingplatesolenoid
teensy--> relay3 --> firingplatesolenoid
teensy--> relay4 --> latchsolenoid

pwm -->teensy

```




```mermaid
graph LR

subgraph connector
    pnuematics[Pnuematics in]
    pwm(PWM Radio Control)
    12vinput[12V Battery Power]
end

subgraph highpressure
    highpressuretank[HP Tank]
    highpressurevalve[HP Control Valve]
    highpressuregauge[HP Gague]
    highpressureregulator[HP Regulator]
end


subgraph lowpressure
    lowpressuretank[LP Accumulator Tank]
    lowpressureregulator[LP Regulator]
    lowpressuregauge[LP Gauge]
    lowpressuredumpvalve[LP Dump Valve]
    autoreliefvalve[Auto Relief Valve]
    highflowvalve[High Flow Valve]

end




highpressuretank-->highpressurevalve-->highpressureregulator
highpressuretank-->highpressuregauge

highpressureregulator-->lowpressureregulator

lowpressuretank-->lowpressuregauge
lowpressureregulator-->lowpressuredumpvalve
lowpressureregulator-->lowpressuretank
lowpressuretank-->autoreliefvalve
lowpressuretank-->highflowvalve-->cannon


pnuematics-->safetyvalve-->checkvalve-->highflowvalve
pnuematics-->firingplatesolenoid
pnuematics-->latchsolenoid


```

Connector Hardware: https://www.phoenixcontact.com/en-in/products/cable-gland-with-bayonet-locking-hc-b-g-m32-plrbk-1407671

https://www.phoenixcontact.com/en-us/products/housing-with-locking-latch-hc-evo-b16-hhfs-plbk-1407642

https://www.phoenixcontact.com/en-us/products/protective-cover-hc-b16-bc-hi-plbk-1407694