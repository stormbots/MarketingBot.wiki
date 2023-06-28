#Radio Communication with the Marketing Bot
  The radio communication is one of the most important and most complex parts of the marketing bot code. The code must communicate from the controller to the chassis, and the chassis to whatever module. This is done through the pulsePosition module which how it works is beyond my ability to easily explain through text without writing a small essay. However, I can provide an explanation of how to use it when writing a new module. First you need to declare a radio input pin and a radio output pin on the teensy. 
  
  **Example**
  #define RADIO_IN_PIN 22
  #define RADIO_OUT_PIN 23
  **Example**
  
  Next, you must create a variable for the input and output. One thing to note is that you don't need a output on the module as it doesnt communicate TO anywhere, it only recieves signals from the chassis.
  
  **Example**
  PulsePositionOutput radioOutput;
  PulsePositionInput radioInput;
  **Example**
  
  Then, in the setup portion of the file you must begin transmitting on the input and output channels. 
  
  **Example**
  radioOutput.begin(RADIO_OUT_PIN);
  radioInput.begin(RADIO_IN_PIN);
  **Example**
  
  After this setup you can now read the radio channels and declare them as variables. Each channel is used for a specific thing. Channels cannot be used for two things  at once. The chassis as it exists currently uses channels 1 for throttle, 2 for turning, and 7 for shifting. This leaves the remaining channels: 3,4,5,6, and 8 for use in your module. 
  
  **Example**
  float turningValue= radioInput.read(1); 
  float shiftValue = radioInput.read(7);
  **Example**

   These .read()'s return a value between 1000 and 2000 with all the way down being 1000 and all the way up being 2000. Something important to note is that you shouldn't do any <1500 or >1500's as the signal is not perfectly steady and will fluctuate. Instead do >1250 or <1750. 
  