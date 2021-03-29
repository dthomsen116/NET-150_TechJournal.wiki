# Lab 7-1: Tracing Routes

## Summary

In this lab, we observed the route that pings will take when traveling to different addresses in different geographical locations.

## Questions

> * Troubleshooting?

* Many of the issues I had were just typing errors and small typos. Nothing difficult to fix.

> * Important commands

* Tracert

This command follows the hops and different ISPs from the source IP to the destination IP. 

tracert *host address*



# Lab 9-1:Packet Tracer: Static Routing

## Summary

In this lab, we used packet tracer and learned how to set up static routes between networks so that they can communicate. 

## Troubleshooting 

* I had many issues trying to write my final command for R3. After much trial and error as well as asking others, I was able to solve it. 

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