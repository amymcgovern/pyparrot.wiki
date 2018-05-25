The vision system uses a common interface for the Mambo and the Bebop.  There are two approaches to the vision.  The first is in [DroneVision.py](https://github.com/amymcgovern/pyparrot/blob/master/DroneVision.py).  Running the vision code requires both the ffmpeg software and the opencv package.

Because the connection from opencv directly to the vision streams (RTSP for Mambo and RTP for Bebop) was not reliable, we chose to directly interface with ffmpeg and then use opencv on the output from ffmpeg.  ffmpeg is able to directly decode the streams and re-encode them as pngs.  Right now, each frame is saved to disk. This does introduce a delay of around 0.5-0.75 seconds in our testing.  We aim to improve this delay in future releases.

There are two demo programs for vision, one for Mambo and one for Bebop.  Both show how you can create a user callback function and process the images further using opencv or other packages.  This function will be called as soon as each new frame is available.

* [examples/demoBebopVision.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoBebopVision.py) 

demoBebopVision shows the vision on the bebop.  It does not actually fly the bebop around.  Instead, it starts the camera and then sleeps for 30 seconds for the user to move around or move the drone around.  This is intended as a safe demo for indoors.

* [examples/demoMamboVision.py](https://github.com/amymcgovern/pyparrot/blob/master/examples/demoMamboVision.py) 

demoMamboVision shows the vision on the Mambo.  To test with the mambo flying, change the line:
```
testFlying = False
```
to
```
testFlying = True
```
As with the Bebop, the Mambo's default mode is to demo vision without flying.  Changing that flag will execute a simple program of taking off, flipping, and landing while processing vision.