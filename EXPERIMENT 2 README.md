## EXPERIMENT 2:ESP32 Digital/Analog I/O and PWM Fundamentals
## Aim
To develop and simulate an ESP32 program to read digital and analog inputs and control LED brightness using PWM (Pulse Width Modulation).
## Components Required
1	ESP32 DevKit V1

2	LED	

3	220 Ω resistor

4	Push button	

5	Potentiometer	
## Procedure
1. Open Wokwi website.
2. Create a new ESP32 project.
3. Add ESP32 DevKit V1, LED, resistor, push button and potentiometer.
4. Connect the components according to the pin configuration.
5. Write the ESP32 program.
6. Start the simulation.
7. Rotate the potentiometer to change the analog input.
8. Observe the LED brightness and Serial Monitor output.

## ESP32 Program
```
const int buttonPin = 18;
const int ledPin = 25;
const int potPin = 34;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  int buttonState = digitalRead(buttonPin);
  int analogValue = analogRead(potPin);

  int brightness = map(analogValue, 0, 4095, 0, 255);

  if (buttonState == LOW) {
    analogWrite(ledPin, brightness);
  } else {
    analogWrite(ledPin, 0);
  }

  Serial.print("Analog Value: ");
  Serial.print(analogValue);
  Serial.print(" | Brightness: ");
  Serial.println(brightness);

  delay(200);
}

```

## Expected Output
<img width="1917" height="1069" alt="image" src="https://github.com/user-attachments/assets/64c91969-5a6b-4652-bda6-ac31ad2e1635" />

## Result
Thus, ESP32 digital input, analog input and PWM output were successfully programmed and simulated using Wokwi.
