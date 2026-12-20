## Experiment 1: Arduino Digital and Analog I/O Programming
## Aim
To develop and simulate an Arduino program to read digital and analog inputs and control digital outputs using the Arduino Uno microcontroller.
## Components Required
 1	Arduino Uno	1
 
 2	LED	1
 
 3	220 Ω resistor	1
 
 4	Push button	1
 
 5	Potentiometer (10 kΩ)	1
## Procedure
1. Open the Wokwi website.
2. Select Arduino Uno from the available boards.
3. Add an LED, push button, potentiometer and resistor.
4. Connect the push button to digital pin D2 and GND.
5. Connect the LED to digital pin D9 through a 220 Ω resistor.
6. Connect the potentiometer to 5V, GND and analog pin A0.
7. Write the Arduino program in the code editor.
8. Start the simulation.
9. Press the push button and observe the LED.
10. Rotate the potentiometer and observe the analog values in the Serial Monitor.
## Arduino Program
```
const int buttonPin = 2;
const int ledPin = 9;
const int potPin = A0;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);

  Serial.begin(9600);
}

void loop() {
  int buttonState = digitalRead(buttonPin);
  int analogValue = analogRead(potPin);

  if (buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }

  Serial.print("Analog Value: ");
  Serial.println(analogValue);

  delay(200);
}

```

## Expected Output
<img width="951" height="530" alt="Screenshot 2026-12-20 130751" src="https://github.com/user-attachments/assets/077fdbdd-263d-4337-bf73-fc11b85bd961" />

## Result
Thus, the Arduino digital and analog I/O programming was successfully developed and simulated using Wokwi.
