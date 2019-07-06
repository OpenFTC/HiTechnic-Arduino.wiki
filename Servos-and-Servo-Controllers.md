### Instantiation

In order to use servos, you will first needs to create an instance of the servo controller class and then attach instances of the servo class to it. For instance:

```cpp
/*
 * NOTE: This assumes you have a few `using`, `define` and `include` statements at the top of your sketch. See the Empty Template examples sketch.
 */

/* Assuming you'd like to declare these on the stack rather than the heap */
HiTechnicServoController servoController1(DaisyChainPosition::FIRST);
HiTechnicServo leftClaw(&servoController1, ServoPort::PORT_1);
HiTechnicServo rightClaw(&servoController1, ServoPort::PORT_2);
```

---

### Using Servos

Once you have created a servo object, the standard methods you're familiar with from the SDK such as `setPosition` can be invoked upon it.

---

### Enabling / Disabling PWM and Timeout

The servo controller has its PWM outputs disabled by default. This means that servos will not move until you enable PWM. You can enable PWM with the following method. The 'noTimeout' parameter sets whether PWM will automatically be disabled if the servo controller receives no communications for 10 seconds.

```cpp
void enablePwm(bool noTimeout);
```

If you would like to manually disable PWM, simply invoke the following method:

```cpp
void disablePwm();
```