## Bebop commands

Each of the commands available to control the Bebop is listed below with its documentation.  The code is also well documented.  All of the functions preceeded with an underscore are intended to be internal functions are not listed below.  Note that the bebop is still under very active development.

* ```Bebop(address)``` create a mambo object with the specific harware address (found using findMambo)
* ```connect(num_retries)``` connect to the Bebop's wifi services.  This performs a handshake.  This can take several seconds to ensure the connection is working.  You can specify a maximum number of re-tries.  Returns true if the connection suceeded or False otherwise.  
* ```disconnect()``` disconnect from the BLE connection
* ```takeoff()``` Sends a single takeoff command to the bebop.  This is not the recommended method.
* ```safe_takeoff(timeout)``` This is the recommended method for takeoff.  It sends a command and then checks the sensors (via flying state) to ensure the bebop is actually taking off.  Then it waits until the bebop is flying or hovering to return.
* ```land()``` Sends a single land command to the bebop.  This is not the recommended method.
* ```safe_land(timeout)``` This is the recommended method to land the bebop.  Sends commands until the bebop has actually reached the landed state.
* ```flip(direction)``` Sends the flip command to the bebop. Valid directions to flip are: front, back, right, left.
* ```smart_sleep()``` This sleeps the number of seconds but wakes for all wifi notifications.  You should always use this instead of just directly calling time.sleep()
* ```ask_for_state_update()``` This sends a request to the bebop to send back ALL states. This command will return immediately but you should wait a few seconds before using the new state information as it can take awhile.
* ```fly_direct(roll, pitch, yaw, vertical_movement, duration)``` Fly the bebop directly using the specified roll, pitch, yaw, and vertical movements.  The commands are repeated for duration seconds.  Note there are currently no sensors reported back to the user to ensure that these are working but hopefully that is addressed in a future firmware upgrade.  Each value ranges from -100 to 100.  
* ```start_video_stream()```: tells the bebop to start streaming the video
* ```stop_video_stream()```: tells the bebop to stop streaming the video
* ```set_video_stream_mode(mode)```: set the video mode to one of three choices: "low_latency", "high_reliability", "high_reliability_low_framerate".  low_latency is the default.

## Bebop sensors

All of the sensor data that is passed back to the Bebop is saved in a python dictionary.  Since the Bebop code is still under active development, there will eventually be extra variables saved outside of the dictionary.  The data is stored in  the BebopSensors class.

The sensors are:
* flying_state: This is updated as frequently as the drone sends it out and can be one of "landed", "takingoff", "hovering", "flying", "landing", "emergency", "usertakeoff", "motor_ramping", "emergency_landing".  These are the values as specified in [ardrone3.xml](https://github.com/amymcgovern/pyparrot/blob/master/commandsandsensors/ardrone3.xml)
* sensors_dict: all other sensors are saved by name in a dictionary.  The names come from the [ardrone3.xml](https://github.com/amymcgovern/pyparrot/blob/master/commandsandsensors/ardrone3.xml) and [common.xml](https://github.com/amymcgovern/pyparrot/blob/master/commandsandsensors/common.xml). 

## Planned updates/extensions

This is a work in progress.  Planned extensions include:

* **Mambo**

   * FPV camera.  The FPV camera works but the Raspberry Pi can't handle the framerate so you should only use it on a machine that can handle the framerate (30 fps).  MamboVision is still under active development.  
   * Downloading pictures from the downward facing camera.  We can take photos from it (mambo.take_picture()) but I haven't figured out the protocol to download the photos remotely yet.  When I figure that out, I will update the code.
   
* **Bebop**
   * Vision: Now that we have vision streaming, my next priority is to get vision into a BebopVision class and implement callbacks for both BebopVision and Mambo vision.
   * Navigation: The Bebop has a lot of additional navigation commands available.  I will implement and test these once the vision is working.  For example, the relative move command seems quite useful.  

## Major updates and releases:
* 2/6/2018: Updated Mambo to add speed settings for tilt & vertical.  Needed for class.
* 2/4/2018: Unofficial updates to add ffmpeg support to the vision (will make an official release with examples soon)
* 12/09/2017: Version 1.2.  Mambo now gives estimated orientation using quaternions.  Bebop now streams vision, which is accessible via VLC or other video clients.  Coming soon: opencv hooks into the vision.  
* 12/02/2017: Version 1.1.  Fixed sensors with multiple values for Mambo and Bebop.
* 11/26/2017: Initial release, version 1.0.  Working wifi and BLE for Mambo, initial flight for Bebop.

## Programming and using your drones responsibly

It is your job to program and use your drones responsibly!  We are not responsible for any losses or damages of your drones or injuries.  Please fly safely and obey all laws.

## FAQ on common errors:

There are two common errors that I see when flying.  One requires the drone to reboot and one requires the computer controlling the drone to reboot.  

* Reboot the drone if you get a connection refused when you try to connect.

   
* Reboot your controlling computer if you get an error about the address or socket already being in use.

   ```
   OSError: [Errno 48] Address already in use
   ```
