## Experiment 8 – MQTT Broker Setup Using ESP32
## Aim
To establish MQTT communication using ESP32 by publishing and subscribing to messages through an MQTT broker.
## Step 1 – Components required
- ESP32 DevKit V1
- 
- Wokwi simulation
  
- MQTT broker
## Step 2 – Add library
Open Wokwi Library Manager and install:
PubSubClient
## Step 3 – ESP32 program
```
#include <WiFi.h>
#include <PubSubClient.h>

const char* ssid = "Wokwi-GUEST";
const char* password = "";

const char* mqtt_server = "test.mosquitto.org";

WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  Serial.print("Connecting to WiFi");

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");
}

void callback(char* topic, byte* payload,
               unsigned int length) {
  Serial.print("Message received: ");

  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }

  Serial.println();
}

void reconnect() {
  while (!client.connected()) {
    Serial.println("Connecting to MQTT...");

    if (client.connect("ESP32_Wokwi_Client")) {
      Serial.println("MQTT Connected!");

      client.subscribe("parshith/esp32/message");
    } else {
      Serial.println("Connection failed");
      delay(2000);
    }
  }
}

void setup() {
  Serial.begin(115200);

  setup_wifi();

  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }

  client.loop();

  static unsigned long lastMsg = 0;

  if (millis() - lastMsg > 5000) {
    lastMsg = millis();

    client.publish("parshith/esp32/data",
                   "Hello from ESP32");

    Serial.println("MQTT Message Published");
  }
}
```
## Step 4 – Expected Serial Monitor output
Connecting to WiFi
WiFi Connected!
Connecting to MQTT...
MQTT Connected!
MQTT Message Published
MQTT Message Published

<img width="937" height="823" alt="image" src="https://github.com/user-attachments/assets/21d72cc2-a28a-4e24-bf3a-28008bce719d" />

## Record Result
The ESP32 successfully connected to the Wi-Fi network and MQTT broker. MQTT messages were published successfully using the Mosquitto broker.
