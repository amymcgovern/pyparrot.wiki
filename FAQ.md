## FAQ on common errors:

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