# Introduction

This is a Test Case to update the Db2 PureScale v11.5.8.0 to the last CSB (Cumulative Special Build) available at this time.

The environment from this Test Case has 2 host with a CF and a Member on each one.

The update has some differences when CF and Member are in different hosts.

Note:
Check the Reference in the end of this document


# Environment

Db2 v11.5.8.0             ->        Db2 v11.5.8.0   last CSB<br>
Red Hat 8.6 x86_84 (Virtual Machines)

 2 hosts where each host is a CF AND Member.


![image](https://github.com/fsmegale/Db2-luw/assets/58230849/998904fc-195f-4d4f-a507-7a2c882cae6f)


 
```
[db2inst1@encrypts1 ~]$ db2level
DB21085I  This instance or install (instance name, where applicable:
"db2inst1") uses "64" bits and DB2 code release "SQL11058" with level
identifier "0609010F".
Informational tokens are "DB2 v11.5.8.0", "s2209201700", "DYN2209201700AMD64",
and Fix Pack "0".
Product is installed at "/opt/ibm/db2/V11.5".
```
<br>

```
[db2inst1@encrypts1 ~]$ cat /etc/os-release
NAME="Red Hat Enterprise Linux"
VERSION="8.6 (Ootpa)"
ID="rhel"
ID_LIKE="fedora"
VERSION_ID="8.6"
PLATFORM_ID="platform:el8"
PRETTY_NAME="Red Hat Enterprise Linux 8.6 (Ootpa)"
ANSI_COLOR="0;31"
CPE_NAME="cpe:/o:redhat:enterprise_linux:8::baseos"
HOME_URL=https://www.redhat.com/
DOCUMENTATION_URL=https://access.redhat.com/documentation/red_hat_enterprise_linux/8/
BUG_REPORT_URL=https://bugzilla.redhat.com/
REDHAT_BUGZILLA_PRODUCT="Red Hat Enterprise Linux 8"
REDHAT_BUGZILLA_PRODUCT_VERSION=8.6
REDHAT_SUPPORT_PRODUCT="Red Hat Enterprise Linux"
REDHAT_SUPPORT_PRODUCT_VERSION="8.6"
```

# Pre Installation
<br>
Checking if Online Update is supported:

```
[root@encrypts1 server_dec]# ./installFixPack -show_level_info
Code level         =  Version:11 Release:5 Modification:8 Fixpack:0 Interim:0 Special Build:33071
Architecture level =  Version:11 Release:5 Modification:8 Fixpack:0
Section level      =  Version:11 Release:5 Modification:8 Fixpack:0

Supports online update = Yes

Minimum committed code level required for online install =
   Version:11 Release:5 Modification:6 Fixpack:0

The execution completed successfully.

For more information see the DB2 installation log at "/tmp/installFixPack.log.391576".
DBI1070I  Program installFixPack completed successfully.
```
<br>
	According to the documentation:<br>


“<br>
_You must update all members and CFs before you can commit the changes and update the Db2 pureScale instance._

_If the members and CFs are located on the same host, you must apply the fix pack update only once per host._
“
<br>

In this case, CF and Member are in the same host for both the nodes.

<br>

## Placing the Installer

<br>
The documentation says:
<br>
<br>

“<br>
_1.	Extract the fix pack or special build image to a directory that is accessible to all members and CF hosts._
<br>“
<br>

That makes to think that the installer should be in a shared directory between the host. The installer should actually be in a local directory from each host.

 
**Note:**

The directory structure where you place the installer MUST have access (Read/Execute) permission for ROOT and Db2 Instance Owner.

For example, if you place the installer inside /tmp/Db2_Installer/, both /tmp and ./Db2_Installer/ must Read/Execute permission for ROOT and Db2 Instance Owner.

<br>

# Procedure
<br>

I will keep 2 connections from host encrypts1 (the screen from the left below) to keep that member online and one of those connections will keep selecting from tables while updating host encrypts2 (the screen from the right below):

 
![image](https://github.com/fsmegale/Db2-luw/assets/58230849/a3000c97-5420-48ea-910f-2c147e21e0ff)



The documentation says:


“<br>
_2. Apply the fix pack online to each of the members, one at a time._

_Note: If a CF is also located on the same host as the member, you can skip this step for the host, since it will be updated in Step 3 or 4._
<br>“

The configuration mentioned in the Note below is my case. So, that’s why I will start updating from the secondary CF (encrypts2)
<br>


# Running the InstallFixpack on host Encrypts2

<br>

```
./installFixPack -p /opt/ibm/db2/V11.5_CSB-33071 -I db2inst1 -online -l Db2installCSB.log -t Db2installCSB.trace
```

<br>

During the installation:

![image](https://github.com/fsmegale/Db2-luw/assets/58230849/98a42148-efcb-4e7f-ab73-2a024bc7c242)

<br>



