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

#### SENSOR RANGES/FILTERING: gyro, accel, LPF (of gyro & accel)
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

#### SAMPLE RATES: accel/gyro, compass (magnetometer)
- Fs of the **accelerometer** and **gyroscope** can reach **1000 Hz**. 
- Fs of **magnetometer** is **1-100 Hz**.
```c++
// The sample rate of the accel/gyro can be set using
// setSampleRate. Acceptable values range from 4Hz to 1kHz
imu.setSampleRate(10); // Set sample rate to 10Hz

// Likewise, set the compass (magnetometer) sample rate using setCompassSampleRate()._****_
imu.setCompassSampleRate(10); // Set mag rate to 10Hz
```
### Reading data
#### Updating sensors
Once your IMU is configured to fit your needs...
- read from the sensor by calling `imu.update()`
- then checking the `ax`, `ay`, `az`, `ax`, `ay`, `az`, `ax`, `ay`, and `mz` class variables 
  - e.g. `imu.ax`, `imu.gy`, `imu.mz`, etc.

You can specify which sensors to update by OR'ing `UPDATE_ACCEL`, `UPDATE_GYRO`, `UPDATE_COMPASS`, and/or `UPDATE_TEMPERATURE`.
**The `update()` function defaults to accel, gyro, compass, so you don't have to specify these values.**
```c++
imu.update(UPDATE_ACCEL | UPDATE_GYRO | UPDATE_COMPASS);
```

#### Convert sensor units
Convert the variables, e.g. `imu.ax`, `imu.gy`, `imu.mz`, etc., from raw, **signed 16-bit values** to their **sensor's respective units** by passing them to the `calcGyro`, `calcAccel`, and `calcMag` functions:
```c++
float accelX = imu.calcAccel(imu.ax); // accelX is x-axis acceleration in g's
float accelY = imu.calcAccel(imu.ay); // accelY is y-axis acceleration in g's
float accelZ = imu.calcAccel(imu.az); // accelZ is z-axis acceleration in g's

float gyroX = imu.calcGyro(imu.gx);   // gyroX is x-axis rotation in dps
float gyroY = imu.calcGyro(imu.gy);   // gyroY is y-axis rotation in dps
float gyroZ = imu.calcGyro(imu.gz);   // gyroZ is z-axis rotation in dps

float magX = imu.calcMag(imu.mx);     // magX is x-axis magnetic field in uT
float magY = imu.calcMag(imu.my);     // magY is y-axis magnetic field in uT
float magZ = imu.calcMag(imu.mz);     // magZ is z-axis magnetic field in uT
```

#### Interrupt or Data-Ready
Get data as soon as it's available, see ["Using the Interrupt or Data-Ready"](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#using-the-mpu-9250-dmp-arduino-library)

### Using the DMP
The MPU-9250's digital motion processor (DMP) allows you to offload tasks like quaternion calculation, step-counting, and orientation-determining off to the IMU.

#### Initialize the DMP
1. First, initialize the DMP by calling the `dmpBegin()` function. 
  - This should be called after `imu.begin()`.
2. `dmpBegin()`'s first parameter specifies which features of the DMP you want to enable. 
  - It can be an OR'd combination of any of the flags below.
    - *Note* only use one of the pair of quaternion-calculating features, as well as the calibrated and raw gyroscope data gathering features.
3. A second, optional parameter for `dmpBegin()` is the update rate.
  - **update rate** can be anywhere between 4 and 200 Hz.

Quaternions
- `DMP_FEATURE_6X_LP_QUAT` -- 6-axis (accelerometer and gyroscope) quaternion calculation.
- `DMP_FEATURE_LP_QUAT`    -- Low-power (accelerometer only) quaternion calculation.

Gyro calibration
- `DMP_FEATURE_GYRO_CAL`   -- Gyroscope calibration. After 8 seconds of no motion, the gyroscope axes are re-calibrated to 0.

Raw Data
- `DMP_FEATURE_SEND_RAW_ACCEL` -- Sends raw accelerometer data to the DMP's FIFO buffer.
- `DMP_FEATURE_SEND_RAW_GYRO`  -- Sends raw gyroscope data to the DMP's FIFO buffer.
- `DMP_FEATURE_SEND_CAL_GYRO`  -- Sends calibrated gyroscope data to the DMP's FIFO buffer.

Interaction
- `DMP_FEATURE_TAP`            -- Single and/or double-tap detection in any of the three planes.
- `DMP_FEATURE_ANDROID_ORIENT` -- Detects portrait, landscape, reverse portrait, and reverse landscape orientations.
- `DMP_FEATURE_PEDOMETER`      -- Pedometer counts steps and the amount of time those steps were taken in.

Here's a quick example, demonstrating how to initialize the DMP to stream accelerometer, calibrated gyroscope, and quaternion data:
```c++
void setup
{
    imu.begin(); // Initialize the MPU-9250.

    // Initialize the digital motion processor
    imu.dmpBegin(DMP_FEATURE_SEND_RAW_ACCEL | // Send accelerometer data
                 DMP_FEATURE_GYRO_CAL       | // Calibrate the gyro data
                 DMP_FEATURE_SEND_CAL_GYRO  | // Send calibrated gyro data
                 DMP_FEATURE_6X_LP_QUAT     , // Calculate quat's with accel/gyro
                 10);                         // Set update rate to 10Hz.
}
```

#### Read the DMP
The DMP streams its data to the MPU-9250's 512-byte first-in, first-out (FIFO) buffer, so to get data from the DMP, the FIFO must be updated. 
- Use the `imu.fifoAvailable()` function, to check how full the FIFO is. 
- Then call `imu.dmpUpdateFifo()` to read from the top of the FIFO.
  - The following variables will have data from the top of the FIFO:
    - `imu.ax`, `imu.ay`, `imu.az` -- Accelerometer
    - `imu.gx`, `imu.gy`, `imu.gz` -- calibrated gyroscope
    - `imu.qw`, `imu.qx`, `imu.qy`, and `imu.qz` -- quaternions
```c++
if ( imu.fifoAvailable() > 0 ) // Check for new data in the FIFO
{
    // Use dmpUpdateFifo to update the ax, gx, qx, etc. values
    if ( imu.dmpUpdateFifo() == INV_SUCCESS )
    {
        // The following variables will have data from the top of the FIFO:
        // imu.ax, imu.ay, imu.az, -- Accelerometer
        // imu.gx, imu.gy, imu.gz -- calibrated gyroscope
        // and imu.qw, imu.qx, imu.qy, and imu.qz -- quaternions
    }
}
```

### Examples
Check Out the Examples!
The MPU-9250 DMP library includes a handful of examples, which demonstrate everything from getting raw sensor data from the IMU to using the digital motion processor to track steps or orientation. Check out those examples under the `File > Examples > SparkFun MPU-9250 DMP Arduino Library` menu as you continue working with the library.