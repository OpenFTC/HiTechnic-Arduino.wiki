You can create an instance of a servo object as follows:

```cpp
//Please note that 'someServoControler' is a *pointer* to a servo controller object
HiTechnicServo* someServo = new HiTechnicServo(someServoController, HiTechnicServoController::SERVO_PORT_1);
```

Once you have created a servo object, the following methods can be invoked upon it:

```cpp
//Set the position for this servo
//NOTE: unlike the SDK, the position range is
//an unsigned 8-bit integer (0 to 255)
void setPosition(uint8_t pos);

//Gets the last commanded position of this servo
//NOTE: unlike the SDK, the position range is
//an unsigned 8-bit integer (0 to 255)
uint8_t getPosition();
```