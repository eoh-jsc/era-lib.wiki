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

/* Send string */
ERa.virtualWrite(pin, "Hello");

/* Send multiple pins */
ERa.virtualWrite(pin, 123, pin2, 12.34f);
```
**Note 1: ERa data type string: Not support yet.**<br>
**Note 2: Please don't put `ERa.virtualWrite(vPin, value)` in the `void loop()`, use it with [ERaTimer](https://github.com/eoh-jsc/era-lib/wiki/ERaTimer).**
## ERA_WRITE(vPIN)
`ERA_WRITE` is a function called every time gateway gets a down of Virtual Pin value from the ERa App:<br>
To read the received data use:
```c++
ERA_WRITE(V0) {
    int value = param.getInt();
    Serial.printf("Virtual pin %d get %d\r\n", pin, value);
}
```
**Note: For Virtual Pins with numbers > 99, please use `ERA_WRITE_DEFAULT()` API**
## Example with ESP32
Example [here](https://github.com/eoh-jsc/era-lib/blob/main/examples/ESP32/ESP32_VirtualPin/ESP32_VirtualPin.ino)