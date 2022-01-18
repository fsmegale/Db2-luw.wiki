
**This is a Note about my test where I got the DBT3619W**


# Environment

Db2 v11.5.7.0<br>
Suse Linux


# Problem

db2prequecheck reported the following:


`DBT3619W  The db2prereqcheck utility detected that ksh is not linked to ksh or ksh93. This is required for Db2 High Availability Feature with Tivoli SA MP.`


# Cause

 KSH was presented in the machine but the links wasn't to ksh or ksh93.

   Showing that ksh was presented:<br>


`hostHADR2:/bin # ksh`<br>
`# type ksh`<br>

<br>  
  Showing what were the ksh links:<br><br>

`hostHADR2:/bin # type ksh`<br>
`ksh is hashed (/usr/bin/ksh)`<br>
<br>
`hostHADR2:/bin # ls -l /usr/bin/ksh`<br>
`lrwxrwxrwx 1 root root 29 May 25  2018 /usr/bin/ksh -> /etc/alternatives/usr-bin-ksh`<br>
<br>
<br>
`hostHADR2:~ # ls -l /etc/alternatives/usr-bin-ksh`<br>
`lrwxrwxrwx 1 root root 13 Jan  4 12:46 /etc/alternatives/usr-bin-ksh -> /usr/bin/lksh`<br>
<br>


# Solving the problem:
<br>
 Install the ksh package (read the "Cause" above and the "Results" below, because you may be saying "I already have ksh".<br><br><br>


`zypper install ksh `<br><br>


 Reference to install the repository for that package (you may want to talk to your Operational System admin.):<br>


_**ksh from shells project**_<br>
_https://software.opensuse.org/download/package?package=ksh&project=shells_<br>


 # Results:

  Link now points to ksh93<br>

`hostHADR2:~ # ls -l /etc/alternatives/usr-bin-ksh`<br>
`lrwxrwxrwx 1 root root 10 Jan 13 10:16 /etc/alternatives/usr-bin-ksh -> /bin/ksh93`<br>
<br>

 db2prereqcheck now matches that requirement:<br>

`hostHADR2:/tmp/Db2_Installers/v11.5/server_dec # ./db2prereqcheck -v 11.5.7.0 -i`<br>
<br>
`Checking prerequisites for DB2 installation. Version "11.5.7.0". Operating system "Linux"`<br>
<br>
`Validating "Linux distribution " ...`<br>
   `Required minimum operating system distribution: "SUSE"; Version: "15"; Service pack: "1".`<br>
   `Actual operating system distribution Version: "15"; Service pack: "3"`<br>
   `Requirement matched.`<br>
<br>
`**Validating "ksh symbolic link" ...**`<br>
   `**Requirement matched.**`<br>
<br>
`Validating "mksh" ...`<br>
   `Package (or file) found: "mksh"`<br>
   `Requirement matched.`<br>
`(...)`

