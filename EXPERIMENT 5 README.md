## Experiment 5: Gas Sensor Monitoring and Threshold Indication
## Aim
To develop and simulate an ESP32-based gas monitoring system using an MQ-2 gas sensor to detect gas levels and provide an alert when the gas concentration exceeds a predefined threshold.
## Components Required
1	ESP32 DevKit V1	

2	MQ-2 Gas Sensor

3	LED

4	220 Ω resistor
## Procedure
1. Open Wokwi and create a new ESP32 project.
2. Add ESP32 DevKit V1.
3. Add MQ-2 gas sensor.
4. Add an LED and a 220 Ω resistor.
5. Connect all components according to the pin configuration.
6. Write the ESP32 program.
7. Start the simulation.
8. Change the gas sensor level.
9. Observe the analog readings and LED indication in the simulation.
## ESP32 Program
```
#define GAS_PIN 34
#define LED_PIN 25

int gasValue;
int threshold = 2000;

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);

  Serial.println("Gas Monitoring System Started");
}

void loop() {
  gasValue = analogRead(GAS_PIN);

  Serial.print("Gas Sensor Value: ");
  Serial.println(gasValue);

  if (gasValue > threshold) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("WARNING: High Gas Level!");
  } else {
    digitalWrite(LED_PIN, LOW);
    Serial.println("Gas Level Normal");
  }

  delay(1000);
}

```

## Expected Output
Normal gas level:
Gas Sensor Value: 1200
Gas Level Normal


High gas level:
Gas Sensor Value: 2800
WARNING: High Gas Level!

<img width="959" height="530" alt="Screenshot 2026-12-20 152307" src="https://github.com/user-attachments/assets/f221339a-7f0a-4322-94b6-32f89825ac6c" />

## Result
Thus, the ESP32-based gas monitoring and threshold indication system using the MQ-2 gas sensor was successfully developed and simulated using Wokwi.
