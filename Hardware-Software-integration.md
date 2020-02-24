_Hardware and software to realize the full system._

(base) -> gh-md-toc --depth=2 https://github.com/mtmccrea/propriosound/wiki/Hardware-Software-integration

## TOC

* [System routing](#system-routing)
* [Sensor fusion](#sensor-fusion)
* [Central computing](#central-computing)
* [Audio software](#audio-software)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)

^[top](#toc)^
## System routing

### Routing diagram

^[top](#toc)^
## Sensor fusion
### 9-axis IMU from SparkFun
- https://www.sparkfun.com/products/13762
- https://github.com/Razor-AHRS/razor-9dof-ahrs
### Quaternions support
- IEM IMU https://git.iem.at/audioplugins/IEMPluginSuite/blob/master/SceneRotator/Source/PluginProcessor.cpp
- ArduinoQuaternion: https://github.com/mtmccrea/ArduinoQuaternion/blob/master/ArduinoQuaternion.sc
### Mr. HeadTracker (IEM)
- https://git.iem.at/DIY/MrHeadTracker/tree/master

^[top](#toc)^
## Absolute Positioning
### Wearable IMU Tracking Sensor
- https://inmagicwetrust.wordpress.com/2015/11/04/diy-project-wearable-imu-tracking-sensor/
- https://www.youtube.com/watch?v=_eL21B09aVs
### Calibration of Razor IMU
https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/tutorial

^[top](#toc)^
## Central computing
### Raspberry pi

#### Audio input

#### Arduino/sensor input

### Bela board
https://bela.io
- Designed around audio processing
- Can it run SuperCollider?
- Can it receive other data types?
  - Sensor Data
  - Serial
  - OSC

^[top](#toc)^
## Audio software
### Supercollider + Ambisonic Toolkit
- https://github.com/supercollider/supercollider
- http://www.ambisonictoolkit.net