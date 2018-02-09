## Using the pyparrot library on the Mambo

### wifi
If you are using the wifi (e.g. Mambo FPV), you need to connect your controling device (laptop, computer, etc) to the wifi for the drone.  Look for a wifi network named Mambo_number where number changes for each drone.  

### BLE
If you want to use BLE, you will first need to find the BLE address of your Mambo.  BLE permissions on linux require that this command run in sudo mode.  To this this, from the directory where you installed the pyparrot code, type:

```
sudo python findMambo.py
```

This will identify all BLE devices within hearing of the Pi.  The Mambo will be identified at the end.  Save the address and use it in your connection code (discussed below).  If findMambo does not report "FOUND A MAMBO!", then be sure your Mambo is turned on when you run the findMambo code and that your Pi (or other linux box) has its BLE interface turned on.

## Quick start:  Demos

I have provided a set of [example](https://github.com/amymcgovern/pyparrot/tree/master/examples) scripts for both the Mambo and the Bebop.  Note that you will need to edit the mambo scripts to either use your own BLE address or to ensure that use_wifi=True is set, so that it connects using wifi.  Note that you do not need to run any of the other code in sudo mode!  That was only for discovery.

I have provided four demo programs for the Mambo and two for the Bebop. 

* **Mambo**
   * [demoMamboTricks.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoMamboTricks.py) 

      ```
      python examples/demoMamboTricks.py
      ```
      demoMamboTricks.py will take off, demonstrate all 4 types of flips, and then land.
      
   * [demoMamboDirectFlight.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoMamboDirectFlight.py)

      ```
      python examples/demoMamboDirectFlight.py
      ```
      demoMamboDirectFlight.py will demonstrate directly controlling the roll, pitch, yaw, and vertical control.  Make sure you try this one in a large enough room!
      
   * [demoMamboClaw.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoMamboClaw.py)

      ```
      python examples/demoMamboClaw.py
      ```
      demoMamboClaw shows you how to control the claw.  In this demo program, the mambo takes off, opens and closes the claw, and lands again.  
      
   * [demoMamboGun.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoMamboGun.py)
   
      ```
      python examples/demoMamboGun.py
      ```
      demoMamboGun shows you how to control the gun.  In this demo program, the mambo takes off, fires the gun, and lands again.
   
