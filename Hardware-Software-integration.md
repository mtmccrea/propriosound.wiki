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
### Raspberry pi 4, 4GB RAM (€68,46)
- https://www.raspberrypi.org/products/raspberry-pi-4-model-b/?variant=raspberry-pi-4-model-b-4gb
- https://raspberrypi.dk/en/product/raspberry-pi-4-model-b/?src=raspberrypi
- or Pi 3 B+ (): https://raspberrypi.dk/en/product/raspberry-pi-3-model-b-plus-2/

#### Audio I/O

##### Boards
- Audio Injector "Original Pi Sound Card" ($27 + 13-46 shipping): https://shop.audioinjector.net/detail/Sound_Cards/Original+Pi+Sound+Card
- Cirrus Logic Pi 2/3 Audio board (€35): https://www.element14.com/community/community/raspberry-pi/raspberry-pi-accessories/cirrus_logic_audio_card?ICID=Pi-Accessories-wolfson-audio-space
- Blokas PiSound (€99 + 16 case): [OUT OF STOCK til March] https://blokas.io/pisound/
  - 192kHz 24-bit Stereo Input and Output driven by Burr-Brown chips, DIN-5 MIDI Input and Output ports, user-customizable button and bundled software tools,
- Other: https://elinux.org/index.php?title=RPi_Expansion_Boards#Sound

##### USB interface
- https://thepihut.com/products/usb-audio-adapter

##### USB / Soundcard setup
- https://www.instructables.com/id/Use-USB-Sound-Card-in-Raspberry-Pi/
- https://raspberrypi.stackexchange.com/questions/80072/how-can-i-use-an-external-usb-sound-card-and-set-it-as-default
- ALSA: http://www.volkerschatz.com/noise/alsa.html
- https://www.raspberrypi-spy.co.uk/2019/06/using-a-usb-audio-device-with-the-raspberry-pi/

#### Accessories
- 16GB Micro SD – SanDisk Class 10 – NOOBS (€16,00): https://raspberrypi.dk/en/product/16gb-micro-sd-sandisk-class-10-noobs-lite-2/
- Power Supply (€13,31): https://raspberrypi.dk/en/product/official-raspberry-pi-usb-c-power-supply-eu-5v-3a-white/?src=raspberrypi
- Enclosure (€10,62): https://raspberrypi.dk/en/product/raspberry-pi-4-case-red-white/?src=raspberrypi
- Video cable (€6,59): https://raspberrypi.dk/en/product/micro-hdmi-to-hdmi-cable/?src=raspberrypi
- HiFiBerry DAC+ Standard – RCA (€33,49): https://raspberrypi.dk/en/product/hifiberry-dac-standard-rca/

#### SuperCollider integration
Build SC on Pi 2, 3, or 4
- https://github.com/supercollider/supercollider/blob/develop/README_RASPBERRY_PI.md
- https://github.com/mzero/crunch-pisound/blob/master/build-headless.md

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