A quick note on how it works.
You need two programs running (on linux for now, but someone can adapt it easily probably for windows):
openlcb-gateway.py: this is the main server which is listening on two ports: 50000 on which jmri must connect (OpenLCB / CAN via gridconnect Network interface / IP = 127.0.0.1 (for now it is easier) / port 50000 / protocol OpenLCB)
cmri_net_serial.py : this helper program communicates with your cmri node(s) via ttyUSB0; it will connect to the main server via port 50001 on 127.0.0.1 (localhost) but you dont have to worry about it.
In order to have test node you have to create a file: cmri_net_bus_db.cfg using a JSON format, see below (example is very minimal, it will enable you to modify the bare bone node using CDI):
[{"fullID": 2203631397546, "cmri_node_add": 1, "IO_config": 2}]

This creates a node with full ID 0x20112AAAAAA (in dec : 2203631397546), with cmri node address set to 1 (you can modify that). The alias ID will be 0xAAA (no negotitation for now).

When you see that cmri_net_serial.py has connected to openlcb-gateway you can launch JMRI; you should see the node using CDI editor inside JMRI.
The cmri node will be polled every 2 seconds and you should see the corresponding events being generated if an input has changed.
You can also send an event corresponding to an output to make it change accordingly.
Remember this is still alpha stage ;-)
