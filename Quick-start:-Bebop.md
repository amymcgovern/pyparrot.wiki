## Using the pyparrot library on the bebop

To control the Bebop, you need to connect your controling device (laptop, computer, etc) to the wifi for the drone.  Look for the wifi network named Bebop_number where number varies for each drone.

## Quick start:  Demos for the Bebop

I have provided a set of [example](https://github.com/amymcgovern/pyparrot/tree/master/examples) scripts for both the Mambo and the Bebop.  


### [demoBebopTricks.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoBebopTricks.py)

```
python examples/demoBebopTricks.py
```

The bebop can flip just like the Mambo!  This does the exact same thing as the Mambo tricks demo: take off, flip in all 4 directions, land
   
### [demoBebopDirectFlight.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoBebopDirectFlight.py)

```
python examples/demoBebopDirectFlight.py
```

The bebop can also be directly controlled for roll, pitch, yaw, and vertical.  This program demonstrates the use of all 4 of  these directions.  Be sure to run this in a large enough space!

### [demoBebopIndoors.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoBebopIndoors.py)

```
python examples/demoBebopIndoors.py
```

A small indoor demo.  Still make sure you are running in a safe space!  Takes off, turns, and lands.
