# Lab 10-1: Packet Tracer RIP

## Summary

In this lab, learned and put to use the RIP routing in order to configure a network.

> * Troubleshooting?

* I did not have many issues with this lab as it was laid out very well and was able to solve the minor issues I had with relative ease.

> * Important commands

* network

this command while in the routing config mode allows the pcs to be connected to the network and in a much faster way than static routing. 

network *host address*

## Questions

> * How do you enable RIPv2 on a router?

First go to the config mode on a packet tracer pc then type "router rip" then type "version 2"

> * What networks should a RIP-enabled router advertise?

They advertise the next hop in the path.

> * What command do you use to advertise a network?

The network command mentioned above

> * How do you view the PDU details of a packet in Simulation Mode?

On the lower left of the screen, there is a "simulation mode" and from there you have to edit the event list filters to the RIP only. Then clock on the infobox after seeing these events and click Inbound PDU details. 


# Lab 10-2 Rip Routing - Packet Tracer 2

## Summary

In this lab, we had to set up a whole network using rip routing learned in the last lab.

## Troubleshooting 

* I had many issues with this lab

* The table was no problem, however, I had many issues with putting all these addresses in the right spot and getting the whole network to work

* After much trial and error, I had not been able to get it working and accidentally deleted all the work I had completed on it. 

* This had lead to a break which ended up being a vacation from RIP routing and eventually I will return to finish it.

## Questions

> * How do you view the routes in a router's routing table?

From the CLI in enable mode type "show ip route" 

# Lab 11-1: VLANs in Packet Tracer Part 1

## Summary

In this lab, we had to set up three VLANS that were able to communicate but not through other VLANS

## Troubleshooting

* I did not have any issues with this lab

## Questions

> * How do you create a VLAN on a switch?

Click on the switch and enter the VLAN Database and enter the VLANs that are wanted. 

> * How do you configure an access port on a switch?

Entering the switch settings for each FE interface and choosing which VLAN the port should connect to.

> * How do you configure a trunk port on a switch?

You enter the settings and change the box that says "access" and change it to say "trunk" and select all the VLANs that are wanted.

# Lab 11-2: VLANs in Packet Tracer Part 1

## Summary

In this lab, we had to use the VLANs set up in the last lab and allow them to communicate with each other.

## Troubleshooting

* I did not have any issues with this lab

## Questions

> * What is required for devices on different VLANs to ping each other?

* the interface for the specific ports has to be changed in order to allow intercommunication.