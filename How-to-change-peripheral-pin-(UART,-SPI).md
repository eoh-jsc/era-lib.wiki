# How to change UART pin
## I. Modbus:
**Default Modbus UART pin**
| Board  | ESP32 | ESP8266 | STM32 | Raspberry Pi |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| RX | 16 | 14 | PA3 | 15 |
| TX | 17 | 12 | PA2 | 14 |
### 1. For ESP32:
**Method 1:**<br>
Change it by adding the following two _define_ lines
```c++
#define MODBUS_RXD_Pin <newRxPin>
#define MODBUS_TXD_Pin <newTxPin>
```
Before
```c++
#define ERA_AUTH_TOKEN "*"
```
**Method 2:**<br>
Create _HardwareSerial_ object
```c++
HardwareSerial serialMB(1);
```
Then using
```c++
serialMB.begin(9600, SERIAL_8N1, newRxPin, newTxPin);
ERa.setModbusStream(serialMB);
```
Before
```c++
ERa.begin();
```
### 2. For Linux board (Raspberry Pi, ASUS Tinker Board...)
Create _ERaSerialLinux_ object
```c++
ERaSerialLinux serialMB;
```
Then using
```c++
serialMB.begin("/dev/*", 9600);
ERa.setModbusStream(serialMB);
```
Before
```c++
ERa.begin();
```
### 3. Other boards (ESP8266, STM32...)

Create _HardwareSerial_ object
```c++
HardwareSerial serialMB(newRxPin, newTxPin);
```
or _SoftwareSerial_ object
```c++
SoftwareSerial serialMB(newRxPin, newTxPin);
```
Then using
```c++
serialMB.begin(9600);
ERa.setModbusStream(serialMB);
```
Before
```c++
ERa.begin();
```
### 3. Note
If board have Modbus DE pin then using
```c++
ERa.setModbusDEPin(dePin);
```
Before
```c++
ERa.begin();
```
## II. Zigbee:
**Default Zigbee UART pin**
| Board  | ESP32 | Raspberry Pi |
| ------------- | ------------- | ------------- |
| RX | 32 | USB |
| TX | 33 | USB |
### 1. For ESP32:
**Method 1:**<br>
Change it by adding the following two _define_ lines
```c++
#define ZIGBEE_RXD_Pin <newRxPin>
#define ZIGBEE_TXD_Pin <newTxPin>
```
Before
```c++
#define ERA_AUTH_TOKEN "*"
```
**Method 2:**<br>
Create _HardwareSerial_ object
```c++
HardwareSerial serialZB(1);
```
Then using
```c++
serialZB.begin(115200, SERIAL_8N1, newRxPin, newTxPin);
ERa.setZigbeeStream(serialZB);
```
Before
```c++
ERa.begin();
```
### 2. For Linux board (Raspberry Pi, ASUS Tinker Board...)
Create _ERaSerialLinux_ object
```c++
ERaSerialLinux serialZB;
```
Then using
```c++
serialZB.begin("/dev/*", 115200);
ERa.setModbusStream(serialZB);
```
Before
```c++
ERa.begin();
```

## III. SPI:
Using
```c++
SPI.begin(SCK, MISO, MOSI);
```
Before
```c++
ERa.begin();
```