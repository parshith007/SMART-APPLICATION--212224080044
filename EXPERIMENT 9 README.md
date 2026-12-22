
## EXPERIMENT 7: Real-Time Monitoring with Threshold Alarms and Event Logging Using Node-RED
 ## Aim
To create a complete monitoring system that detects threshold violations, records timestamps, and generates visible notifications using Node-RED and MQTT.

## Learning Objectives
Implement high and low alarm thresholds.
Understand hysteresis and alarm reset concepts.
Record event timestamps.
Display the current alarm state and event history.
Understand edge-side filtering before cloud or dashboard transmission.
## Components / Tools Used
Node-RED
MQTT Broker
ESP32 / PLC Data Source
MQTT Input and Output Nodes
Dashboard Nodes
Function Node
Debug Node
Optional SQLite / PostgreSQL Database
## MQTT Topics and Threshold Configuration
Point / Tag	Value / Connection	Purpose
Input Topic	lab/machine/temperature	Receives temperature values
High Threshold	30.0°C	Activates alarm
Recovery Threshold	28.0°C	Resets alarm
Event Topic	lab/machine/alarm	Publishes structured alarm events
## Procedure
Open Node-RED and create a new flow.
Add an MQTT-in node and configure it to receive temperature data.
Set the input topic to lab/machine/temperature.
Add a Function node to convert the incoming payload into a numeric value.
Implement high and low threshold conditions using hysteresis.
Use flow context to maintain the previous alarm state.
Generate an event only when the alarm state changes.
Add a timestamp to each generated alarm event.
Connect the Function node to a dashboard notification and Debug node.
Configure an MQTT-out node to publish alarm events to lab/machine/alarm.
Optionally connect a database to store event history.
## Program / Logic
Node-RED Function Node
```
const value = Number(msg.payload);

if (Number.isNaN(value)) return null;

const HI = 30.0;
const LO = 28.0;

let alarm = flow.get("tempAlarm") || false;
const old = flow.get("tempAlarm");

if (!alarm && value >= HI) {
    alarm = true;
}

if (alarm && value <= LO) {
    alarm = false;
}

flow.set("tempAlarm", alarm);

msg.payload = {
    value: value,
    alarm: alarm,
    changed: old === undefined ? true : old !== alarm,
    timestamp: new Date().toISOString()
};

return msg;
```
## Working Principle
The MQTT input node receives temperature data from the ESP32 or PLC. The Function node processes the incoming value and compares it with the configured high and recovery thresholds.

When the temperature reaches or exceeds 30°C, the alarm becomes active. It remains active until the temperature falls to 28°C or below.

The flow context stores the previous alarm state, preventing unnecessary repeated alarm notifications. Whenever the alarm state changes, an event with a timestamp is generated and forwarded to the dashboard, Debug node, and MQTT broker.

## Expected Output
Temperature Condition	Alarm State	Event
Below 30°C initially	OFF	No alarm
Reaches 30°C or above	ON	Alarm event
Between 28°C and 30°C	ON (if previously ON)	No new event
Falls to 28°C or below	OFF	Recovery event
## Sample Alarm Event
```
{
  "value": 31.5,
  "alarm": true,
  "changed": true,
  "timestamp": "2026-12-18T10:30:00.000Z"
}
```
Sample output for illustration.

## Observation Table
Time	Temperature (°C)	Alarm State	Changed?	Event
10:00	25.0	OFF	Yes (initial state)	Initial state
10:01	30.5	ON	Yes	Alarm ON
10:02	29.0	ON	No	No new event
10:03	28.5	ON	No	No new event
10:04	27.5	OFF	Yes	Alarm OFF
## Result
Successfully implemented a real-time monitoring pipeline using Node-RED and MQTT with high and recovery thresholds, hysteresis, timestamped event generation, and alarm status monitoring.
<img width="1600" height="933" alt="image" src="https://github.com/user-attachments/assets/87025d18-5793-41f1-8f61-5bc515431cf3" />
