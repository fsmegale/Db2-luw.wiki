# Introduction

This is a test case to upgrade from Db2 v11.5.5.1 to v11.5.8.0 on TSA-managed HADR environment.

If any doubt, you can check the Reference in the end of this document.

# Environment:

<br>Both hosts are:

Suse 15 SP3
Db2 v11.5.5.1
instance name: db2tsa1
database: tsadb


Hostnames:

primary: suse15-machine1
standby: suse15-machine2


# Pre upgrade state

<br>
- lssam output (with VIP configuration):
<br>

```
db2tsa1@suse15-machine1:/etc> lssam
Online IBM.ResourceGroup:db2_db2tsa1_db2tsa1_TSADB-rg Nominal=Online
        |- Online IBM.Application:db2_db2tsa1_db2tsa1_TSADB-rs
                |- Online IBM.Application:db2_db2tsa1_db2tsa1_TSADB-rs:suse15-machine1
                '- Offline IBM.Application:db2_db2tsa1_db2tsa1_TSADB-rs:suse15-machine2
        '- Online IBM.ServiceIP:db2ip_192_168_42_131-rs
                |- Online IBM.ServiceIP:db2ip_192_168_42_131-rs:suse15-machine1
                '- Offline IBM.ServiceIP:db2ip_192_168_42_131-rs:suse15-machine2
Online IBM.ResourceGroup:db2_db2tsa1_suse15-machine1_0-rg Nominal=Online
        '- Online IBM.Application:db2_db2tsa1_suse15-machine1_0-rs
                '- Online IBM.Application:db2_db2tsa1_suse15-machine1_0-rs:suse15-machine1
Online IBM.ResourceGroup:db2_db2tsa1_suse15-machine2_0-rg Nominal=Online
        '- Online IBM.Application:db2_db2tsa1_suse15-machine2_0-rs
                '- Online IBM.Application:db2_db2tsa1_suse15-machine2_0-rs:suse15-machine2
Online IBM.Equivalency:db2_db2tsa1_db2tsa1_TSADB-rg_group-equ
        |- Online IBM.PeerNode:suse15-machine1:suse15-machine1
        '- Online IBM.PeerNode:suse15-machine2:suse15-machine2
Online IBM.Equivalency:db2_db2tsa1_suse15-machine1_0-rg_group-equ
        '- Online IBM.PeerNode:suse15-machine1:suse15-machine1
Online IBM.Equivalency:db2_db2tsa1_suse15-machine2_0-rg_group-equ
        '- Online IBM.PeerNode:suse15-machine2:suse15-machine2
Online IBM.Equivalency:db2_public_network_0
        |- Online IBM.NetworkInterface:eth0:suse15-machine1
        '- Online IBM.NetworkInterface:eth0:suse15-machine2
```

<br>
- db2pd -hadr output  (PEER and CONNECTED states):
<br>

```
db2tsa1@suse15-machine2:~> db2pd -d tsadb -hadr

Database Member 0 -- Database TSADB -- Standby -- Up 0 days 00:52:13 -- Date 2023-05-08-11.51.09.784290

                            HADR_ROLE = STANDBY
                          REPLAY_TYPE = PHYSICAL
                        HADR_SYNCMODE = NEARSYNC
                           STANDBY_ID = 0
                        LOG_STREAM_ID = 0
                           HADR_STATE = PEER
                           HADR_FLAGS = TCP_PROTOCOL
                  PRIMARY_MEMBER_HOST = 192.168.42.129
                     PRIMARY_INSTANCE = db2tsa1
                       PRIMARY_MEMBER = 0
                  STANDBY_MEMBER_HOST = 192.168.42.130
                     STANDBY_INSTANCE = db2tsa1
                       STANDBY_MEMBER = 0
                  HADR_CONNECT_STATUS = CONNECTED
             HADR_CONNECT_STATUS_TIME = 05/08/2023 10:59:03.870947 (1683554343)
          HEARTBEAT_INTERVAL(seconds) = 1
                     HEARTBEAT_MISSED = 0
                   HEARTBEAT_EXPECTED = 3126
                HADR_TIMEOUT(seconds) = 3
        TIME_SINCE_LAST_RECV(seconds) = 0
             PEER_WAIT_LIMIT(seconds) = 0
           LOG_HADR_WAIT_CUR(seconds) = 0.000
    LOG_HADR_WAIT_RECENT_AVG(seconds) = 0.000000
   LOG_HADR_WAIT_ACCUMULATED(seconds) = 0.000
                  LOG_HADR_WAIT_COUNT = 0
SOCK_SEND_BUF_REQUESTED,ACTUAL(bytes) = 0, 87040
SOCK_RECV_BUF_REQUESTED,ACTUAL(bytes) = 0, 131072
            PRIMARY_LOG_FILE,PAGE,POS = S0000007.LOG, 0, 74052769
            STANDBY_LOG_FILE,PAGE,POS = S0000007.LOG, 0, 74052769
                  HADR_LOG_GAP(bytes) = 0
     STANDBY_REPLAY_LOG_FILE,PAGE,POS = S0000007.LOG, 0, 74052769
       STANDBY_RECV_REPLAY_GAP(bytes) = 0
                     PRIMARY_LOG_TIME = 05/08/2023 10:26:53.000000 (1683552413)
                     STANDBY_LOG_TIME = 05/08/2023 10:26:53.000000 (1683552413)
              STANDBY_REPLAY_LOG_TIME = 05/08/2023 10:26:53.000000 (1683552413)
         STANDBY_RECV_BUF_SIZE(pages) = 4298
             STANDBY_RECV_BUF_PERCENT = 0
           STANDBY_SPOOL_LIMIT(pages) = 25600
                STANDBY_SPOOL_PERCENT = 0
                   STANDBY_ERROR_TIME = NULL
                 PEER_WINDOW(seconds) = 120
                      PEER_WINDOW_END = 05/08/2023 11:53:09.000000 (1683557589)
             READS_ON_STANDBY_ENABLED = N
              HADR_LAST_TAKEOVER_TIME = NULL
```

<br>
- lssrc (AVN and IVN are matching)
<br>

```
db2tsa1@suse15-machine1:/new/tmp> lssrc -ls IBM.RecoveryRM |grep VN
   Our IVN              : 4.1.0.7
   Our AVN              : 4.1.0.7
   Our CVN              : 00000021b22c8519 (00000021)
```

<br>
- lsrpdomain (no MixedVerions)
<br>

```
suse15-machine2:~ # lsrpdomain
Name            OpState RSCTActiveVersion MixedVersions TSPort GSPort
tsa-hadr-domain Online  3.2.6.2           No            12347  12348
```

<br>
