_Hardware and software to realize the full system._

## TOC
* [System routing](#system-routing)
  * [Routing diagram](#routing-diagram)
* [Sensor fusion](#sensor-fusion)
  * [9\-axis IMU from SparkFun](#9-axis-imu-from-sparkfun)
  * [Quaternions support](#quaternions-support)
  * [Mr\. HeadTracker (IEM)](#mr-headtracker-iem)
* [Magnetometer calibration](#magnetometer-calibration)
* [Absolute Positioning](#absolute-positioning)
  * [Wearable IMU Tracking Sensor](#wearable-imu-tracking-sensor)
  * [Calibration of Razor IMU](#calibration-of-razor-imu)
* [Central computing](#central-computing)
  * [General Electronics](#general-electronics)
  * [Raspberry pi 4, 4GB RAM (€68,46)](#raspberry-pi-4-4gb-ram-6846)
  * [Bela board](#bela-board)
* [Audio software](#audio-software)
  * [Supercollider \+ Ambisonic Toolkit](#supercollider--ambisonic-toolkit)

`(base) -> gh-md-toc --depth=2 https://github.com/mtmccrea/propriosound/wiki/Hardware-Software-integration`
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

## Magnetometer calibration
- https://memsblog.wordpress.com/2011/03/22/hard-and-soft-iron-magnetic-compensation-explained/
- https://www.fierceelectronics.com/components/compensating-for-tilt-hard-iron-and-soft-iron-effects

^[top](#toc)^
## Absolute Positioning
### Wearable IMU Tracking Sensor
- https://inmagicwetrust.wordpress.com/2015/11/04/diy-project-wearable-imu-tracking-sensor/
- https://www.youtube.com/watch?v=_eL21B09aVs
### Calibration of Razor IMU
https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/tutorial

^[top](#toc)^
## Central computing

### General Electronics
- https://www.partco.fi/en/2201-raspberry-pi

### Raspberry pi 4, 4GB RAM (€68,46)
- https://www.raspberrypi.org/products/raspberry-pi-4-model-b/?variant=raspberry-pi-4-model-b-4gb
- https://raspberrypi.dk/en/product/raspberry-pi-4-model-b/?src=raspberrypi
- or Pi 3 B+ (): https://raspberrypi.dk/en/product/raspberry-pi-3-model-b-plus-2/

#### Audio I/O
- HiFiBerry DAC+ Standard – RCA (€33,49): https://raspberrypi.dk/en/product/hifiberry-dac-standard-rca/

The use the input functionality of the DAC+ ADC, you will need to update the Linux kernel to at least version 4.18.12. As the official Raspbian kernel now already includes the the necessary drivers, you might not need to upgrade your system. If you’re still using an older kernel, have a look here how to update the kernel:
  - https://www.hifiberry.com/docs/software/updating-the-linux-kernel/
  -  To find out what kernel version you're already running, in a terminal, run the command `uname -a`

##### Boards (archived, chose HiFiBerry DAC, see above)
- https://www.hifiberry.com/blog/announcing-the-dac-dsp/
- Audio Injector "Original Pi Sound Card" ($27 + 13-46 shipping): https://shop.audioinjector.net/detail/Sound_Cards/Original+Pi+Sound+Card
 - http://www.audioinjector.net/rpi-hat
- Cirrus Logic Pi 2/3 Audio board (€35): https://www.element14.com/community/community/raspberry-pi/raspberry-pi-accessories/cirrus_logic_audio_card?ICID=Pi-Accessories-wolfson-audio-space
- Blokas PiSound (€99 + 16 case): [OUT OF STOCK til March] https://blokas.io/pisound/
  - 192kHz 24-bit Stereo Input and Output driven by Burr-Brown chips, DIN-5 MIDI Input and Output ports, user-
customizable button and bundled software tools
  - https://community.blokas.io/t/pisound-out-of-stock-ship-in-2020/1438/3
- Other: https://elinux.org/index.php?title=RPi_Expansion_Boards#Sound
- IQaudIO Pi-DAC PRO Full-HD Audio Card (€50) [out of stock]: https://thepihut.com/products/iqaudio-pi-dac-pro-full-hd-audio-card

##### USB interface
- https://thepihut.com/products/usb-audio-adapter
- https://www.amazon.com/s?k=usb+sound+adapter&language=en_US&imprToken=G1sT.OqYhMYuEaxG3u8ydw&linkCode=sl2&linkId=a26d12d2684aded78190dfb68146e252&slotNum=0&tag=rpispy09-20&ref=nb_sb_noss_2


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
- [Building for Raspberry Pi](#supercollider-integration)