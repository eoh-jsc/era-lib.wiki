# Virtual Pins
The gateway send data to the ERa App using `ERa.virtualWrite(vPin, value)` and receive data from the App using `ERA_WRITE(vPIN)`.
## Virtual Pin data types
To interpret incoming data as Integers, Floats, Doubles and Strings use:
```c++
param.getInt();
param.getFloat();
param.getDouble();
param.getString();
```
## ERa.virtualWrite(vPin, value)
Send data to Virtual Pins.
```c++
/* Send integer */
ERa.virtualWrite(pin, 123);

/* Send float, double */
ERa.virtualWrite(pin, 123.456);

/* Send multiple pins */
ERa.virtualWrite(pin, 123, pin2, 12.34f);
```
## ERA_WRITE(vPIN)
`ERA_WRITE` is a function called every time gateway gets a down of Virtual Pin value from the ERa App:<br>
To read the received data use:
```c++
ERA_WRITE(V0) {
    int value = param.getInt();
    Serial.printf("Virtual pin %d get %d\r\n", pin, value);
}
```
## Example with ESP32
https://github.com/eoh-jsc/era-lib/blob/main/examples/ESP32/ESP32_VirtualPin/ESP32_VirtualPin.ino