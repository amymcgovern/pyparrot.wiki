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

