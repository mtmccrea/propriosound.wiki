_Hardware ideas for tracking parts of the body, with respect to a body-centered origin (head, chest, etc.)_
## TOC
* [Camera](#camera)
* [Camera \+ depth](#camera--depth)
* [Skeleton tracking](#skeleton-tracking)
* [Accelerometers](#accelerometers)
* [RFID](#rfid)
* [Base station or other external hubs](#base-station-or-other-external-hubs)
* [Sensor Fusion](#sensor-fusion)
* [Software](#software)


Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)

```
->   gh-md-toc --depth=2 https://github.com/mtmccrea/propriosound/wiki/Propriosensing
```

## Camera 
### Optic tracking - relative position and orientation
Could be used to track hands with `n` playstation eye cameras that cost ~7€/camera
Driver: [Link](https://codelaboratories.com/downloads/)
[example video](https://www.youtube.com/watch?time_continue=386&v=M_VN4mMA6Cw&feature=emb_title)

### Marker-based positional tracking
https://inmagicwetrust.wordpress.com/2015/11/05/marker-based-positional-tracking/

^[top](#toc)^
## Camera + depth
### Intel RealSense
https://www.intel.com/content/www/us/en/architecture-and-technology/realsense-overview.html
- depth sensing camera
- more info TBD

## Skeleton tracking
### Skeltrack
https://github.com/joaquimrocha/Skeltrack
- Skeltrack is a Free and Open Source Software library for tracking
the human skeleton joints from depth images.
- It is implemented with GLib and uses plain mathematics to detect
the human skeleton and although it does not use any database, it
was inspired by Andreas Baak's paper:
  - A Data-Driven Approach for Real-Time Full Body Pose Reconstruction
from a Depth Camera

^[top](#toc)^
## Accelerometers

### 9-axis IMU from SparkFun
https://www.sparkfun.com/products/13762
- fairly good support in SparkFun ecosystem
- i2c-capable

### wearable position tracking sensor
- https://www.youtube.com/watch?v=_eL21B09aVs
- https://inmagicwetrust.wordpress.com/2015/11/04/diy-project-wearable-imu-tracking-sensor/

^[top](#toc)^
## RFID


^[top](#toc)^
## Base station or other external hubs
### POZXYZ
https://www.pozyx.io/products-and-services/creator
- Performs real-time 2D or 3D positioning using ultra-wideband TWR.
- Performs wireless communication between devices.
- Support up to 8 wireless anchors within range.
- Support update rates up to 125Hz (single tag).
- Collects additional data using the other sensors on the board (IMU and pressure sensor).
- Tags and anchors are fully compatible with Arduino or Raspberry Pi.

^[top](#toc)^
## Sensor Fusion
### WekiNator
http://www.wekinator.org
- machine learning for arbitrary sensor inputs 
- possible multi-sensor aggregator for arm position
  - imagine, for example an array of bend sensors on each arm, trained on poses

^[top](#toc)^
## Software
### OpenMovement
https://github.com/digitalinteraction/openmovement
- Open Movement devices are miniature, embeddable, open source sensors developed at Newcastle University, UK.
