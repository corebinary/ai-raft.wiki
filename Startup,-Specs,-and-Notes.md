### Mavproxy 
From the /MAVproxy folder: sudo python3 mavproxy.py --master==/dev/ttyTHS1 --baudrate 57600 --out 10.0.0.101:14550

I did this to save my sanity from the endless permissions issues I ran into. Most likely from some installation misstep I made but who knows.

### RDL900
Changed the baud rate from 57600 to 115200. The Jetson nano /dev/ttySO always defaults to 115200 and I cant find a way to make any changes persistent.

sudo stty -F /dev/ttyS0 57600

### Future

[Raspberry PI - UARTS](https://raspberrypi.stackexchange.com/questions/104464/where-are-the-uarts-on-the-raspberry-pi-4)