You can create an instance of the servo controller class as follows:

```cpp
//Please remember to adjust the daisy chain position parameter according to your configuration
HiTechnicServoController* someServoController = new HiTechnicServoController(HiTechnicController::DAISY_CHAIN_POSITION_FIRST);
```

Once you have created a servo controller object, the following methods can be invoked upon it. However, you will most likely want to use [the servo class](../Servos) rather than interfacing with the servo controller directly.

```cpp
//Set the position for a servo
//NOTE: unlike the SDK, the position range is
//an unsigned 8-bit integer (0 to 255)
void setServoPosition(ServoPort port, uint8_t pos);

//Enables the servos
//Parameter 'noTimeout' enables or disables 10-second no-comms timeout
void enablePwm(bool noTimeout);

//Disables the servos
void disablePwm();

//Sets the step time
//Range is 1 to 15
void setStepTime(uint8_t t);

//Gets the last commanded position of a servo
//NOTE: unlike the SDK, the position range is
//an unsigned 8-bit integer (0 to 255)
uint8_t getServoPosition(ServoPort port);
```