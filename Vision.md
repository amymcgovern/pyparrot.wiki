The vision system uses a common interface for the Mambo and the Bebop.  There are two approaches to the vision. The first relies on ffmpeg and the second on libVLC.  Both approaches assume opencv is also installed.  Note, the reason we do not simply rely on opencv directly is that there is a known existing bug in opencv with RTSP streams that makes them unreliable.  Hence, we bypass that approach with two other approaches.

# ffmpeg approach

The ffmpeg approach can be found in [DroneVision.py](https://github.com/amymcgovern/pyparrot/blob/master/pyparrot/DroneVision.py).  Running this code requires both the ffmpeg software and the opencv package.

Because the connection from opencv directly to the vision streams (RTSP for Mambo and RTP for Bebop) was not reliable, we chose to directly interface with ffmpeg and then use opencv on the output from ffmpeg.  ffmpeg is able to directly decode the streams and re-encode them as pngs.  Right now, each frame is saved to disk. This does introduce a delay of around 0.5-0.75 seconds in our testing.  

There are two demo programs for this vision approach, one for Mambo and one for Bebop.  Both show how you can create a user callback function and process the images further using opencv or other packages.  This function will be called as soon as each new frame is available.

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