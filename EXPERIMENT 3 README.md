## Experiment 3: Temperature and Humidity Monitoring Using DHT11
## Aim
To develop and simulate an ESP32-based temperature and humidity monitoring system using the DHT11 sensor and display the readings in the Serial Monitor.
## Components Required
  1	ESP32 DevKit V1	
  
  2	DHT11 sensor	
## Procedure
1. Open Wokwi and create a new ESP32 project.
2. Add ESP32 DevKit V1 and DHT11 sensor.
3. Connect the DHT11 sensor according to the pin configuration.
4. Open the Arduino code editor.
5. Include the DHT sensor library.
6. Write and upload the program.
7. Start the simulation.
8. Observe the temperature and humidity readings in the Serial Monitor.
## ESP32 Program
```

#include "DHTesp.h"

const int DHT_PIN = 4;

DHTesp dhtSensor;

void setup() {
  Serial.begin(115200);
  dhtSensor.setup(DHT_PIN, DHTesp::DHT11);
}

void loop() {
  TempAndHumidity data = dhtSensor.getTempAndHumidity();

  Serial.print("Temperature: ");
  Serial.print(data.temperature);
  Serial.println(" °C");

  Serial.print("Humidity: ");
  Serial.print(data.humidity);
  Serial.println(" %");

  Serial.println("-------------------");

  delay(2000);
}

```

### Expected Output
Serial Monitor – Sample Output
Temperature
28.5 °C

Humidity
65.0 %

## Result
Thus, the ESP32-based temperature and humidity monitoring system using the DHT11 sensor was successfully developed and simulated using Wokwi.
