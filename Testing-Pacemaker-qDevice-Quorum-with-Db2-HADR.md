# Introduction

 In this article I will show the tests I did with Db2 HADR and Pacemaker using qDevice Quorum in the following scenarios:


1- Turning off one of specific machines of the HADR cluster

2- Turning off the network of one of specific machines of the HADR cluster


 To configure the qDevice Quorum topology and/or the Two-Node Quorum topology you can reference to my article here:

Automating Db2 HADR with Pacemaker<br>
https://github.com/fsmegale/Db2-luw/wiki/Automating-Db2-HADR-with-Pacemaker


 The test with Two-Node Quorum is described in the link above as well.
 

To know more about Quorum in Pacemaker, check the following documentation:

Quorum devices support on Pacemaker<br>
https://www.ibm.com/docs/en/db2/11.5?topic=component-quorum-devices-support-pacemaker


# Brief about Pacemaker with Db2 HADR

 
 In the Db2 HADR automated by Pacemaker, the HADR nodes will receive and ID.

 Quorum device will pick the node with the lowest node id to survive in case of network or host failure.


# Test Environment Topology

![Db2-HADR-Pacemaker-Topology](https://user-images.githubusercontent.com/58230849/151382082-abf2e6cb-dd1d-448d-9f9c-e8201064a760.jpg)

 
Environment

 All hosts are running SUSE 15 SP3
 HADR hosts are running: Db2 v11.5.7.0


Test Scopes

 