3 RRduino nodes (one UNO, one MEGA and one LEONARDO) connected on a RS485 bus (half-duplex at 38400 bauds), the link to the computer is done via another Leonardo setup as a BUS to RS485 interface.

![Hardware setup](https://github.com/manu-fwi/openlcb-gateway/blob/master/pictures/setup3-RRduino.jpg)
The small perf boards are the RS485 half duplex interfaces.

![Setup](https://github.com/manu-fwi/openlcb-gateway/blob/master/pictures/PanelPro-Events.png)
You can see Event monitor of the PanelPro on the upper right: I pushed/released twice the push-button, that generated twice a couple of events from the UNO (ID ....8C.52), these events are both linked to output sensors (one on the MEGA, one on the LEONARDO), setting the corresponding outputs (one HIGH one LOW, so the LEDs are always in different states).

On the left hand side you have the CDI config window, this one corresponds to the LEONARDO (bus address is 3).

**This setup also works even without JMRI as the gateway propagates events/messages to all nodes.**

You can also watch the small video showing the way the leds are switching ON/OFF depending on the pushbutton state:[video](https://github.com/manu-fwi/openlcb-gateway/blob/master/pictures/3RRduino-rs485.mp4)