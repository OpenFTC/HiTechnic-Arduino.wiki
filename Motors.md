You can create an instance of a motor object as follows:

```cpp
/* Please note that 'someMotorController' is a *pointer* to a motor controller object */

/*
 * If you'd like to work on the stack
 */
HiTechnicMotor someMotor(someMotorController, HiTechnicDcMotorController::MotorPort::MOTOR_PORT_1);

/*
 * If you'd like to work on the heap
 */
HiTechnicMotor* someMotor = new HiTechnicMotor(someMotorController, HiTechnicDcMotorController::MotorPort::MOTOR_PORT_1);
```

Once you have created a motor object, all of the standard methods you're familiar with from the SDK can be invoked upon it. Additionally, you can get/set the PID parameters for the closed loop modes with the following methods:

```cpp
//Set the PID coefficients for this motor
void setPIDCoeffs(uint8_t kP, uint8_t kI, uint8_t kD);

//Get the current PID coefficients for this motor
void getPIDCoeffs(uint8_t* out)
```