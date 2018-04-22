Just to show you how it works for now, here is a (very bad) short clip with 5 windows:
on top the PanelPro window;
on the right, top to bottom, the output from the gateway server (there you can see the openlcb messages received and sent by the gateway and the communication with the cmri_net_bus program which handles the communication with an arduino faking a cpnode (same protocol but sends debugging output)
on the left hand side, JMRI' openlcb monitor and below the arduino output monitor (its a mega so it can use 2 serial ports).
The video shows how the gateway is polling the arduino (cpnode) and you can see the events being generated and sent to PanelPro.
https://drive.google.com/file/d/1YfDd4KIbOLHTSycDGD7mybfqVa5TuTOI/view?usp=sharing


Second video, same windows plus you can see the CDI being uploaded and displayed from the gateway. Next I forge an event with PanelPro and send it and you can see (at the end of the vid) the arduino receiving a transmit message; indeed the event I forged controls one of the outputs of the cpnode:
https://drive.google.com/file/d/1jeFvnqovZE7tZcV4uO2IY2SoKT3sM4XD/view?usp=sharing

videos are not steady and poor quality (taken with a smartphone), Im no youtuber.