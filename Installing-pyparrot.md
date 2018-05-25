# Installing pyparrot

## Requirements

### Hardware

* Parrot Mambo FPV: If you have a Mambo FPV (e.g. you have the camera), you can use the wifi interface.  The wifi interface will work on Mac, Linux, or Windows.  

* Parrot Mambo without FPV camera: If you have a Mambo without the camera, you will use the BLE interface. pyparrot currently only supports linux for BLE.  The BLE interface was developed on a Raspberry Pi 3 Model B but it has been tested on other Linux machines.  

* Parrot Bebop 2: The Bebop interface was tested on a Bebop 2 using a laptop with wifi (any wifi enabled device should work).

## Installing

To install pyparrot, type:
```
pip install pyparrot
```

Note that this will install untangle if it is not already installed.  The connection support needs to be installed manually by which type of connection you want.  This is described below.

### Software

Software requirements are listed below by type of connection to the drone.

* All drones:  Python 3

   I use the [anaconda](https://www.anaconda.com/download/) installer and package manager for python. 
   
* All drones: untangle package
   ```
   pip install untangle
   ```

* Vision:  If you intend to process the camera files, you will need to install opencv and ffmpeg.  I installed ffmpeg using brew for the mac but apt-get on linux should also work.

* Wifi connection: [zeroconf](https://pypi.python.org/pypi/zeroconf)

   To install zeroconf software do the following:

   ```
   pip install zeroconf
   ```

* BLE connection: pybluez (note this is ONLY for support without the camera!)

   To install the BLE software do the following:

   ```
   sudo apt-get install bluetooth
   sudo apt-get install bluez
   sudo apt-get install python-bluez
   ```

   It is possible you need to install bluepy (if it isn't already there).  These commands should do it:
   ```
   sudo apt-get install python-pip libglib2.0-dev
   sudo pip install bluepy
   sudo apt-get update
   ```
