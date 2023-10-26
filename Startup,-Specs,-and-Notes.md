### Mavproxy 
From the /MAVproxy folder: sudo python3 mavproxy.py --master==/dev/ttyTHS1 --baudrate 57600 --out 10.0.0.101:14550

I did this to save my sanity from the endless permissions issues I ran into. Most likely from some installation misstep I made but who knows.

### RDL900
Changed the baud rate from 57600 to 115200. The Jetson nano /dev/ttySO always defaults to 115200 and I cant find a way to make any changes persistent.

sudo stty -F /dev/ttyS0 57600

### Future

[Raspberry PI - UARTS](https://raspberrypi.stackexchange.com/questions/104464/where-are-the-uarts-on-the-raspberry-pi-4)

RPi4
UART GPIO
* 0-    14/15
* 1-    14/15
* 2-    0/1
* 3-    4/5
* 4-    8/9
* 5-    12/13

### VirtualBox
If the windows serial port is COM 3 then the linux port is /dev/ttyS0.
![Virtualbox config](https://github.com/corebinary/ai-raft/blob/main/Virtualbox-serial-linux.jpg)

### ROS
Ubuntu 20.04 

### RPi Networking
Static IP address config: dhcpcd.conf
Uncomment static config at bottom of file 