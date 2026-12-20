## Experiment 4: Ultrasonic Distance and Proximity/Object Detection
## Aim
To develop and simulate an ESP32-based ultrasonic distance measurement system to detect nearby objects and display the measured distance using the Serial Monitor.
## Components Required
1	ESP32 DevKit V1	

2	HC-SR04 ultrasonic sensor	
## Procedure
1. Open Wokwi and create a new ESP32 project.
2. Add ESP32 DevKit V1.
3. Add the HC-SR04 ultrasonic sensor.
4. Connect the sensor according to the pin configuration.
5. Write the ESP32 program.
6. Start the simulation.
7. Move the simulated object in front of the sensor.
8. Observe the distance readings in the Serial Monitor.
## ESP32 Program
```
#define TRIG_PIN 5
#define ECHO_PIN 18

long duration;
float distance;

void setup() {
  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  Serial.println("Ultrasonic Sensor Started");
}

void loop() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0) {
    Serial.println("No object detected");
  } else {
    distance = duration * 0.0343 / 2;

    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
  }

  delay(500);
}

```
## Expected Output
<img width="959" height="532" alt="Screenshot 2026-12-20 150721" src="https://github.com/user-attachments/assets/4217644f-cbc2-45d2-80be-298e568b620f" />

## Result
Thus, the ESP32-based ultrasonic distance measurement and object detection system was successfully developed and simulated using Wokwi.
