A quick note on how it works.
You need two programs running (on linux for now, but someone can adapt it easily probably for windows):

openlcb-gateway.py: this is the main server which is listening on two ports: by default 50000 on which JMRI must connect (OpenLCB / CAN via gridconnect Network interface / IP / port 50000 / protocol OpenLCB)

cmri_net_serial.py : this helper program communicates with your CMRI node(s) via ttyUSB0; it will connect to the main server via port 50001 (or the port you setup for the gateway+1) but you don't have to worry about it.

These two programs have JSON formatted config files:

### openlcb_gateway.cfg
Contains a dict (JSON formatted) here is an example:

`{"server_ip":"192.168.0.1","server_base_port":50000}`

If it does not find it, it will set "reasonable defaults": server IP/port is 127.0.0.1:50000

### cmri_net_serial.cfg
Contains a json formatted dict, an example follows:


    {
    "serial_port":"/dev/ttyUSB0",
    "serial_speed":9600,
    "openlcb_gateway_ip":"127.0.0.1",
    "openlcb_gateway_port":50001,
    "nodes_ID_list":[2203631397546]
    }

The first 4 entries are self-explanatory, the "nodes_ID_list" lists all nodes (full ID) managed by this client (its a number in base 10).

Moreover, you need a third file which contains the nodes "DB": it describes all nodes (in JSON format also). It can be empty, any nodes started by cmri_net_serial will just be set up very basically (eg: all events will be 0.0.0.0.0.0.0.0) you need to use CDI config to set things correctly (and this will be automatically saved every 10s).

The file is cmri_net_bus_db.cfg using a JSON format, see below a very minimal example for a SUSIC node type "N" (24 bits) and 2 Inputs cards and one Outputs card:

    [{"fullID": 2203631397546,
      "cmri_node_add": 1,
      "version": 1,
      "name": "SUSIC-test-1",
      "description": "SUSIC test for olcbgw",
      "type": "N",
      "cards_sets": ["IO", "I"]}
    ]

So create the files, launch both programs when they are connected you can launch JMRI; you should see the nodes using CDI editor inside JMRI.

The CMRI node will be polled every 2 seconds and you should see the corresponding events being generated if an input has changed.

You can also send an event corresponding to an output to make it change accordingly.
Remember this is still alpha stage ;-)
