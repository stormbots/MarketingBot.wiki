Welcome to the MarketingBot wiki!

The Stormbots Marketing Bot (Mark, for short) is a bot designed for use outside of normal FRC contexts, particularly events and assemblies.

-------
11/19/2023
Remove this if anyone other than Dan ever works on this
-Dylan Kopitzke
-------

# Operation instructions
(in progress)


# Development details
[Code Overview](https://github.com/stormbots/MarketingBot/wiki/Marketing-Bot-Overview): Summary of the code and libraries used.

[TShirt Cannon Control Logic](https://github.com/stormbots/MarketingBot/wiki/TShirt-Cannon-Control-Logic): How the T-shirt cannon works, it's code, and process diagrams.

[Controller Information](https://github.com/stormbots/MarketingBot/wiki/Controller-Overview): How the RC controller is set up, in case of replacement

### TODO List

- [ ] End User documentation
  - [ ] How to set up bot
  - [ ] How to drive/operate bot
  - [ ] How to fix common issues/troubleshooting
- [ ] Development knowledge
  - [ ] Code explanations/commenting
  - [ ] Code cleanup
  - [ ] System diagrams/schematics
  - [ ] Document [modular connector](https://www.harting.com/US/en/solutions/han-modular) layout/cad for future modules
- [ ] Find Tshirt supplier
- [ ] Hardware TODO
  - [ ] Drivetrain (airflow?)
  - [ ] Improve drivetrain power (cannot turn on some surfaces)
  - [ ] MOV circuits
  - [ ] LEDs
  - [ ] Waterproofing? (battery location/connection)
  - [ ] Pnuematic dump valve location/accessability
  - [ ] Fix module connector (make or buy PWM contact housing)
  - [ ] Drivetrain encoders?
  - [ ] Make controller board more robust (isolators + voltage protection)
- [ ] Software TODO
  - [ ] Clean up/correct state machine [see here](https://github.com/stormbots/MarketingBot/wiki/TShirt-Cannon-Control-Logic]
  - [ ] Cannon angle fixes
     - [ ] Fix angle encoder input type
     - [ ] Improve angle PID/limits
     - [ ] Ensure encoder works from any starting position
  - [ ] Identify intermittent "fire twice" bug



