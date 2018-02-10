## Mambo commands

Each of the commands available to control the mambo is listed below with its documentation.  The code is also well documented.  All of the functions preceeded with an underscore are intended to be internal functions are not listed below.

* ```Mambo(address, use_wifi=True/False)``` create a mambo object with the specific harware address (found using findMambo).  The use_wifi argument defaults to False (which means BLE is the default).  Set to True to use wifi.  You can only use wifi if you have a FPV camera installed on your Mambo!
* ```connect(num_retries)``` connect to the Mambo either using BLE services and characteristics or wifi (specified when you created the Mambo object).  This can take several seconds to ensure the connection is working.  You can specify a maximum number of re-tries.  Returns true if the connection suceeded or False otherwise.  
* ```disconnect()``` disconnect from the BLE connection
* ```takeoff()``` Sends a single takeoff command to the mambo.  This is not the recommended method.
* ```safe_takeoff(timeout)``` This is the recommended method for takeoff.  It sends a command and then checks the sensors (via flying state) to ensure the mambo is actually taking off.  Then it waits until the mambo is flying or hovering to return.  It will timeout and return if the time exceeds timeout seconds.
* ```land()``` Sends a single land command to the mambo.  This is not the recommended method.
* ```safe_land(timeout)``` This is the recommended method to land the mambo.  Sends commands until the mambo has actually reached the landed state. It will timeout and return if the time exceeds timeout seconds.
* ```hover()``` Puts the mambo into hover mode.  This is the default mode if it is not receiving commands.
* ```flip(direction)``` Sends the flip command to the mambo. Valid directions to flip are: front, back, right, left.
* ```turn_degrees()``` Turns the mambo in place the specified number of degrees.  The range is -180 to 180.  This can be accomplished in direct_fly() as well but this one uses the internal mambo sensors (which are not sent out right now) so it is more accurate.
* ```smart_sleep()``` This sleeps the number of seconds but wakes for all BLE or wifi notifications.  This comamnd is VERY important.  **NEVER** use regular time.sleep() as your BLE will disconnect regularly!  Use smart_sleep instead!
* ```turn_on_auto_takeoff()``` This puts the mambo in throw mode.  When it is in throw mode, the eyes will blink.
* ```take_picture()``` The mambo will take a picture with the downward facing camera.  It is stored internally on the mambo and you can download them using a mobile interface.  As soon as I figure out the protocol for downloading the photos, I will add it to the python interface.
* ```ask_for_state_update()``` This sends a request to the mambo to send back ALL states (this includes the claw and gun states).  Only the battery and flying state are currently sent automatically.  This command will return immediately but you should wait a few seconds before using the new state information as it has to be updated.
* ```fly_direct(roll, pitch, yaw, vertical_movement, duration)``` Fly the mambo directly using the specified roll, pitch, yaw, and vertical movements.  The commands are repeated for duration seconds.  Note there are currently no sensors reported back to the user to ensure that these are working but hopefully that is addressed in a future firmware upgrade.  Each value ranges from -100 to 100.  
* ```open_claw()``` Open the claw.  Note that the claw should be attached for this to work.  The id is obtained from a prior ```ask_for_state_update()``` call.  Note that you cannot use the claw with the FPV camera attached.
* ```close_claw()``` Close the claw. Note that the claw should be attached for this to work.  The id is obtained from a prior ```ask_for_state_update()``` call.  Note that you cannot use the claw with the FPV camera attached.
* ```fire_gun()``` Fires the gun.  Note that the gun should be attached for this to work.  The id is obtained from a prior ```ask_for_state_update()``` call.  Note that you cannot use the claw with the FPV camera attached.
* ```set_max_tilt(degrees)``` Set the maximum tilt in degrees.  Be careful as this makes your drone go faster!
* ```set_max_vertical_speed(speed)``` Set the maximum vertical speed in m/s.  Be careful as this makes your drone go up/down faster!

## Mambo sensors:

All of the sensor data that is passed back to the program is saved.  Note that Parrot sends back more information via wifi than via BLE, due to the limited BLE bandwidth.  The sensors are saved in Mambo.sensors.  This is an instance of a MamboSensors class, which can be seen at the top of the Mambo.py file.  

The easiest way to interact with the sensors is to call:

* ```mambo.set_user_sensor_callback(function, args)```. This sets a user callback function with optional arguments that is called each time a sensor is updated. 

The sensors are:

* battery (defaults to 100 and stays at that level until a real reading is received from the drone)  
* flying_state: This is updated as frequently as the drone sends it out and can be one of "landed", "takingoff", "hovering", "flying", "landing", "emergency", "rolling", "init".  These are the values as specified in [minidrone.xml](https://github.com/amymcgovern/pyparrot/blob/master/commandsandsensors/minidrone.xml)
* gun_id: defaults to 0 (as far as I can tell, it is only ever 0 when it comes from the drone anyway)
* gun_state: "READY" or "BUSY" as sent by the drone, if a gun is attached. Defaults to None.
* claw_id: defaults to 0 
* claw_state: "OPENING", "OPENED", "CLOSING", "CLOSED" as sent by the drone, if a claw is attached.  Defaults to None.
* speed_x, speed_y, speed_z, speed_ts: the speed in x (forward > 0), y (right > 0), and z (down > 0).  The ts is the timestamp that the speed was valid. 
* altitude, altitude_ts: wifi only, altitude in meters.  Zero is where you took off.  The ts is the timestamp where the altitude was valid.
* quaternion_w, quaternion_x, quaternion_y, quaternion_z, quaternion_ts: wifi only.  Quaternion as estimated from takeoff (which is set to 0). Ranges from -1 to 1. ts is the timestamp where this was valid.
* ```get_estimated_z_orientation()```: returns the estimated orientation using the unit quaternions.  Note that 0 is the direction the drone is facing when you boot it up
* sensors_dict: all other sensors are saved by name in a dictionary.  The names come from the [minidrone.xml](https://github.com/amymcgovern/pyparrot/blob/master/commandsandsensors/minidrone.xml) and [common.xml](https://github.com/amymcgovern/pyparrot/blob/master/commandsandsensors/common.xml). 
