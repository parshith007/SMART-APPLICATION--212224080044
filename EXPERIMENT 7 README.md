# EXPERIMENT 7 – UART, I2C AND SPI COMMUNICATION USING ESP32

## 1. AIM

To demonstrate serial communication protocols UART, I2C and SPI using the ESP32 microcontroller through simulation.

## 2. COMPONENTS REQUIRED

| 1 | ESP32 DevKit V1

| 2 | LCD 16×2 I2C 

| 3 | NLSF595 SPI Tri-Color LED Driver

| 5 | Wokwi Simulator 

| 6 | Arduino IDE 

| 7 | LiquidCrystal_I2C Library

## 3. PROCEDURE

### Part A – UART Communication

1. Open the Wokwi simulator and create a new ESP32 project.
2. Open the Arduino program file.
3. Write the UART communication program.
4. Set the serial communication baud rate to 115200.
5. Start the simulation.
6. Open the Serial Monitor.
7. Observe the messages displayed in the Serial Monitor.

### Part B – I2C Communication

1. Add ESP32 and LCD 16×2 (I2C) components in Wokwi.
2. Connect VCC to 5V and GND to GND.
3. Connect SDA to GPIO 21 and SCL to GPIO 22.
4. Install the LiquidCrystal_I2C library.
5. Write and upload the I2C program.
6. Start the simulation.
7. Observe the messages displayed on the LCD.

### Part C – SPI Communication

1. Add ESP32 and NLSF595 SPI Tri-Color LED Driver components.
2. Connect SI to GPIO 23, SCK to GPIO 18 and RCK to GPIO 5.
3. Connect OE to GND and SCLR to 3.3V.
4. Connect VCC and GND to the appropriate power pins.
5. Write the SPI communication program.
6. Start the simulation.
7. Observe the transmitted data through the SPI output and Serial Monitor.

## 4. PROGRAMS

### A. UART Communication

```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("UART Communication Started");
}

void loop() {
  Serial.println("Hello! ESP32 UART Working");
  delay(1000);
}
```

### B. I2C Communication

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  Wire.begin(21, 22);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("I2C Communication");

  lcd.setCursor(0, 1);
  lcd.print("ESP32 Working");
}

void loop() {
}
```

### C. SPI Communication

```cpp
#include <SPI.h>

#define DATA_PIN 23
#define CLOCK_PIN 18
#define LATCH_PIN 5

void setup() {
  Serial.begin(115200);

  pinMode(LATCH_PIN, OUTPUT);

  SPI.begin(CLOCK_PIN, 19, DATA_PIN, LATCH_PIN);

  Serial.println("SPI Communication Started");
}

void sendData(byte value) {
  digitalWrite(LATCH_PIN, LOW);
  SPI.transfer(value);
  digitalWrite(LATCH_PIN, HIGH);
}

void loop() {
  sendData(0xFE);
  Serial.println("SPI Data Sent: 0xFE");
  delay(1000);

  sendData(0xFD);
  Serial.println("SPI Data Sent: 0xFD");
  delay(1000);

  sendData(0xFB);
  Serial.println("SPI Data Sent: 0xFB");
  delay(1000);
}
```

## 5. EXPECTED OUTPUT

**UART Output:**
```text
UART Communication Started
Hello! ESP32 UART Working
Hello! ESP32 UART Working
```
<img width="957" height="527" alt="Screenshot 2026-12-20 155055" src="https://github.com/user-attachments/assets/69ec6fb8-8ecf-47e4-87c1-c0eceb918f12" />

**I2C LCD Output:**
```text
I2C Communication
ESP32 Working
```
<img width="956" height="535" alt="Screenshot 2026-12-20 155647" src="https://github.com/user-attachments/assets/5923c544-ba69-4ed1-aa92-03264c209032" />

**SPI Output:**
```text
SPI Communication Started
SPI Data Sent: 0xFE
SPI Data Sent: 0xFD
SPI Data Sent: 0xFB
```
<img width="959" height="511" alt="Screenshot 2026-12-20 160334" src="https://github.com/user-attachments/assets/29b3400d-ec62-487f-87d1-9ce95625c1f6" />


## 6. RESULT

Thus, UART, I2C and SPI communication protocols were demonstrated successfully using the ESP32 microcontroller in the Wokwi simulation environment.
