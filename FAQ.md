# FAQ on common errors:

## Help!  My drone does takeoff and landing but nothing else

Likely you have the remote controller on and attached!  For some reason, if the remote is on, it will allow the python code to takeoff & land but no other commands will work.  Turn off the remote and your code should work fine!

## Help, I'm getting errors connecting to the drone

There are two common errors that I see when flying.  One requires the drone to reboot and one requires the computer controlling the drone to reboot.  

* If you fail to connect to the drone, you will see an error message like this:
```
connection failed: did you remember to connect your machine to the Drone's wifi network? 
```

The most likely cause is that you forgot to connect to the drone's wifi.  If you tried to connect, sometimes that connection fails.  Try again or let the connection sit for a minute and try your program again.

* If you are on the wifi but you get connection refused errors, reboot the drone.

* Reboot your controlling computer if you get an error about the address or socket already being in use.  This is due to the program crashing before it releases the socket.

```
OSError: [Errno 48] Address already in use
```