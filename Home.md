Welcome to the BAE305-SP25-Lab5 wiki!
# Lab 5 - The Brain: Microcontrollers
Jilly Fortwengler, Abbie Davidson, Natalie Willett, Lauren Kargas

March 5 2025

# Summary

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
1. We assembled our redboard and breadboard onto the sparkfun base.
INSERT PICTURE OF JUST THE BASE, idk how they were assembled bc ours was already done
2. We assembled a circuit on our RedBoard including a 330Ω resistor and a red LED in series to pin 13. A schematic and a picture of our board are shown below in Figures X and X. 
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%201.png">
</p>
<p align="center">
  <em>Figure X: Schematic for Circuit 1</em>
</p>

3. We opened the blink program from Arduino IDE and downloaded it to the Arduino. The code for this program is shown below.
```cpp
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

4. 

## Part 2 - Controlled an LED with a potentiometer
1. We opened the program Analog Read Serial and downloaded it to the Arduino. The code for this program is shown below.
```cpp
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

2. Keeping our circuit from Part 1, we also connected our potentiometer to power with the variable resistance pin connected to A0. A schematic and a picture of our circuit are both shown below. 
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%202.png">
</p>
<p align="center">
  <em>Figure X: Schematic for Circuit 1</em>
</p>
3. We opened the Serial Monitor to verify the Baud Rate on the serial monitor is 9600bps. 
4. We added the code from part one to the new code from this part to set the blinking time to the value read from the potentiometer.
- we had to set a variable equal to the potentiometer value (sensor value), then set the delay to equal that variable. It needs to read the sensor before turning on and off. The delay for LED should be the sensor value

``` cpp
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
<p align="center">
<img width=50% src="https://github.com/jillyfortwengler/BAE305-SP25-Lab5/blob/main/Circuit%203.png">
</p>
<p align="center">
  <em>Figure X: Schematic for Circuit 1</em>
</p>

## Part 4 - LED Dimmer using PWM


# Test Equipment
* An oscilloscope
* A computer running Arduino IDE

# Test Procedures
## Part 1 - Blinking an LED

## Part 2 - Controlled an LED with a potentiometer

## Part 3 - Controlling an LED with a photoresistor

## Part 4 - LED Dimmer using PWM


# Results

## Part 1 - Blinking an LED

## Part 2 - Controlled an LED with a potentiometer

## Part 3 - Controlling an LED with a photoresistor

## Part 4 - LED Dimmer using PWM

# Discussion

## Part 1 - Blinking an LED

## Part 2 - Controlled an LED with a potentiometer

## Part 3 - Controlling an LED with a photoresistor

## Part 4 - LED Dimmer using PWM

# Conclusion