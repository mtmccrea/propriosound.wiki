## Calibration of Razor IMU

https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/tutorial

## Firmware

### Sparkfun's repo
- [Getting started with the example firmware](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#getting-started-with-the-example-firmware)
- [Using the MPU-9250 DMP Arduino Library](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#using-the-mpu-9250-dmp-arduino-library)

### Razor-AHRS
- https://github.com/Razor-AHRS/razor-9dof-ahrs
- https://github.com/Razor-AHRS/razor-9dof-ahrs/pull/64

## Programming
- [Using the MPU-9250 DMP Arduino Library](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#using-the-mpu-9250-dmp-arduino-library)

#### Enabling sensors
Use `imu.setSensors()` to turn the MPU-9250 sensors on or off.
```c++
// Any of the following defines can be combined:
// INV_XYZ_GYRO, INV_XYZ_ACCEL, INV_XYZ_COMPASS,
// INV_X_GYRO, INV_Y_GYRO, or INV_Z_GYRO
imu.setSensors(INV_XYZ_GYRO | INV_XYZ_ACCEL | INV_XYZ_COMPASS); // Enable all sensors
```

#### Set sensor ranges: gyro, accel, LPF (of gyro & accel)
Set the Full-Scale Range (FSR) of both the accelerometer and gyroscope using the `imu.setAccelFSR()` and `imu.setGyroFSR()` functions.
- *Gyro* ranges: *+/- 250, 500, 1000, or 2000 dps*
- *Accelerometer* options are *+/- 2, 4, 8, or 16 g*
- *Magnetometer* only has one possible full-scale range: *±4912 µT*
- LPF: the digital low-pass filter of the *accelerometer and gyroscope*.
  - The corner freq can be: **188, 98, 42, 20, 10, or 5 Hz**
```c++
// Gyro options are +/- 250, 500, 1000, or 2000 dps
imu.setGyroFSR(2000); // Set gyro to 2000 dps (degrees-per-second)

// Accel options are +/- 2, 4, 8, or 16 g
imu.setAccelFSR(2);   // Set accel to +/-2g

// Magnetometer only has one possible full-scale range -- ±4912 µT.

// LPF: the digital low-pass filter of the *accelerometer and gyroscope*.
// The corner freq can be any of the following: **188, 98, 42, 20, 10, 5 Hz**
imu.setLPF(5); // Set LPF corner frequency to 5Hz
```

#### Set sample rate: accel/gyro, compass (magnetometer)
- Fs of the **accelerometer** and **gyroscope** can reach **1000 Hz**. 
- Fs of **magnetometer** is **1-100 Hz**.
```c++
// The sample rate of the accel/gyro can be set using
// setSampleRate. Acceptable values range from 4Hz to 1kHz
imu.setSampleRate(10); // Set sample rate to 10Hz

// Likewise, set the compass (magnetometer) sample rate using setCompassSampleRate()._****_
imu.setCompassSampleRate(10); // Set mag rate to 10Hz
```
