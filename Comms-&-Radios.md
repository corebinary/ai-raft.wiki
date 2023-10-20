### RFD900x-US Data Radio..

I use this awesome gadget to talk to the ai-raft. It uses a serial UART over a 900Mhz packet radio. I'm currently operating at 57600 though the radio can accommodate much faster speeds. 57600 seems to be enough for my purposes right now. I think when I reach the edge of performance for this radio the slower serial speed could be advantageous. 

This radio gives you a little bit of GPIO control so I built a serial router and wrote a little code ([cerealX](https://github.com/corebinary/cerealX)) to do just that. This gives me remote control over the flight controller computer or control over the Jetson nano. The jetson nano serial port is configured to present a command console. A future feature would include talking to the Jetson Nano over the mavlink network via a Ground Station secondary computer. More on that coming soon..  

The RFD900x-US supposedly will talk over 40Km line of sight. My most ambitious plans to date for the ai-raft are crossing Lake Ontario and navigating the perimeter of the lake. I have a hill selected that should give me a good line-of-sight view of the ai-raft the whole time. The plan is to have an Antenna Tracker built and ready to go. Hopefully that helps too.

[RFD900 Data Sheet](https://github.com/corebinary/ai-raft/blob/main/RFD900%20DataSheet.pdf)

Serial Port (3.3v)
* Pin out: 7-RX, 9-TX, 16-GND
* Baud Rate: 57600



### RC Control
The primary control system uses RC 2.4Ghz to talk to the servos and ESCs via the PixHawk4 Flight Controller. I use the switches to select between modes. There is also a joystick that connects to the remote computer via Mission Planner. This can also control the servos and ESCs.

[Flysky FSi6](https://www.flysky-cn.com/fsi6)  
[Flysky Receiver 6CH](https://www.flysky-cn.com/ia6-canshu)  
[30A RC Brushless Motor Electric Speed Controller](https://www.amazon.ca/RC-Brushless-Electric-Controller-Bullet/dp/B071GRSFBD)

### WBC - WiFiBroadcast
I use [WifiBroadcast](https://github.com/rodizio1/EZ-WifiBroadcast) to transmit and receive a video feed and telemetry from the ai-raft. The system works well and is super easy to setup and use. 

### Cellular & 5G Data

Once I'm ready to tackle the long mission testing I plan to use a cellphone with a data plan to the ai-raft. This redundant should help in cases of radio interference and equipment problems. Will have more on this later..