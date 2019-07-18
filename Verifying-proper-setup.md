Once you have wired the controllers, installed the library, and changed the I2C speed, you should run the `ControllerScanner` [example](Accessing-the-examples-from-within-the-Arduino-IDE) to verify you have set everything up correctly. Results are written to the serial port and can be viewed using the Arduino IDE's *Serial Monitor*. A successful scan will look something like this:

```
Probing I2C bus for HiTechnic controllers...
--> Motor controller at daisy chain address 2
--> Servo controller at daisy chain address 1
Retrying in 5 seconds
```