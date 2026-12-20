## Experiment 6: Relay, Servo and Stepper Motor Control Using ESP32

## Aim
To develop and simulate an ESP32-based control system to operate a relay, servo motor and stepper motor using digital output signals.
## Components Required

1	ESP32 DevKit V1	

2	Relay module	

3	Servo motor	

4	Stepper motor	

5	ULN2003 driver module
## Procedure
1. Open Wokwi and create a new ESP32 project.
2. Add ESP32 DevKit V1.
3. Add relay, servo motor and stepper motor with ULN2003 driver.
4. Connect the components according to the pin configuration.
5. Write the ESP32 program.
6. Start the simulation.
7. Observe relay switching, servo rotation and stepper motor movement.
## ESP32 Program
```
#include <ESP32Servo.h>
#include <AccelStepper.h>

#define RELAY_PIN 23
#define SERVO_PIN 18

#define IN1 16
#define IN2 17
#define IN3 19
#define IN4 21

Servo myServo;

AccelStepper stepper(
  AccelStepper::HALF4WIRE,
  IN1, IN3, IN2, IN4
);

void setup() {
  Serial.begin(115200);

  pinMode(RELAY_PIN, OUTPUT);

  myServo.attach(SERVO_PIN);

  stepper.setMaxSpeed(500);
  stepper.setAcceleration(200);

  Serial.println("Motor Control Started");
}

void loop() {
  // Relay control
  digitalWrite(RELAY_PIN, HIGH);
  Serial.println("Relay ON");
  delay(2000);

  digitalWrite(RELAY_PIN, LOW);
  Serial.println("Relay OFF");
  delay(1000);

  // Servo control
  myServo.write(0);
  Serial.println("Servo: 0 degrees");
  delay(1000);

  myServo.write(90);
  Serial.println("Servo: 90 degrees");
  delay(1000);

  myServo.write(180);
  Serial.println("Servo: 180 degrees");
  delay(1000);

  // Stepper motor control
  stepper.moveTo(1024);

  while (stepper.distanceToGo() != 0) {
    stepper.run();
  }

  Serial.println("Stepper movement completed");

  stepper.moveTo(0);

  while (stepper.distanceToGo() != 0) {
    stepper.run();
  }
}

```

## Expected Output
- Relay switches ON and OFF.
- Servo motor rotates to 0°, 90° and 180°.
- Stepper motor rotates forward and returns to its initial position.
- 
  <img width="959" height="526" alt="Screenshot 2026-12-20 154630" src="https://github.com/user-attachments/assets/3f9a163e-f3ed-4cda-956b-c780bbca2dc4" />

## Result
Thus, relay, servo motor and stepper motor control using ESP32 were successfully developed and simulated using Wokwi.
