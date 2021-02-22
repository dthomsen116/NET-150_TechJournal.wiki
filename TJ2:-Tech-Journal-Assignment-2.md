# Lab 3-1: ARP Obesrvation

## Summary

In this lab, we observed how arp packets are sent around the network and how they are traced using wireshark.

## Questions

> * How to open an Admin Command Prompt:

* Search "cmd" in the windows search bar

* Right-Click Command Prompt and click "Run as Administrator"

> * How to clear the ARP cache:

* Enter the admin Command Prompt and type "netsh interface ip delete arpcache"

> * How you can filter a packet capture in Wireshark to view just ARP packets:

* After clearing the ARP cache, in Wireshark, type "arp" in the filter bar.


# Lab 3-2:Observing ARP In Packet Tracer

## Summary

In this lab, we learned more about setting up a switch system as well as figuring out how to look at the MAC Address tables and Pings across computers.

## Questions

> * How do you assign IP addresses and subnet masks to PCs in Packet Tracer?

* First set up a PC then click on it to bring up the menu

* Go to the Config tab

* Click on "FastEthernet0" and type in an IPv4 and Subnet Mask

> * How do you enter admin mode on the CLI in Packet Tracer?

* Click on the switch and go back into the settings of the switch

* Select CLI and enter the prompt

* type "enable" and it will be put into admin mode.

> * How can you view the MAC address table from the CLI in Packet Tracer?

* After the switch is put into admin mode, type "show mac-address-table"

# Lab 4-1: Simple Routing Lab

## Summary

In this lab, we had to set up a network and observe an ARP request in real-time and follow it through the network.

## Questions

> * How do you set the gateway address on a workstation in Packet Tracer?

* Click on a PC and go into the settings

* Go to the Config tab and click "Settings"

* Type in a gateway address

> * How do you set the IP and subnet mask on different interfaces of a multilayer switch?

* Click on the Switch and enter the settings

* Go to the config tab

* Click on each FE you want to edit and type in an IP and a Subnet Mask

> * How do you enter simulation mode in Packet Tracer?

* Click the simulation button on the bottom right of the window

> * How do you set which types of packets you want to see in Simulation Mode?

* Enter the simulation mode

* Click on Edit Filters

* Check off the ones that are supposed to be observed
