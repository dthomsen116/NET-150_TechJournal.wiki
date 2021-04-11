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

* How do you enable RIPv2 on a router?

First go to the config mode on a packet tracer pc then type "router rip" then type "version 2"

* What networks should a RIP-enabled router advertise?



* What command do you use to advertise a network?

The network command mentioned above

* How do you view the PDU details of a packet in Simulation Mode?

On the lower left of the screen there is a "simulation mode" and from there you have to edit the event list filters to the RIP only. Then clock on the info box after seeing these events and click Inbound PDU details. 


# Lab 10-2 Rip Routing - Packet Tracer 2

## Summary

In this lab, we had to set up a whole network using rip routing learned in the last lab.

## Troubleshooting 

* I had many issues with this lab

** The 

## Questions

> * How do you enter config mode from the command line interface?

* Once in that command line interface, first type enable

* The > should have changed to a #

* then type config terminal

> * How do you enter a static route through the CLI?

* The command is ip route "192.168.30.0 255.255.255.0 10.10.10.1"

* The first address is the LANs Network

* The second address is the LANs Subnet mask

* The third address is the routers address

> * Important commands

* IP route

This is how the user connects multiple networks by using static routes.

ip route "192.168.30.0 255.255.255.0 10.10.10.1"

# Lab 9-2: Simple Routing Lab

## Summary

In this lab, we had to set up two networks and connect them using static routes

## Troubleshooting

* I did not have many issues because of all the troubleshooting I did in the previous lab

* Many of my problems were solved through simple trial and error

## Questions

> * When a router receives a packet, what steps does it go through to decide where to send the packet to next?

* First it looks at the destination address to look where the packet is trying to go

* If the router knows where that is it will forward it that way, however, if it does not, it will send it to the gateway and repeat the process.

* Eventually it will find where it needs to go after it is sent all over.