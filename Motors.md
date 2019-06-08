You can create an instance of a motor object as follows:

```cpp
//Please note that 'someMotorController' is a *pointer* to a motor controller object
HiTechnicMotor* someMotor = new HiTechnicMotor(someMotorController, HiTechnicDcMotorController::MotorPort::MOTOR_PORT_1);
```

Once you have created a motor object, the following methods can be invoked upon it:

```cpp
//Set the power for this motor
//NOTE: Unlike the SDK, the power range is
//a signed 8-bit integer (-128 to 127)
void setMotorPower(int8_t power);

//Get the encoder value for this motor
int32_t getMotorCurrentPosition();

//Set the zero power behavior for this motor. The available modes
//mirror those in the SDK:
//    FLOAT
//    BRAKE
void setMotorZeroPowerBehavior(ZeroPowerBehavior b);

//Set the run mode for this motor. The available modes mirror
//those in the SDK:
//    RUN_WITHOUT_ENCODER
//    RUN_USING_ENCODER
//    RUN_TO_POSITION
//    STOP_AND_RESET_ENCODER
void setMotorRunMode(RunMode mode);

//Set the position this motor should target in RTP mode
void setMotorTargetPosition(int32_t tPos);

//Find out whether this motor is NOT yet at its target position
bool isMotorBusy();

//Set the PID coefficients for this motor
void setPIDCoeffs(uint8_t kP, uint8_t kI, uint8_t kD);

//Set the PID coefficients individually for the motor
void setPCoeff(uint8_t kP);
void setICoeff(uint8_t kI);
void setDCoeff(uint8_t kD);
```