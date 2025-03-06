Welcome to the BAE305-SP25-Lab5 wiki!
# Lab 5 - The Brain: Microcontrollers
Jilly Fortwengler, Abbie Davidson, Natalie Willett, Lauren Kargas

March 5 2025

# Summary
The goal of this lab is to learn about the function of microcontrollers and how to use them with the Arduino IDE software. The software was introduced by blinking an LED using a downloaded code from Arduino. Then, use the same program to read the resistance values of the potentiometer in order to control the brightness of the LED by adjusting the resistance. The LED was then controlled by a  photoresistor similar to the methods of the potentiometer. As the light increased, the resistance increased which caused the LED to blink slower and the opposite occurred when the light decreased.  Finally, using the circuit with the potentiometer the LED is dimmed using PWM. By converting a digital code into an analog signal, the LED is able to be controlled. This lab was completed as a group of four; one group had difficulty getting Arduino IDE to download to their computers, so we worked together to complete this lab.

# Materials
From the instructor:
* A 330Ω resistor

From the SparkFun Inventor’s kit:
* RedBoard
* Photoresistor
* An LED
* A 10 kΩ potentiometers
* A momentary button
* Resistors: 10 kΩ

# Assembly Procedures
## Part 1 - Blinking an LED
1. We assembled our RedBoard and breadboard onto the sparkfun base.
2. We assembled a circuit on our RedBoard including a 330Ω resistor and a red LED in series to pin 13. A schematic and a picture of our board are shown below in Figures 1 and 2. 
- LEDs are polarized, so if the light doesn't turn on initially, flip the LED around. 
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%201.png">
</p>
<p align="center">
  <em>Figure 1: Schematic for Circuit 1</em>
</p>
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%201%20picture.jpg">
</p>
<p align="center">
  <em>Figure 2: Picture of Circuit 1</em>
</p>

3. We connected the RedBoard to our computer. We then opened the blink program from Arduino IDE and downloaded it to the Arduino. The code for this program is shown below.
- We selected the board Arduino UNO (Tools>Board>Arduino Uno) and the COM port (Tools>Port>COM)

```cpp
/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://www.arduino.cc/en/Main/Products

  This example code is in the public domain.
  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink
*/
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```

4. We decreased the delay in the blinking of the LED until the light appeared like it was on constantly. A picture of this is shown in the test results section for Part 1.

## Part 2 - Controlled an LED with a potentiometer
1. We opened the program Analog Read Serial and downloaded it to the Arduino. The code for this program is shown below.
```cpp
/*
  DigitalReadSerial

  Reads a digital input on pin 2, prints the result to the Serial Monitor

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/DigitalReadSerial
*/
// digital pin 2 has a pushbutton attached to it. Give it a name:
int pushButton = 2;

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // make the pushbutton's pin an input:
  pinMode(pushButton, INPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input pin:
  int buttonState = digitalRead(pushButton);
  // print out the state of the button:
  Serial.println(buttonState);
  delay(1);  // delay in between reads for stability
}
```

2. Keeping our circuit from Part 1, we also connected our potentiometer to power with the variable resistance pin (middle pin) connected to A0. A schematic and a picture of our circuit are both shown below. 
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%202.png">
</p>
<p align="center">
  <em>Figure 3: Schematic for Circuit 2</em>
</p>
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%202%20picture.JPG">
</p>
<p align="center">
  <em>Figure 4: Picture of Circuit 2</em>
</p>

3. We opened the Serial Monitor to verify the Baud Rate on the serial monitor is 9600bps. 
4. We added the code from part one to the new code from this part to set the blinking time to the value read from the potentiometer.
- we had to set a variable equal to the potentiometer value (sensor value), then set the delay to equal that variable. It needs to read the sensor before turning on and off. The delay for the LED should be the sensor value because the delay for the LED needs to be controllable. 

``` cpp
/*
  This code reads the potentiometer value to determine the delay in the blinking time of an LED.
*/
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  // the setup function runs once you press reset or power the board
// the setup routine runs once when you press reset:

  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

//the loop function runs over and over again forever
void loop() {
   digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
   delay(analogRead(A0));>               // wait for a second
   digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
   delay(analogRead(A0));                // wait for a second
   // read the input on analog pin 0;
   int sensorValue = analogRead(A0);
   // print out the value you read;
   Serial.println(sensorValue);
   delay(1);                             // delay in between reads for stability
}
```

## Part 3 - Controlling an LED with a photoresistor
1. We used our program from part 2 and replaced the potentiometer with a photoresistor in series with a 10kΩ resistor. The 5V pin was connected to the photoresistor, ground to the resistor, and we connected the node between the photoresistor and the 10kΩ resistor to A0.
- In a photoresistor, resistance changes with light intensity. 
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%203.png">
</p>
<p align="center">
  <em>Figure 5: Schematic for Circuit 3</em>
</p>
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%203%20picture.JPG">
</p>
<p align="center">
  <em>Figure 6: Picture of Circuit 3</em>
</p>

2. We used different objects to block the light of the photoresistor to determine the minimum and maximum values we could detect with this circuit.
3. We added an if else statement in our code to turn on the LED only when the brightness senses by the photoresistor was low (like a night light). In our case we set low to be less then 50. Our code after this new addition is shown below.

```cpp
/*
  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.
  Blinks an LED when the result from the value of the photoresistor displayed on the Serial Monitor is less than 50. 

*/
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);


// the setup routine runs once when you press reset:


  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

  void loop() {
   // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(sensorValue); // delay in between reads for stability


 if (sensorValue < 50) {                   // if the sensor reads less than 50 then..
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);        
 }
  else {}
  }
// the loop routine runs over and over again forever:
```

4. Part 3 in the test results section shows this code in action.


## Part 4 - LED Dimmer using PWM
1. We rebuilt the circuit from part 2 with the potentiometer, but changed the LED pin to one that is PWM capable (we changed ours to pin 11). This updated circuit is shown in the following picture and schematic.
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%204.png">
</p>
<p align="center">
  <em>Figure 7: Schematic for Circuit 4</em>
</p>
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%204%20picture.JPG">
</p>
<p align="center">
  <em>Figure 8: Picture of Circuit 4</em>
</p>
2. We added to our existing code so we could read the voltage from the potentiometer and map the voltage value, from 0 to 1023, to a value from 0 to 255.
- to do this we used the base function map(value, fromLow, fromHigh, toLow, toHigh) and analogWrite(pin, mappedvalue). The way we actually altered our code to meet the goal mentioned above is shown below.

```cpp
/*
  AnalogReadSerial
  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.
  Reads the voltage from the potentiometer and maps the voltage value 
*/
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
// the setup routine runs once when you press reset:
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

  void loop() {
   // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(sensorValue); // delay in between reads for stability
 int mappedvalue =  map(sensorValue, 0, 1023, 0, 255);
  analogWrite(11, mappedvalue);
  }
// the loop routine runs over and over again forever:
```

3. We connected our oscilloscope to the LED pin and observed what happened to the LED as we turned the knob of the potentiometer.

# Test Equipment
* An oscilloscope
* A computer running Arduino IDE

# Test Procedures
## Part 1 - Blinking an LED

To verify that our program was working correctly, we observed the behavior of our LED. The LED would flash with a small delay between each flash. We would then reduce the delay to demonstrate how we use digital signals to mimic analog signals. The human eye perceives constant light, but the LED is still flashing with a very small delay in between each flash. This is called “persistence of vision” and we use it in many real-world applications such as sound systems, telephones, computers, and light fixtures. To determine the appropriate delay value to make our LED look like it is constantly on and not flashing, we first set the delay to a high value like 500. After determining that 500 had a long gap, we tried 250. When that had a shorter, but still long gap, we tried 100. We continued to reduce the delay time until we reached 10. This delay time caused the LED to appear to be constantly on without flashing.

## Part 2 - Controlled an LED with a potentiometer

After controlling an LED by manually adjusting code, we then controlled the LED using a potentiometer. A potentiometer is a variable resistor. We adjusted our code to set the blinking time based on the value of the potentiometer. We used the serial monitor on Arduino IDE to observe that the resistance was changing as we turned the knob. As we turned the knob one way, the numbers increased. Turning it other direction resulted in smaller numbers. Then we altered the code so that the blinking time would be the value read from the potentiometer. We could observe this change by turning the knob on the potentiometer. If we increased the resistance, the blinking became slower. If we decreased the resistance, the blinking became quicker.

## Part 3 - Controlling an LED with a photoresistor

For the third part of our lab, we replaced our potentiometer with a photoresistor. A photoresistor adjusts its resistance with light levels. To observe how it affected our circuit, we used different objects to block the light on the photoresistor, then noted the analog value output on the Serial Monitor. Using flashlights on our phone, the maximum value we observed was 763. Using our hands and clothing to completely shield the photoresistor, the minimum value we observed was 1. As we increased light, the resistance increased and the LED blinked slower. As we decreased light, the resistance decreased, and the LED blinked faster.

Next, we adjusted our code, so the LED only turned on when the light level was low, like a night light or streetlight. To test this, we covered the photoresistor and observed the speed of the response from the LED. It turned on almost immediately after shielding the photoresistor, so we said that our code was successful.

## Part 4 - LED Dimmer using PWM

For part four of this lab, we rebuilt the circuit from part 2 which used the potentiometer. We switched the LED to one that is PWM capable. PWM stands for pulse width modulation, which is a “means of generating an analog signal from a digital code” according to our lab manual. This means that the pulses between the digital signals will be quick enough to be perceived as analog. The width of the square signal waves changes. After switching the LED, we read the voltage from the potentiometer using the function "map". Then, we connected the oscilloscope to the LED pin and observed that as we increased the resistance, we increased the delay, and the square wave signal would have more time between each peak. This made the signal appear more digital in nature. As we decreased the resistance, we had less delay, and there was less distance between the peaks of our square waves. The signal would act more analog. The image below shows how we connected the oscilloscope to Circuit 4 to look at the signal.

<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%204%20OS%20connect.jpg">
</p>
<p align="center">
  <em>Figure 9: Circuit 4 connected to the oscilloscope</em>
</p>

# Results

## Part 1 - Blinking an LED

After our testing to determine the maximum delay required to make the LED appear as though it's always on, we determined that the maximum delay should be 10. An image of the LED appearing constantly on is shown below. 

<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%201%20light%20on.jpg">
</p>
<p align="center">
  <em>Figure 10: Picture of Circuit 1 constantly lit</em>
</p>

## Part 2 - Controlled an LED with a potentiometer

In part 2 of the lab we connected the potentiometer to our circuit and adjusted our code so the LED blinking time was based on the value read from the potentiometer. We found that the lower the potentiometer was, the faster the blinks were. This is because the low value from the potentiometer decreased the delay time. An image of the light being on with the potentiometer is shown below. 

<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%202%20light%20on.jpg">
</p>
<p align="center">
  <em>Figure 11: Picture of Circuit 2 with the LED lit</em>
</p>

## Part 3 - Controlling an LED with a photoresistor

When we were blocking the light on the photoresistor in part 3, we found that the minimum and maximum analog values we could detect with our circuit were 1 and 385 with overhead light. We took it a step further and flashed all of our flashlights on it to see how much higher it could read, and with 4 flashlights the photoresistor read up to around 763. 
After we adjusted our code to turn on the LED when the brightness senses by the photoresistor was low, we recorded the following video demonstrating our circuit and code in action.

[Click here to view the video](https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%203-%20Blinking%20with%20no%20light.MOV)

## Part 4 - LED Dimmer using PWM
For part 4, we recorded what happens to the signal when we turned the knob of the potentiometer. When the potentiometer was reading 0, the LED was off, and no wave was displayed on the oscilloscope. As we increased the value of the potentiometer, it increased the wavelength on the oscilloscope and the brightness of the LED. The two images shown below are of the oscilloscope when the potentiometer was reading 49 and 950.
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Part%204%20OS%2049.JPG">
</p>
<p align="center">
  <em>Figure 12: Oscilloscope when the potentiometer measured 49</em>
</p>
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Part%204%20OS%20950.JPG">
</p>
<p align="center">
  <em>Figure 13: Oscilloscope when the potentiometer measured 950</em>
</p>

# Discussion

## Part 1 - Blinking an LED
Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking that is until the light is still blinking but appears to stay constantly illuminated.  
**a. What is the value of your delay now?** 
> The delay was 10/11.  
 
**b. What field may this “persistence of vision” play a greater role in?** 
> Electronic production of devices such as tv screens or overhead lights is the most applicable field for a blinking LED. On display screens, every screen is flickering at any given point in time - the higher the frame rate, the harder it is to notice the flicker. This is why higher frame rate devices are perceived as smoother. 

## Part 2 - Controlled an LED with a potentiometer
**a. What is the difference between an analog and a digital signal?**. 
> An analog signal represents information continuously, but a digital signal represents information via discrete values (most often binary), so it can only take on specific states at any given time.   
 
**b. In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?** 
> Analog signals can be used to represent continuous phenomena in the real world. Some examples of analog signals include sound waves, light intensity, temperature variations, and pressure readings. On the other hand, digital signals convey information using two distinct states: "on" and "off" or "high" and "low" voltage levels. These states are typically represented as a 1 or 0 in binary systems.  
  
**c. What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?** 
> A lower value on the potentiometer is shown by faster blinks, which is a result of the delay being changed. 

## Part 3 - Controlling an LED with a photoresistor 
**Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?** 
> Yes, the LED turns on/off immediately after blocking/unblocking the light, respectively.  The change in the LED blinking on/off is immediate because the change in resistance is immediate – this is due to the fact that we have the variable in our code controlling it. 

## Part 4 - LED Dimmer using PWM
**Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.**  
> Turning the knob on the potentiometer dims and brightens the LED, as shown via the oscilloscope readings below.  

Potentiometer at 0:  

<img width="411" alt="Screenshot 2025-03-05 at 10 39 31 PM" src="https://github.com/user-attachments/assets/7d3479d0-2186-4748-aa3d-4f0226497dbd" /> 

Potentiometer at 49:  

<img width="424" alt="Screenshot 2025-03-05 at 10 40 13 PM" src="https://github.com/user-attachments/assets/192887d2-55f6-41cb-880d-5ebaa1b06ff4" /> 

Potentiometer at 950:  

<img width="346" alt="Screenshot 2025-03-05 at 10 40 44 PM" src="https://github.com/user-attachments/assets/80a68dfc-d990-40f8-b8c9-5fe8ec1ca431" />


# Conclusion
In this lab we learned about microcontrollers. Specifically, we used the microcontrollers to "control" the brightness of the LED in a small circuit with Arduino and Arduino IDE. We learned how to use the blink program through Arduino IDE and when the delay is decreased, the LED appears to stay on because there is less time between the on/off. Building onto this, when the potentiometer was added to the circuit the RedBoard read the resistance and it was displayed using Arduino IDE. Using the displayed resistance, the value inserted into the code controlled the LED so we could control the LED using the potentiometer. When the potentiometer was replaced with the photoresistor we learned how much light was affecting the resistance being measured through the circuit which dimmed the LED. We compared brightness levels to the black out, ambient lighting, and high flash (flashlight) and saw as the brightness levels received by the photoresistor increased, the LED blinked slower. Lastly, using the PWM we were able to dim the LED and observe the readings on the oscilloscope. The PWM generates an analog signal from the digital code that is able to be adjusted. This lab helped teach us about how to incorporate microcontrollers within your circuit and how using an LED blink test is helpful to test code. 