This library has been written with ease of porting in mind. All files except `HiTechnicController.cpp` are standard, hardware-independent C++.

Thus, the only file which will need to be modified when porting is `HiTechnicController.cpp`. To make things even easier, the specific functions within that file that are hardware-specific have been marked with the following comment:

```
/*
 *    ===  HARDWARE SPECIFIC  ===
 * .....
 */