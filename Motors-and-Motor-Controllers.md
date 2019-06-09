### Instantiation

In order to use motors, you will first needs to create an instance of the motor controller class and then attach instances of the motor class to it. For instance:

```cpp
/* Assuming you'd like to declare these on the stack rather than the heap */
HiTechnicDcMotorController driveTrainMotorController(HiTechnicController::DAISY_CHAIN_POSITION_FIRST);
HiTechnicMotor leftDriveMotor(&driveTrainMotorController, HiTechnicDcMotorController::MotorPort::MOTOR_PORT_1);
HiTechnicMotor rightDriveMotor(&driveTrainMotorController, HiTechnicDcMotorController::MotorPort::MOTOR_PORT_2);
```
---

### Using Motors

Once you have created a motor object, all of the standard methods you're familiar with from the SDK such as `getCurrentPosition` and `setMode` can be invoked upon it. Additionally, you can get/set the PID parameters for the closed loop modes with the following methods:

```cpp
void setPIDCoeffs(uint8_t kP, uint8_t kI, uint8_t kD);
void getPIDCoeffs(uint8_t* out);
```
---

### Battery Voltage

The motor controller can report the battery voltage through the following methods:

```cpp
uint16_t getBatteryVoltageMillivolts();
float getBatteryVoltage();
```
---

### Timeout

By default, the motor controller will timeout and disable the motors if it does not receive any communications for a period of 2.5 seconds. If you wish, this timeout can be disabled by invoking the following method:

```cpp
void setTimeoutEnabled(bool timeoutEnabled);
```