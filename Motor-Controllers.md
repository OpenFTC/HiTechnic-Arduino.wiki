You can create an instance of the motor controller class as follows:

```cpp
//Please remember to adjust the daisy chain position parameter according to your configuration
HiTechnicDcMotorController* someMotorController = new HiTechnicDcMotorController(HiTechnicController::DAISY_CHAIN_POSITION_FIRST);
```

After you have a motor controller object, the following methods can be invoked upon it. However, you will most likely wish to use [the motor class](../Motors) rather than interfacing with the motor controller directly.

```cpp
//Set the power for a single motor
//NOTE: Unlike the SDK, the power range is
//a signed 8-bit integer (-128 to 127)
void setMotorPower(MotorPort port, int8_t power);

//Set the power for both motors at the same time
//NOTE: Unlike the SDK, the power range is
//a signed 8-bit integer (-128 to 127)
void setMotorPowers(int8_t power1, int8_t power2);

//Get the encoder value for a motor
int32_t getMotorCurrentPosition(MotorPort port);

//Set the zero power behavior for a motor. The available modes
//mirror those in the SDK:
//    FLOAT
//    BRAKE
void setMotorZeroPowerBehavior(MotorPort port, ZeroPowerBehavior b);

//Set the run mode for a motor. The available modes mirror
//those in the SDK:
//    RUN_WITHOUT_ENCODER
//    RUN_USING_ENCODER
//    RUN_TO_POSITION
//    STOP_AND_RESET_ENCODER
void setMotorRunMode(MotorPort port, RunMode mode);

//Set the position a motor should target in RTP mode
void setMotorTargetPosition(MotorPort port, int32_t tPos);

//Find out whether a motor is NOT yet at its target position
bool isMotorBusy(MotorPort port);

//Set the PID coefficients for a motor
void setMotorPIDCoeffs(MotorPort port, uint8_t kP, uint8_t kI, uint8_t kD);

//Set the PID coefficients individually for a motor
void setMotorPCoeff(MotorPort port, uint8_t kP);
void setMotorICoeff(MotorPort port, uint8_t kI);
void setMotorDCoeff(MotorPort port, uint8_t kD);

//Get the battery voltage in millivolts
uint16_t getBatteryVoltage();

//Get the battery voltage as a floating-point value in volts
float getBatteryVoltageFloat();

//Set whether the controller's internal 2500ms no-comms timeout should be activated
void setTimeoutEnabled(bool timeoutEnabled);
```