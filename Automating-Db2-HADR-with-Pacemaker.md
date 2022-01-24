
# Introduction

 
This is a Test Case I did to implement Pacemaker with Db2 HADR. So this (as all the content in my Git) is not IBM official.

Pacemaker can now be used to automate Db2 HADR takeover instead of using TSA (Tivoli System Automation).

The documentation says:

"
Important: Starting from version 11.5.6, the Pacemaker cluster manager for automated fail-over to HADR standby databases is packaged and installed with Db2. In version 11.5.5, Pacemaker is included and available for production environments. In version 11.5.4, Pacemaker is included as a technical preview, and should be restricted to development, test, and proof-of-concept environments.
"
https://www.ibm.com/docs/en/db2/11.5?topic=pacemaker-configuring-clustered-environment-using-db2cm-utility


# System Requirements and References


Prerequisites for an integrated solution using Pacemaker
https://www.ibm.com/docs/en/db2/11.5?topic=pacemaker-prerequisites-integrated-solution-using

Configuring a clustered environment using the Db2 cluster manager (db2cm) utility
https://www.ibm.com/docs/en/db2/11.5?topic=pacemaker-configuring-clustered-environment-using-db2cm-utility

Integrated solution using Pacemaker
https://www.ibm.com/docs/en/db2/11.5?topic=feature-integrated-solution-using-pacemaker

Quorum devices support on Pacemaker
https://www.ibm.com/docs/en/db2/11.5?topic=component-quorum-devices-support-pacemaker



# Environment used for the Test Case

- 3 Virtual Machines
- All Machines with SUSE Linux v15 SP3
- 2 of those Machines with Db2 v11.5.7.0 and HADR already configured and working


Hostnames and IPs:

hostHADR1    - 192.168.145.134
hostHADR2    - 192.168.145.136
qDevicehost  - 192.168.145.137

Database Name: hadrpace

Instance name: db2inst1

Database HADR ports (40001 and 40002)


# Agenda


 First I will configure Pacemaker with Two-Node Quorum.

 Next, I will add a third node to configure the qDevice Quorum.

 To know more about Quorum in Pacemaker, check the following documentation:

Quorum devices support on Pacemaker
https://www.ibm.com/docs/en/db2/11.5?topic=component-quorum-devices-support-pacemaker

 
 But I can highlight what the documentation above says:

"
Based on the advantages and disadvantages shown, the QDevice quorum is the recommended quorum mechanism for Db2.
"


PS.:

 As I see it, the way to configure qDevice Quorum is to first configure Two-Node Quorum and then add the third node to be que qDevice Quorum.


# Preparing System Requirments


 According to the System Requirements, the Db2 Fault Monitor must be turned off.

 
## Checking if Db2 Fault Monitor is running

 From both HADR machines, check:

`localhost:/home/db2inst1/sqllib/bin # ps -ef | grep db2fmcd`
`root      50365      1  0 06:11 ?        00:01:04 /opt/ibm/db2/V11.5/bin/db2fmcd`
`root     128467 126831  0 14:43 pts/1    00:00:00 grep --color=auto db2fmcd`


## Stopping Db2 Fault Monitor

 From both HADR machines, stop Fault Monitor if it is running:


localhost:/home/db2inst1/sqllib/bin # ./db2fmcu -d


## Confirming the nodes IP


`localhost:/home/db2inst1/sqllib/bin # ip r`
`default via 192.168.145.2 dev eth0 proto dhcp`
`192.168.145.0/24 dev eth0 proto kernel scope link src 192.168.145.134`

`localhost:/home/db2inst1/sqllib/bin # ip r`
`default via 192.168.145.2 dev eth0 proto dhcp`
`192.168.145.0/24 dev eth0 proto kernel scope link src 192.168.145.136`


## Editing the /etc/hosts

 Added the following to the /etc/hosts from both HADR machines and then reboot to apply the change:


`## Máquinas do HADR`
`192.168.145.134		hostHADR1.com.br		hostHADR1`
`192.168.145.136		hostHADR2.com.br		hostHADR2`


## Editing the db2nodes.cfg

 Changed the db2nodes.cfg to reflect the new hostname.

  Output from one of the node after the change:


`db2inst1@hostHADR2:~/sqllib> cat db2nodes.cfg`
`0 hostHADR2 0`


## Configuring the Passwordless

 As System Requirments, both HADR nodes must have Passwordless configured for root and db2inst1 (Db2 instance owner) users.


 So, run the following command from both HADR machines with root and db2inst1 users:


`ssh-keygen -t rsa`


 Example:


`hostHADR1:~/.ssh # ssh-keygen -t rsa`
`Generating public/private rsa key pair.`
`Enter file in which to save the key (/root/.ssh/id_rsa):`
`Enter passphrase (empty for no passphrase):`
`Enter same passphrase again:`
`Your identification has been saved in /root/.ssh/id_rsa`
`Your public key has been saved in /root/.ssh/id_rsa.pub`
`The key fingerprint is:`
`SHA256:EWFudSQJf+oLD3PD0X11fC8F9sZJVpy2JJ76RzRXpS4 root@hostHADR1`
`The key's randomart image is:`
`+---[RSA 3072]----+`
`|        =oooo o+*|`
`|       o +.o ooX+|`
`|        + . o *.%|`
`|       . . + = **|`
`|        S o E = =|`
`|         o o . + |`
`|        + = . .  |`
`|         * o . . |`
`|          o   .  |`
`+----[SHA256]-----+`

`hostHADR1:~/.ssh # ls -ltr`
`total 8`
`-rw-r--r-- 1 root root  568 Jan  7 17:03 id_rsa.pub`
`-rw------- 1 root root 2602 Jan  7 17:03 id_rsa`



 The command above creates the /<user>/.ssh and the /<user>/.ssh/id_rsa* files that are the authentication keys.

 
 Now, copying the keys from on node to other with the following command (need to be done from both HADR machines and for root and db2inst1 users).


ssh-copy-id <user>@<target_machine_IP>


# Installing and Configuring Pacemaker

 Is is required to use the Pacemaker and Corosync provided by IBM to configure the Db2 HADR automation.

 From version v11.5.7.0, Pacemaker is supposed to be installed when Db2 is installed.

 So I tried to run the firs step that was Creating the Cluster.


## Trying to Create the Cluster and to Add the Network Resources


 Command:

`db2cm -create -cluster -domain HadrPaceDomain -host hostHADR1 -publicEthernet eth0 -host hostHADR2 -publicEthernet eth0`


 Result:


`hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -create -cluster -domain HadrPaceDomain -host hostHADR1 -publicEthernet eth0 -host hostHADR2 -publicEthernet eth0`
`Line: 1198 Error running command:`
`crm configure property stonith-enabled=false`



`hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -list`
      `Cluster Status`

`Line: 501 Error running command:`
`crm config show`


## Running db2installPCMK

 So, I manually uninstalled and installed Pacemaker again. You can first run db2prereqPCMK to check if System Requirements are attended before running the installer.

 So, from the Db2 media it was run FROM BOTH HADR machines. Example from one of the machines:


- uninstalling Pacemaker:


`hostHADR2:/tmp/Db2-Installers/server_dec/db2/linuxamd64/pcmk # ./db2uninstallPCMK`

`Removing Db2 agents`
`Success.`

`Uninstalling Pacemaker`
`Success.`

`The db2uninstallPCMK program completed successfully.`
`See /tmp/db2uninstallPCMK.log.30826 for more information.`



- Installing Pacemaker:


hostHADR2:/tmp/Db2-Installers/server_dec/db2/linuxamd64/pcmk # ./db2installPCMK -i
Installing "Pacemaker"

Success

DBI1070I  Program db2installPCMK completed successfully.


- Copying required files:


`hostHADR2:/opt/ibm/db2/V11.5/ha/pcmk # cp * /usr/lib/ocf/resource.d/heartbeat/`


`hostHADR2:/usr/lib/ocf/resource.d/heartbeat # ls -la |grep -i db2`
`-rwxr-xr-x 1 root root  25331 Jul 20  2020 db2`
`-r-xr-xr-x 1 root root  26109 Jan 10 17:57 db2ethmon`
`-r-xr-xr-x 1 root root  41082 Jan 10 17:57 db2hadr`
`-r-xr-xr-x 1 root root  27370 Jan 10 17:57 db2inst`



`total 100`
`-r-xr-xr-x 1 root root 26109 Nov 22 15:28 db2ethmon`
`-r-xr-xr-x 1 root root 27370 Nov 22 15:28 db2inst`
`-r-xr-xr-x 1 root root 41082 Nov 22 15:28 db2hadr`


## Creating the Cluster and to Adding the Network Resources


 Now the Cluster creation worked fine.

 db2cm utiliy must be run with ROOT user.
 The command must be run from only one of the HADR nodes no matter which one.


`hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -create -cluster -domain HadrPaceDomain -host hostHADR1 -publicEthernet eth0 -host hostHADR2 -publicEthernet eth0`
`Created db2_hostHADR1_eth0 resource.`
`Created db2_hostHADR2_eth0 resource.`
`Cluster created successfully.`


- Checking the Cluster was created:


hostHADR1:/home/db2inst1/sqllib/bin # crm status
Cluster Summary:
  * Stack: corosync
  * Current DC: hostHADR1 (version 2.0.5+20201202.ba59be712-2.30.db2pcmk-2.0.5+20201202.ba59be712) - partition with quorum
  * Last updated: Mon Jan 10 18:01:20 2022
  * Last change:  Mon Jan 10 17:59:12 2022 by root via cibadmin on hostHADR1
  * 2 nodes configured
  * 2 resource instances configured

Node List:
  * Online: [ hostHADR1 hostHADR2 ]

Full List of Resources:
  * db2_hostHADR1_eth0  (ocf::heartbeat:db2ethmon):      Started hostHADR1
  * db2_hostHADR2_eth0  (ocf::heartbeat:db2ethmon):      Started hostHADR2



## Creating the Instance resource


`hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -create -instance db2inst1 -host hostHADR1`
`Created db2_hostHADR1_db2inst1_0 resource.`
`Instance resource for db2inst1 on hostHADR1 created successfully.`


`hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -create -instance db2inst1 -host hostHADR2`
`Created db2_hostHADR2_db2inst1_0 resource.`
`Instance resource for db2inst1 on hostHADR2 created successfully.`


Checking status again:

`hostHADR1:/home/db2inst1/sqllib/bin # crm status`
`Cluster Summary:`
  `* Stack: corosync`
  `* Current DC: hostHADR1 (version 2.0.5+20201202.ba59be712-2.30.db2pcmk-2.0.5+20201202.ba59be712) - partition with quorum`
  `* Last updated: Mon Jan 10 18:05:07 2022`
  `* Last change:  Mon Jan 10 18:04:15 2022 by root via cibadmin on hostHADR1`
  `* 2 nodes configured`
  `* 4 resource instances configured`

`Node List:`
  `* Online: [ hostHADR1 hostHADR2 ]`

`Full List of Resources:`
  `* db2_hostHADR1_eth0  (ocf::heartbeat:db2ethmon):      Started hostHADR1`
  `* db2_hostHADR2_eth0  (ocf::heartbeat:db2ethmon):      Started hostHADR2`
  `* db2_hostHADR1_db2inst1_0    (ocf::heartbeat:db2inst):        Started hostHADR1`
  `* db2_hostHADR2_db2inst1_0    (ocf::heartbeat:db2inst):        Stopped`




  The db2_hostHADR2_db2inst1_0 is showed as  "Stopped".

  After some moments it got "Started" status.


`hostHADR1:/home/db2inst1/sqllib/bin # crm status`

`Cluster Summary:`
  `* Stack: corosync`
  `* Current DC: hostHADR1 (version 2.0.5+20201202.ba59be712-2.30.db2pcmk-2.0.5+20201202.ba59be712) - partition with quorum`
  `* Last updated: Mon Jan 10 18:10:20 2022`
  `* Last change:  Mon Jan 10 18:04:15 2022 by root via cibadmin on hostHADR1`
  `* 2 nodes configured`
  `* 4 resource instances configured`

`Node List:`
  `* Online: [ hostHADR1 hostHADR2 ]`

`Full List of Resources:`
  `* db2_hostHADR1_eth0       (ocf::heartbeat:db2ethmon):      Started hostHADR1`
  `* db2_hostHADR2_eth0       (ocf::heartbeat:db2ethmon):      Started hostHADR2`
  `* db2_hostHADR1_db2inst1_0 (ocf::heartbeat:db2inst):        Started hostHADR1`
  `* db2_hostHADR2_db2inst1_0 (ocf::heartbeat:db2inst):        Started hostHADR2`



Checking the db cfg "Cluster manager" parameter:



hostHADR1:/home/db2inst1/sqllib/bin # su - db2inst1
db2inst1@hostHADR1:~> db2 get dbm cfg | grep -i cluster
 Cluster manager                                         = PACEMAKER



## Creating the Database resource



hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -create -db hadrpace -instance db2inst1
Database resource for HADRPACE created successfully.


Checking the status again:


hostHADR1:/home/db2inst1/sqllib/bin # crm status
Cluster Summary:
  * Stack: corosync
  * Current DC: hostHADR1 (version 2.0.5+20201202.ba59be712-2.30.db2pcmk-2.0.5+20201202.ba59be712) - partition with quorum
  * Last updated: Mon Jan 10 18:16:03 2022
  * Last change:  Mon Jan 10 18:15:43 2022 by root via cibadmin on hostHADR1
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
    * Masters: [ hostHADR1 ]
    * Slaves: [ hostHADR2 ]



 Checking with db2cm -list:



`hostHADR1:/home/db2inst1/sqllib/bin # ./db2cm -list`
      `Cluster Status`

`Domain information:`
`Error: Could not get Pacemaker version. - 679`
`Domain name               = HadrPaceDomain`
`Pacemaker version         =`
`Corosync version          = 3.0.4`
`Current domain leader     = hostHADR1`
`Number of nodes           = 2`
`Number of resources       = 6`

`Node information:`
`Name name           State`
`----------------    --------`
`hostHADR1           Online`
`hostHADR2           Online`

`Resource Information:`

`Resource Name             = db2_db2inst1_db2inst1_HADRPACE`
  `Resource Type                 = HADR`
    `DB Name                     = HADRPACE`
    `Managed                     = true`
    `HADR Primary Instance       = db2inst1`
    `HADR Primary Node           = hostHADR1`
    `HADR Primary State          = Online`
    `HADR Standby Instance       = db2inst1`
    `HADR Standby Node           = hostHADR2`
    `HADR Standby State          = Online`

`Resource Name             = db2_hostHADR1_db2inst1_0`
  `State                         = Online`
  `Managed                       = true`
  `Resource Type                 = Instance`
    `Node                        = hostHADR1`
    `Instance Name               = db2inst1`

`Resource Name             = db2_hostHADR1_eth0`
  `State                         = Online`
  `Managed                       = true`
  `Resource Type                 = Network Interface`
    `Node                        = hostHADR1`
    `Interface Name              = eth0`

`Resource Name             = db2_hostHADR2_db2inst1_0`
  `State                         = Online`
  `Managed                       = true`
  `Resource Type                 = Instance`
    `Node                        = hostHADR2`
    `Instance Name               = db2inst1`

`Resource Name             = db2_hostHADR2_eth0`
  `State                         = Online`
  `Managed                       = true`
  `Resource Type                 = Network Interface`
    `Node                        = hostHADR2`
    `Interface Name              = eth0`

`Fencing Information:`
  `Not configured`
`Quorum Information:`
  `Two-node quorum`



The Two-Node Quorum is configured.  =)


Testing Two-Quorum Takeover Automation



