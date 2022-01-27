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

![Db2-HADR-Pacemaker-Topology](https://user-images.githubusercontent.com/58230849/151387983-a2fd7412-926e-441b-b6a7-da9759fda97b.jpg)

 
## Environment

 All hosts are running SUSE 15 SP3 <br>
 HADR hosts are running: Db2 v11.5.7.0


## Configuration


 Let's see the outputs that show the configuration:

              db2cm -list


```
hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -list
      Cluster Status

Domain information:
Error: Could not get Pacemaker version. - 679
Domain name               = HadrPaceDomain
Pacemaker version         =
Corosync version          = 3.0.4
Current domain leader     = hostHADR2
Number of nodes           = 2
Number of resources       = 6

Node information:
Name name           State
----------------    --------
hostHADR1           Online
hostHADR2           Online

Resource Information:

Resource Name             = db2_db2inst1_db2inst1_HADRPACE
  Resource Type                 = HADR
    DB Name                     = HADRPACE
    Managed                     = true
    HADR Primary Instance       = db2inst1
    HADR Primary Node           = hostHADR2
    HADR Primary State          = Online
    HADR Standby Instance       = db2inst1
    HADR Standby Node           = hostHADR1
    HADR Standby State          = Online

Resource Name             = db2_hostHADR1_db2inst1_0
  State                         = Online
  Managed                       = true
  Resource Type                 = Instance
    Node                        = hostHADR1
    Instance Name               = db2inst1

Resource Name             = db2_hostHADR1_eth0
  State                         = Online
  Managed                       = true
  Resource Type                 = Network Interface
    Node                        = hostHADR1
    Interface Name              = eth0

Resource Name             = db2_hostHADR2_db2inst1_0
  State                         = Online
  Managed                       = true
  Resource Type                 = Instance
    Node                        = hostHADR2
    Instance Name               = db2inst1

Resource Name             = db2_hostHADR2_eth0
  State                         = Online
  Managed                       = true
  Resource Type                 = Network Interface
    Node                        = hostHADR2
    Interface Name              = eth0

Fencing Information:
  Not configured
Quorum Information:
  Qdevice

Qdevice information
-------------------
Model:                  Net
Node ID:                1
Configured node list:
    0   Node ID = 1
    1   Node ID = 2
Membership node list:   1, 2

Qdevice-net information
----------------------
Cluster name:           HadrPaceDomain
QNetd host:             qDeviceHost:5403
Algorithm:              LMS
Tie-breaker:            Node with lowest node ID
State:                  Connected
```


                     crm status


```
hostHADR2:~ # crm status
Cluster Summary:
  * Stack: corosync
  * Current DC: hostHADR2 (version 2.0.5+20201202.ba59be712-2.30.db2pcmk-2.0.5+20201202.ba59be712) - partition with quorum
  * Last updated: Fri Jan 21 10:44:39 2022
  * Last change:  Fri Jan 21 10:26:13 2022 by db2inst1 via crm_resource on hostHADR2
  * 2 nodes configured
  * 6 resource instances configured

Node List:
  * Online: [ hostHADR1 hostHADR2 ]

Full List of Resources:
  * db2_hostHADR1_eth0  (ocf::heartbeat:db2ethmon):      Started hostHADR1
  * db2_hostHADR2_eth0  (ocf::heartbeat:db2ethmon):      Started hostHADR2
  * db2_hostHADR1_db2inst1_0    (ocf::heartbeat:db2inst):        Started hostHADR1
  * db2_hostHADR2_db2inst1_0    (ocf::heartbeat:db2inst):        Started hostHADR2
  * Clone Set: db2_db2inst1_db2inst1_HADRPACE-clone [db2_db2inst1_db2inst1_HADRPACE] (promotable):
    * Masters: [ hostHADR2 ]
    * Slaves: [ hostHADR1 ]
```

                 corosync-qdevice-tool -s


```
hostHADR1:~ # corosync-qdevice-tool -s
Qdevice information
-------------------
Model:                  Net
Node ID:                1
Configured node list:
    0   Node ID = 1
    1   Node ID = 2
Membership node list:   1, 2

Qdevice-net information
----------------------
Cluster name:           HadrPaceDomain
QNetd host:             qDeviceHost:5403
Algorithm:              LMS
Tie-breaker:            Node with lowest node ID
State:                  Connected
```


          corosync-qnetd-tool -l  //from qDeviceHost machine

```
qDeviceHost:~ # corosync-qnetd-tool -l
Cluster "HadrPaceDomain":
    Algorithm:          LMS
    Tie-breaker:        Node with lowest node ID
    Node ID 1:
        Client address:         ::ffff:192.168.145.134:55276
        Configured node list:   1, 2
        Membership node list:   1, 2
        Vote:                   ACK (ACK)
    Node ID 2:
        Client address:         ::ffff:192.168.145.136:39638
        Configured node list:   1, 2
        Membership node list:   1, 2
        Vote:                   ACK (ACK)
```


                 db2pd -hadr -d hadrdb


```
db2inst1@hostHADR2:~> db2pd -hadr -d hadrdb

Database HADRDB not activated on database member 0 or this database name cannot be found in the local database directory.

Option -hadr requires -db <database> or -alldbs option and active database.
db2inst1@hostHADR2:~> db2 list db direcotry
SQL0104N  An unexpected token "direcotry" was found following "DB".  Expected
tokens may include:  "DIRECTORY".  SQLSTATE=42601
db2inst1@hostHADR2:~> db2 list db directory

 System Database Directory

 Number of entries in the directory = 1

Database 1 entry:

 Database alias                       = HADRPACE
 Database name                        = HADRPACE
 Local database directory             = /home/db2inst1
 Database release level               = 15.00
 Comment                              =
 Directory entry type                 = Indirect
 Catalog database partition number    = 0
 Alternate server hostname            = 192.168.145.134
 Alternate server port number         = 25010

db2inst1@hostHADR2:~> db2pd -hadr -d hadrpace

Database Member 0 -- Database HADRPACE -- Active -- Up 1 days 19:40:44 -- Date 2022-01-21-11.13.46.829912

                            HADR_ROLE = PRIMARY
                          REPLAY_TYPE = PHYSICAL
                        HADR_SYNCMODE = NEARSYNC
                           STANDBY_ID = 1
                        LOG_STREAM_ID = 0
                           HADR_STATE = PEER
                           HADR_FLAGS = TCP_PROTOCOL
                  PRIMARY_MEMBER_HOST = 192.168.145.136
                     PRIMARY_INSTANCE = db2inst1
                       PRIMARY_MEMBER = 0
                  STANDBY_MEMBER_HOST = 192.168.145.134
                     STANDBY_INSTANCE = db2inst1
                       STANDBY_MEMBER = 0
                  HADR_CONNECT_STATUS = CONNECTED
             HADR_CONNECT_STATUS_TIME = 01/21/2022 11:09:38.515655 (1642774178)
          HEARTBEAT_INTERVAL(seconds) = 1
                     HEARTBEAT_MISSED = 0
                   HEARTBEAT_EXPECTED = 7427
                HADR_TIMEOUT(seconds) = 3
        TIME_SINCE_LAST_RECV(seconds) = 0
             PEER_WAIT_LIMIT(seconds) = 0
           LOG_HADR_WAIT_CUR(seconds) = 0.000
    LOG_HADR_WAIT_RECENT_AVG(seconds) = 0.307444
   LOG_HADR_WAIT_ACCUMULATED(seconds) = 8.608
                  LOG_HADR_WAIT_COUNT = 28
SOCK_SEND_BUF_REQUESTED,ACTUAL(bytes) = 0, 87040
SOCK_RECV_BUF_REQUESTED,ACTUAL(bytes) = 0, 131072
            PRIMARY_LOG_FILE,PAGE,POS = S0000007.LOG, 386, 75628632
            STANDBY_LOG_FILE,PAGE,POS = S0000007.LOG, 386, 75628632
                  HADR_LOG_GAP(bytes) = 0
     STANDBY_REPLAY_LOG_FILE,PAGE,POS = S0000007.LOG, 386, 75628632
       STANDBY_RECV_REPLAY_GAP(bytes) = 0
                     PRIMARY_LOG_TIME = 01/21/2022 10:55:49.000000 (1642773349)
                     STANDBY_LOG_TIME = 01/21/2022 10:55:49.000000 (1642773349)
              STANDBY_REPLAY_LOG_TIME = 01/21/2022 10:55:49.000000 (1642773349)
         STANDBY_RECV_BUF_SIZE(pages) = 3646
             STANDBY_RECV_BUF_PERCENT = 0
           STANDBY_SPOOL_LIMIT(pages) = 25600
                STANDBY_SPOOL_PERCENT = 0
                   STANDBY_ERROR_TIME = NULL
                 PEER_WINDOW(seconds) = 120
                      PEER_WINDOW_END = 01/21/2022 11:15:46.000000 (1642774546)
             READS_ON_STANDBY_ENABLED = N
              HADR_LAST_TAKEOVER_TIME = 01/10/2022 18:43:54.000000 (1641851034)
```


 
# Test Scopes

 Both tests are related to make hostHADR2 unavailable somehow.


 As we see it in the topology:


  - hostHADR1 has the **Standby Database** and the **lowest Pacemaker ID** (ID 1).
  - hostHADR2 has the **Primary Database** and the **highest Pacemaker ID** (ID 2).

 
 Remember about the brief above?

"
_Quorum device will pick the node with the lowest node id to survive in case of network or host failure._
"

 Also, the expected behavior is:

![Db2-HADR-Pacemaker-Behavior](https://user-images.githubusercontent.com/58230849/151394029-71ced0b7-9060-4f11-a1e0-d1f412003457.jpg)


## Test Scope 1

  - Turn off hostHADR2 machine


<br>

## Test Scope 2

 - Turn off hostHADR2 network
   

Testing Scope 1


