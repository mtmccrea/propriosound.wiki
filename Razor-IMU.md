## Table of Contents
  * [Product page](#product-page)
* [Calibration of Razor IMU](#calibration-of-razor-imu)
* [Firmware](#firmware)
  * [Sparkfun's repo](#sparkfuns-repo)
  * [Razor\-AHRS](#razor-ahrs)
* [Programming](#programming)
    * [Enabling sensors](#enabling-sensors)
    * [IMPORTANT NOTE](#important-note)
    * [SENSOR RANGES/FILTERING: gyro, accel, LPF (of gyro &amp; accel)](#sensor-rangesfiltering-gyro-accel-lpf-of-gyro--accel)
    * [SAMPLE RATES: accel/gyro, compass (magnetometer)](#sample-rates-accelgyro-compass-magnetometer)
  * [Reading data](#reading-data)
    * [Updating sensors](#updating-sensors)
    * [Convert sensor units](#convert-sensor-units)
    * [Interrupt or Data\-Ready](#interrupt-or-data-ready)
  * [Using the DMP](#using-the-dmp)
    * [Initialize the DMP](#initialize-the-dmp)
    * [Read the DMP](#read-the-dmp)
  * [Examples](#examples)
    * [Quaternions and Euler coordinates](#quaternions-and-euler-coordinates)
      * [Other notes on quaternions](#other-notes-on-quaternions)

`gh-md-toc https://github.com/mtmccrea/propriosound/wiki/Razor-IMU/`

### Product page
- https://www.sparkfun.com/products/14001

## Calibration of Razor IMU

https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/tutorial

**NOTE** the (extended magnetometer calibration)[https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/Tutorial#extended-magnetometer-calibration] requires a processing library: EJML for fast linear algebra operations. Recent versions DON'T WORK. But the sketch is tested to work with version 0.23, which can be found (HERE)[https://jar-download.com/artifacts/com.googlecode.efficient-java-matrix-library/ejml/0.23/source-code].

[^top^](#table-of-contents)
## Firmware

### Sparkfun's repo
- [Getting started with the example firmware](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#getting-started-with-the-example-firmware)
- [Using the MPU-9250 DMP Arduino Library](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#using-the-mpu-9250-dmp-arduino-library)

### Razor-AHRS
- https://github.com/Razor-AHRS/razor-9dof-ahrs
- https://github.com/Razor-AHRS/razor-9dof-ahrs/pull/64

[^top^](#table-of-contents)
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

####  IMPORTANT NOTE
- From work done in [this fork](https://github.com/Razor-AHRS/razor-9dof-ahrs/pull/64/files)
  - From [Arduino/Razor_AHRS/Sensors.ino](https://github.com/Razor-AHRS/razor-9dof-ahrs/pull/64/files#diff-74a90c90460c827f89afc657a9005639)
1. If you do not enable `DMP_FEATURE_TAP`, then the **interrupts will be at 200Hz** even if fifo rate is set at a different rate. 
  - To avoid this issue include the `DMP_FEATURE_TAP`.
2. DMP sensor fusion **only works with gyro at +-2000dps and accel +-2G**

#### SENSOR RANGES/FILTERING: gyro, accel, LPF (of gyro & accel)
Set the Full-Scale Range (FSR) of both the accelerometer and gyroscope using the `imu.setAccelFSR()` and `imu.setGyroFSR()` functions.
- **Gyro** ranges: **+/- 250, 500, 1000, or 2000 dps**
- **Accelerometer* options are *+/- 2, 4, 8, or 16 g**
- **Magnetometer** only has one possible full-scale range: **±4912 µT**
- LPF: the digital low-pass filter of the **accelerometer and gyroscope**.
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

[^top^](#table-of-contents)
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
Another example, for quaternions
```c++
#include <SparkFunMPU9250-DMP.h>
#define SerialPort SerialUSB
MPU9250_DMP imu;

void setup() 
{
  SerialPort.begin(115200);

  // Call imu.begin() to verify communication and initialize
  if (imu.begin() != INV_SUCCESS)
  {
    while (1)
    {
      SerialPort.println("Unable to communicate with MPU-9250");
      SerialPort.println("Check connections, and try again.");
      SerialPort.println();
      delay(3000);
    }
  }
  
  imu.dmpBegin(DMP_FEATURE_6X_LP_QUAT | // Enable 6-axis quat
               DMP_FEATURE_GYRO_CAL,    // Use gyro calibration
              10);                      // Set DMP FIFO rate to 10 Hz
}
```

[^top^](#table-of-contents)
#### Read the DMP
The DMP streams its data to the MPU-9250's 512-byte first-in, first-out (FIFO) buffer, so to get data from the DMP, the FIFO must be updated. 
- Use the `imu.fifoAvailable()` function, to check how full the FIFO is. 
- Then call `imu.dmpUpdateFifo()` to read from the top of the FIFO.
  - The following variables will have data from the top of the FIFO:
    - `imu.ax`, `imu.ay`, `imu.az` -- Accelerometer
    - `imu.gx`, `imu.gy`, `imu.gz` -- calibrated gyroscope
    - `imu.qw`, `imu.qx`, `imu.qy`, and `imu.qz` -- quaternions
    - `imu.time` -- time the sensors updated, in ms

```c++
void loop() 
{
  if ( imu.fifoAvailable() > 0 ) // Check for new data in the FIFO
  {
      // Use dmpUpdateFifo to update the ax, gx, qx, etc. values
      if ( imu.dmpUpdateFifo() == INV_SUCCESS )
      {
          // The imu sensor variables will now have data from the top of the FIFO.
          printIMUData();
      }
  }
}

void printIMUData(void)
{  
  // After calling update() the ax, ay, az, gx, gy, gz, mx,
  // my, mz, time, and/or temerature class variables are all
  // updated. Access them by placing the object. in front:

  // Use the calcAccel, calcGyro, and calcMag functions to
  // convert the raw sensor readings (signed 16-bit values)
  // to their respective units.
  float accelX = imu.calcAccel(imu.ax);
  float accelY = imu.calcAccel(imu.ay);
  float accelZ = imu.calcAccel(imu.az);
  float gyroX = imu.calcGyro(imu.gx);
  float gyroY = imu.calcGyro(imu.gy);
  float gyroZ = imu.calcGyro(imu.gz);
  
  SerialPort.println("Accel: " + String(accelX) + ", " +
              String(accelY) + ", " + String(accelZ) + " g");
  SerialPort.println("Gyro: " + String(gyroX) + ", " +
              String(gyroY) + ", " + String(gyroZ) + " dps");
  SerialPort.println("Time: " + String(imu.time) + " ms");
  SerialPort.println();
}
```
Alternatively, respond based on how full the FIFO buffer is:
```c++
  // fifoAvailable returns the number of bytes in the FIFO
  // The FIFO is 512 bytes max. We'll read when it reaches
  // half of that.
  if ( imu.fifoAvailable() >= 256)
  {
    // Then read while there is data in the FIFO
    while ( imu.fifoAvailable() > 0)
    {
    // Call updateFifo to update ax, ay, az, gx, gy, and/or gz
      if ( imu.updateFifo() == INV_SUCCESS)
      {
        printIMUData();
      }
    }
  }
```

[^top^](#table-of-contents)
### Examples
Check Out the Examples!
The MPU-9250 DMP library includes a handful of examples, which demonstrate everything from getting raw sensor data from the IMU to using the digital motion processor to track steps or orientation. Check out those examples under the `File > Examples > SparkFun MPU-9250 DMP Arduino Library` menu as you continue working with the library.

#### Quaternions and Euler coordinates
From the `MPU9250_DMP_Quaternion` Quaternion example for MPU-9250 DMP Arduino Library 
```c++
void loop() 
{
  // Check for new data in the FIFO
  if ( imu.fifoAvailable() )
  {
    // Use dmpUpdateFifo to update the ax, gx, mx, etc. values
    if ( imu.dmpUpdateFifo() == INV_SUCCESS)
    {
      // computeEulerAngles can be used 
      // -- after updating the quaternion values via 'imu.dmpUpdateFifo()'-- 
      // to estimate roll, pitch, and yaw
      imu.computeEulerAngles();
      printIMUData();
    }
  }
}

void printIMUData(void)
{  
  // After calling dmpUpdateFifo() the ax, gx, mx, etc. values
  // are all updated.
  // Quaternion values are, by default, stored in Q30 long
  // format. calcQuat turns them into a float between -1 and 1
  float q0 = imu.calcQuat(imu.qw);
  float q1 = imu.calcQuat(imu.qx);
  float q2 = imu.calcQuat(imu.qy);
  float q3 = imu.calcQuat(imu.qz);

  SerialPort.println("Q: " + String(q0, 4) + ", " +
                    String(q1, 4) + ", " + String(q2, 4) + 
                    ", " + String(q3, 4));
  SerialPort.println("R/P/Y: " + String(imu.roll) + ", "
            + String(imu.pitch) + ", " + String(imu.yaw));
  SerialPort.println("Time: " + String(imu.time) + " ms");
  SerialPort.println();
}
```

##### Other notes on quaternions
From `dmp_read_fifo()` in `9DOF_Razor_IMU/Libraries/Arduino/src/util/inv_mpu_dmp_motion_driver.c`
**note:**: "// Let's start by scaling down the quaternion data to avoid long long math."
```c
    /* Parse DMP packet. */
    if (dmp.feature_mask & (DMP_FEATURE_LP_QUAT | DMP_FEATURE_6X_LP_QUAT)) {
#ifdef FIFO_CORRUPTION_CHECK
        long quat_q14[4], quat_mag_sq;
#endif
        quat[0] = ((long)fifo_data[0] << 24) | ((long)fifo_data[1] << 16) |
            ((long)fifo_data[2] << 8) | fifo_data[3];
        quat[1] = ((long)fifo_data[4] << 24) | ((long)fifo_data[5] << 16) |
            ((long)fifo_data[6] << 8) | fifo_data[7];
        quat[2] = ((long)fifo_data[8] << 24) | ((long)fifo_data[9] << 16) |
            ((long)fifo_data[10] << 8) | fifo_data[11];
        quat[3] = ((long)fifo_data[12] << 24) | ((long)fifo_data[13] << 16) |
            ((long)fifo_data[14] << 8) | fifo_data[15];
        ii += 16;
#ifdef FIFO_CORRUPTION_CHECK
        /* We can detect a corrupted FIFO by monitoring the quaternion data and
         * ensuring that the magnitude is always normalized to one. This
         * shouldn't happen in normal operation, but if an I2C error occurs,
         * the FIFO reads might become misaligned.
         *
         * Let's start by scaling down the quaternion data to avoid long long
         * math.
         */
        quat_q14[0] = quat[0] >> 16;
        quat_q14[1] = quat[1] >> 16;
        quat_q14[2] = quat[2] >> 16;
        quat_q14[3] = quat[3] >> 16;
        quat_mag_sq = quat_q14[0] * quat_q14[0] + quat_q14[1] * quat_q14[1] +
            quat_q14[2] * quat_q14[2] + quat_q14[3] * quat_q14[3];
        if ((quat_mag_sq < QUAT_MAG_SQ_MIN) ||
            (quat_mag_sq > QUAT_MAG_SQ_MAX)) {
            /* Quaternion is outside of the acceptable threshold. */
            mpu_reset_fifo();
            sensors[0] = 0;
            return -1;
        }
        sensors[0] |= INV_WXYZ_QUAT;
#endif
    }
```
