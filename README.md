# Defense-in-Depth: Multi-Layer Enterprise Network Security on Cisco
# Defense-in-Depth: Multi-Layer Enterprise Network Security on Cisco

A Cisco Packet Tracer lab that secures a multi-zone enterprise network using layered controls: 12 routers, a Cisco ASA 5506-X firewall, Layer 2 switches and central servers.

**Author:** Ali Osama Ali

![Network topology](images/topology.png)

## Contents

- [Security features](#security-features)
- [Devices and roles](#devices-and-roles)
- [IP addressing](#ip-addressing)
- [Routing](#routing)
- [Implementation](#implementation)
- [Common hardening](#common-hardening)
- [Verification](#verification)
- [Known limitations and future work](#known-limitations-and-future-work)

## Security features

```text
Layer              Control                                 Device
-----------------  --------------------------------------  ----------------------------
Management plane   Role-based CLI views                    R1
Identity           TACACS+ and RADIUS with local fallback  R3
Identity           Local AAA                               R10, R12
Perimeter          ASA security levels, NAT/PAT, ACLs      ASA0
Perimeter          Zone-Based Policy Firewall (ZPF)        R6
Traffic filtering  Extended ACLs, anti-spoofing            R7
Threat prevention  IOS IPS                                 R4
Confidentiality    Site-to-site IPsec VPN                  R2, R11
Layer 2            DHCP snooping, DAI, STP protection      S2, S3, S7
Routing            OSPF MD5 authentication                 Routers and ASA
Monitoring         Syslog and authenticated NTP            Routers (server 10.10.10.37)
```

## Devices and roles

```text
Device         Role
-------------  -------------------------------------------
R1             CLI views
R2, R11        VPN endpoints
R3             Server-based AAA (server farm gateway)
R4 (ISR 2911)  IPS
R5             Inter-VLAN routing and DHCP
R6             Zone-based firewall
R7             ACL enforcement, IPv4/IPv6 addressing
R8, R9         Core / distribution routing
R10, R12       Core routing with local AAA
ASA0           Firewall with inside, DMZ and outside zones
```

## IP addressing

### LANs

```text
Network                          Segment                     Gateway
-------------------------------  --------------------------  -------
10.10.10.0/28 (2001:DB8:7::/64)  ACL LAN                     R7 .1
10.10.10.16/29                   VLAN 10                     R5 .17
10.10.10.24/29                   VLAN 20                     R5 .25
10.10.10.32/29                   AAA / Syslog / NTP servers  R3 .33
10.10.10.40/29                   Views LAN                   R1 .41
10.10.10.48/29                   VPN site A                  R2 .49
10.10.10.56/29                   IPS LAN                     R4 .57
10.10.10.64/29                   ZPF DMZ (web server)        R6 .65
10.10.10.72/29                   ZPF inside                  R6 .73
10.10.10.80/29                   VPN site B                  R11 .81
10.10.10.88/29                   ASA inside                  ASA .89
10.10.10.96/29                   ASA DMZ                     ASA .97
```

Servers: TACACS+ `10.10.10.35`, RADIUS `10.10.10.36`, Syslog/NTP `10.10.10.37`, ASA DMZ server `10.10.10.99`.

### Point-to-point links

```text
Subnet                              Endpoint A  Endpoint B
----------------------------------  ----------  ----------
10.10.10.104/30                     R1 .105     R10 .106
10.10.10.108/30                     R2 .109     R10 .110
10.10.10.112/30                     R3 .113     R9 .114
10.10.10.116/30                     R4 .117     R9 .118
10.10.10.120/30                     R5 .121     R9 .122
10.10.10.124/30                     R8 .125     R6 .126
10.10.10.128/30 (2001:DB8:78::/64)  R8 .129     R7 .130
10.10.10.132/30                     R8 .133     R9 .134
10.10.10.136/30                     R12 .137    R8 .138
10.10.10.140/30                     R9 .141     R10 .142
10.10.10.144/30                     R12 .145    R10 .146
10.10.10.148/30                     R12 .149    R11 .150
10.10.10.152/30                     ASA .153    R9 .154
```

## Routing

Single-area OSPF (process 1, area 0) with MD5 authentication. Most end-user LAN interfaces on the routers are passive.

```
router ospf 1
 area 0 authentication message-digest
 passive-interface <LAN-interface>
interface <link>
 ip ospf message-digest-key 1 md5 <OSPF_KEY>
```

## Implementation

### Role-based CLI views (R1)

```text
View          Purpose
------------  ----------------------------------------------
Connectivity  ping, traceroute, route and IP show commands
Show          Read-only IP, interface and OSPF show commands
Management    Broad operational and configuration commands
```

Access a view with `enable view <name>`.

### AAA (R3, R10, R12)

```
! R3: server-based with fallback
aaa new-model
aaa authentication login default group tacacs+ group radius local

! R10 and R12: local
aaa new-model
aaa authentication login LOCAL_AUTH local
```

### ASA firewall (ASA0)

```text
Interface  Name     Security level
---------  -------  --------------
Gig1/1     inside   100
Gig1/2     dmz      50
Gig1/3     outside  0
```

- Dynamic PAT for the inside LAN on the outside interface.
- `OUTSIDE-IN` permits only HTTP and ICMP to `10.10.10.99`.
- SSH management is allowed from the inside subnet only, with local AAA.
- Default inspection includes DNS, FTP, HTTP, ICMP and TFTP.

### Zone-Based Policy Firewall (R6)

```text
Direction   Inspected       Other traffic
----------  --------------  -------------
IN to OUT   TCP, UDP, ICMP  Dropped
OUT to DMZ  HTTP, FTP, DNS  Dropped
```

No other zone pairs are defined, so traffic between other zones (including IN to DMZ) is dropped.

### ACLs (R7)

- `R7_LAN_IN`: LAN hosts may send ICMP echo requests; only `10.10.10.6` and `10.10.10.7` may use HTTP.
- `R7_WAN_IN`: drops spoofed source ranges, permits OSPF, ICMP echo replies and established TCP, then denies everything else.

### IPS (R4)

Rule `IPS_RULE` is applied inbound on Serial0/1/1. All signatures are retired except the `ios_ips basic` category.

### Site-to-site IPsec VPN (R2 and R11)

The VPN encrypts traffic between the two remote LANs as it crosses the routed core (R2 - R10 - R12 - R11).

```text
Item           R2 (site A)         R11 (site B)
-------------  ------------------  ------------------
Protected LAN  10.10.10.48/29      10.10.10.80/29
WAN interface  Serial0/1/0 (.109)  Serial0/1/0 (.150)
Remote peer    10.10.10.150        10.10.10.109
```

```text
Parameter                       Value
------------------------------  -------------------------------------------------------------------------
IKE phase 1 (ISAKMP policy 10)  AES-256, pre-shared key, DH group 5, lifetime 900 s, default SHA hash
IPsec phase 2                   ESP with AES-256 encryption and SHA-HMAC integrity, tunnel mode (default)
Interesting traffic             Extended ACL VPN-TRAFFIC, mirrored on both peers
```

Configuration on R2 (R11 mirrors the peer address and ACL):

```
crypto isakmp policy 10
 encr aes 256
 authentication pre-share
 group 5
 lifetime 900
crypto isakmp key <VPN_PSK> address 10.10.10.150
!
crypto ipsec transform-set GRE-TS esp-aes 256 esp-sha-hmac
!
ip access-list extended VPN-TRAFFIC
 permit ip 10.10.10.48 0.0.0.7 10.10.10.80 0.0.0.7
!
crypto map S2S-VPN 10 ipsec-isakmp
 set peer 10.10.10.150
 set transform-set GRE-TS
 match address VPN-TRAFFIC
!
interface Serial0/1/0
 crypto map S2S-VPN
```

**How it works**

1. A packet from one LAN to the other matches `VPN-TRAFFIC`.
2. The peers authenticate with the pre-shared key and build the IKE (phase 1) security association.
3. They negotiate the IPsec (phase 2) security associations.
4. Matching packets are encrypted; other traffic is forwarded normally.

> `GRE-TS` is only the transform set's name. No GRE tunnel is configured.

**Test:** ping from PC1 to PC11, then run `show crypto isakmp sa` (expect `QM_IDLE`) and `show crypto ipsec sa` (encrypt and decrypt counters should increase). The first pings may time out while the tunnel is negotiated.

### Layer 2 security (S3; same baseline on S2 and S7)

```text
Protection              Threat addressed                       Implementation
----------------------  -------------------------------------  -------------------------------------------------------------
DHCP snooping           Rogue DHCP server                      VLANs 10 and 20; only uplinks and trunks trusted
Dynamic ARP Inspection  ARP spoofing / man-in-the-middle       VLANs 10 and 20; validates source MAC, destination MAC and IP
BPDU Guard              Unauthorized switch on an access port  Enabled by default on PortFast ports
Root Guard              Root bridge takeover                   Fa0/1 and Fa0/2 on S3
Root priority           Predictable STP topology               24576 for VLANs 1, 10, 20 and 99
DTP disabled            Switch spoofing (VLAN hopping)         switchport nonegotiate on trunks
Native VLAN 99          Double tagging (VLAN hopping)          Replaces VLAN 1 as native VLAN
Allowed VLAN list       Unnecessary VLAN exposure              Only 10, 20 and 99 on trunks
Unused ports            Unauthorized physical access           Access VLAN 200 and shut down
```

```
ip dhcp snooping
ip dhcp snooping vlan 10,20
no ip dhcp snooping information option
ip arp inspection vlan 10,20
ip arp inspection validate src-mac dst-mac ip
!
spanning-tree mode rapid-pvst
spanning-tree portfast default
spanning-tree portfast bpduguard default
spanning-tree vlan 1,10,20,99 priority 24576
!
interface range FastEthernet0/1 - 2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 ip dhcp snooping trust
 ip arp inspection trust
 spanning-tree guard root
!
! Unused ports
interface range FastEthernet0/3 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 200
 shutdown
```

Gig0/1, the uplink to R5, uses the same trunk and trust settings without Root Guard. Trusted ports, root priority and management addresses depend on each switch's position.

**Test:** `show ip dhcp snooping binding`, `show ip arp inspection`, `show spanning-tree summary`, `show interfaces trunk`.

## Common hardening

Applied across the routers (not every item appears on every device):

- Hashed `secret` passwords, password encryption and a 10-character minimum.
- Login blocking: 3 failed attempts within 60 s blocks logins for 120 s, with logging.
- SSH version 2 on VTY lines, 5-minute exec timeout.
- CDP and DNS lookup disabled, warning banner.
- Syslog to a central server and authenticated NTP.

## Verification

```text
Feature    Commands
---------  -----------------------------------------------------------------
OSPF       show ip ospf neighbor, show ip route
AAA        show running-config | include aaa
CLI views  enable view Show, then ?
ASA        show access-list, show xlate, show nat
ZPF        show policy-map type inspect zone-pair sessions
ACLs       show access-lists
IPS        show ip ips all
VPN        show crypto isakmp sa, show crypto ipsec sa
Layer 2    show ip dhcp snooping, show ip arp inspection, show spanning-tree
```

## Known limitations and future work

- R7: `R7_WAN_IN` does not permit NTP replies from `10.10.10.37`, so R7 is expected to fail to synchronize. Add a specific UDP 123 permit before the final deny.
- R7: IPv6 is configured on interfaces only; there is no IPv6 routing to the R7 LAN and no IPv6 ACL.
- R5: the VLAN 10 DHCP pool does not exclude the S3 management address `10.10.10.20`.
- R1: VTY lines 5–15 are not restricted to SSH, and the views share one password hash.
- R3: the RADIUS server is defined twice.
- `sl_def_acl` is defined on the routers but not applied.
- Lab credentials are reused across devices. Production networks need unique, strong secrets, and stronger options such as DH group 14 or higher where supported.

## Disclaimer

This is an educational lab. All passwords and keys are omitted or replaced with placeholders.
