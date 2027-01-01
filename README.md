# CyberNET

Network infrastructures using Docker containers for devices via [containerlab](https://containerlab.dev/) and [Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html) for configuration automation.

## Topologies

### Spine-Leaf Network

```bash
sudo docker build -t east-west-router:1.0 images/router
sudo containerlab deploy -t topology/east-west/east-west.clab.yml
sudo ansible-playbook -i ansible/east-west/inventory.yml ansible/east-west/site.yml
```

Testing connectivity:
```bash
user@host:~/cybernet$ sudo docker exec clab-east-west-host1 ping -c 3 192.168.10.12
PING 192.168.10.12 (192.168.10.12) 56(84) bytes of data.
64 bytes from 192.168.10.12: icmp_seq=1 ttl=64 time=0.041 ms
64 bytes from 192.168.10.12: icmp_seq=2 ttl=64 time=0.071 ms
64 bytes from 192.168.10.12: icmp_seq=3 ttl=64 time=0.070 ms

--- 192.168.10.12 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2059ms
rtt min/avg/max/mdev = 0.041/0.060/0.071/0.013 ms
```

To destroy the lab when done:
```bash
sudo containerlab destroy -t topology/east-west/east-west.clab.yml
```



```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 30, "padding": 5}}}%%
flowchart TD
    S1["SPINE1 - FRR<br/>AS 65000<br/>10.255.0.1/32"]
    S2["SPINE2 - FRR<br/>AS 65000<br/>10.255.0.2/32"]

    L1["LEAF1 - FRR<br/>AS 65001<br/>10.255.0.3/32"]
    L2["LEAF2 - FRR<br/>AS 65002<br/>10.255.0.4/32"]
    L3["LEAF3 - FRR<br/>AS 65003<br/>10.255.0.5/32"]
    L4["LEAF4 - FRR<br/>AS 65004<br/>10.255.0.6/32"]

    S1 ---|"e1:e1<br/>10.0.0.0/31"| L1
    S1 ---|"e2:e1<br/>10.0.0.2/31"| L2
    S1 ---|"e3:e1<br/>10.0.0.4/31"| L3
    S1 ---|"e4:e1<br/>10.0.0.6/31"| L4

    S2 ---|"e1:e2<br/>10.0.0.8/31"| L1
    S2 ---|"e2:e2<br/>10.0.0.10/31"| L2
    S2 ---|"e3:e2<br/>10.0.0.12/31"| L3
    S2 ---|"e4:e2<br/>10.0.0.14/31"| L4

    subgraph RACK1["Rack 1 · VLAN 10<br/>192.168.10.0/24"]
        direction LR
        SW1["SW1"]
        SW1 ---|"e2:e1"| H1["HOST1 · .11"]
        SW1 ---|"e3:e1"| H2["HOST2 · .12"]
        SW1 ---|"e4:e1"| H3["HOST3 · .13"]
        SW1 ---|"e5:e1"| H4["HOST4 · .14"]
    end

    subgraph RACK2["Rack 2 · VLAN 20<br/>192.168.20.0/24"]
        direction LR
        SW2["SW2"]
        SW2 ---|"e2:e1"| H5["HOST5 · .11"]
        SW2 ---|"e3:e1"| H6["HOST6 · .12"]
        SW2 ---|"e4:e1"| H7["HOST7 · .13"]
        SW2 ---|"e5:e1"| H8["HOST8 · .14"]
    end

    subgraph RACK3["Rack 3 · VLAN 30<br/>192.168.30.0/24"]
        direction LR
        SW3["SW3"]
        SW3 ---|"e2:e1"| H9["HOST9 · .11"]
        SW3 ---|"e3:e1"| H10["HOST10 · .12"]
        SW3 ---|"e4:e1"| H11["HOST11 · .13"]
        SW3 ---|"e5:e1"| H12["HOST12 · .14"]
    end

    subgraph RACK4["Rack 4 · VLAN 40<br/>192.168.40.0/24"]
        direction LR
        SW4["SW4"]
        SW4 ---|"e2:e1"| H13["HOST13 · .11"]
        SW4 ---|"e3:e1"| H14["HOST14 · .12"]
        SW4 ---|"e4:e1"| H15["HOST15 · .13"]
        SW4 ---|"e5:e1"| H16["HOST16 · .14"]
    end

    L1 ---|"e3:e1"| RACK1
    L2 ---|"e3:e1"| RACK2
    L3 ---|"e3:e1"| RACK3
    L4 ---|"e3:e1"| RACK4

    classDef router fill:#0891b2,stroke:#0e7490,color:#fff
    class S1,S2,L1,L2,L3,L4 router

    style RACK1 fill:none,stroke:#f59e0b,stroke-width:2px
    style RACK2 fill:none,stroke:#f59e0b,stroke-width:2px
    style RACK3 fill:none,stroke:#f59e0b,stroke-width:2px
    style RACK4 fill:none,stroke:#f59e0b,stroke-width:2px
```


### SOHO Network
Run from the project root. Build the images once:

```bash
sudo docker build -t soho-router:1.0 images/router
```

Then deploy and configure the lab:

```bash
sudo containerlab deploy -t topology/soho/soho.clab.yml
sudo ansible-playbook -i ansible/soho/inventory.yml ansible/soho/site.yml
```

To destroy the lab when done:
```bash
sudo containerlab destroy -t topology/soho/soho.clab.yml
```


```mermaid
flowchart TD
    ISP["ISP-R1 - FRR"]
    R1["R1 - FRR<br/>NAT/PAT, Firewall"]
    SW1["SW1 - Linux Switch"]
    SW2["SW2 - Linux Switch"]

    ISP ---|"eth1 ↔ eth1<br/>10.0.0.0/31<br/>.0 ↔ .1"| R1

    ISP ---|"eth2 ↔ eth1"| EXT["External Server<br/>172.16.100.10/24<br/>GW: 172.16.100.1"]

    R1 ---|"eth2 ↔ eth1<br/>802.1Q Trunk<br/>VLANs 10, 20, 30"| SW1

    SW1 ---|"eth2 ↔ eth1<br/>802.1Q Trunk<br/>VLANs 10, 20, 30"| SW2

    subgraph V10["VLAN 10 - Trusted<br/>192.168.10.0/24<br/>GW: 192.168.10.1"]
        H1["PC1<br/>192.168.10.11"]
        H2["PC2<br/>192.168.10.12"]
    end

    subgraph V20["VLAN 20 - Guest<br/>192.168.20.0/24<br/>GW: 192.168.20.1"]
        H3["Guest1<br/>192.168.20.11"]
        H4["Guest2<br/>192.168.20.12"]
    end

    subgraph V30["VLAN 30 - Servers<br/>192.168.30.0/24<br/>GW: 192.168.30.1"]
        H5["NAS<br/>192.168.30.11"]
        H6["Web Server<br/>192.168.30.12"]
    end

    SW1 ---|"eth3 ↔ eth1<br/>Access VLAN 10"| H1
    SW2 ---|"eth2 ↔ eth1<br/>Access VLAN 10"| H2

    SW1 ---|"eth4 ↔ eth1<br/>Access VLAN 20"| H3
    SW2 ---|"eth3 ↔ eth1<br/>Access VLAN 20"| H4

    SW1 ---|"eth5 ↔ eth1<br/>Access VLAN 30"| H5
    SW2 ---|"eth4 ↔ eth1<br/>Access VLAN 30"| H6

```

### Campus Network with DMZ
```mermaid
flowchart TD
    ISP["ISP-R1 - FRR"]
    EDGE["EDGE-R1 - FRR<br/>NAT/PAT, Firewall"]
    CORE1["CORE-R1 - FRR<br/>OSPF Area 0"]
    CORE2["CORE-R2 - FRR<br/>OSPF Area 0"]

    ISP ---|"eth1 ↔ eth1<br/>10.0.0.0/31"| EDGE

    ISP ---|"eth2 ↔ eth1<br/>172.16.100.0/24"| EXT["External Client<br/>172.16.100.10/24"]

    EDGE ---|"eth2 ↔ eth1<br/>10.0.0.2/31"| CORE1
    EDGE ---|"eth3 ↔ eth1<br/>10.0.0.4/31"| CORE2
    CORE1 ---|"eth2 ↔ eth2<br/>10.0.0.6/31"| CORE2

    subgraph DMZ["DMZ - VLAN 100<br/>192.168.100.0/24<br/>GW: 192.168.100.1"]
        SWDMZ["SW-DMZ"]
        WEB["Web Server<br/>192.168.100.11"]
        DNS["DNS Server<br/>192.168.100.12"]

        SWDMZ ---|"eth2 ↔ eth1<br/>Access VLAN 100"| WEB
        SWDMZ ---|"eth3 ↔ eth1<br/>Access VLAN 100"| DNS
    end

    EDGE ---|"eth4 ↔ eth1<br/>Access VLAN 100"| SWDMZ

    CORE1 ---|"eth3 ↔ eth1<br/>Trunk VLANs 10, 20"| SW1["SW1 - Building A"]
    CORE2 ---|"eth3 ↔ eth1<br/>Trunk VLANs 30, 40"| SW2["SW2 - Building B"]
    CORE2 ---|"eth4 ↔ eth1<br/>Access VLAN 50"| SW3["SW3 - Data Center"]

    subgraph V10["VLAN 10 - Administration<br/>192.168.10.0/24<br/>GW: 192.168.10.1"]
        H1["Admin-PC1<br/>192.168.10.11"]
        H2["Admin-PC2<br/>192.168.10.12"]
    end

    subgraph V20["VLAN 20 - Faculty<br/>192.168.20.0/24<br/>GW: 192.168.20.1"]
        H3["Faculty-PC1<br/>192.168.20.11"]
        H4["Faculty-PC2<br/>192.168.20.12"]
    end

    subgraph V30["VLAN 30 - Students<br/>192.168.30.0/24<br/>GW: 192.168.30.1"]
        H5["Student-PC1<br/>192.168.30.11"]
        H6["Student-PC2<br/>192.168.30.12"]
    end

    subgraph V40["VLAN 40 - Guest<br/>192.168.40.0/24<br/>GW: 192.168.40.1"]
        H7["Guest-PC1<br/>192.168.40.11"]
        H8["Guest-PC2<br/>192.168.40.12"]
    end

    subgraph V50["VLAN 50 - Internal Servers<br/>192.168.50.0/24<br/>GW: 192.168.50.1"]
        H9["Database Server<br/>192.168.50.11"]
        H10["Internal App Server<br/>192.168.50.12"]
        H11["Monitoring Server<br/>192.168.50.13"]
    end

    SW1 ---|"eth2 ↔ eth1<br/>Access VLAN 10"| H1
    SW1 ---|"eth3 ↔ eth1<br/>Access VLAN 10"| H2
    SW1 ---|"eth4 ↔ eth1<br/>Access VLAN 20"| H3
    SW1 ---|"eth5 ↔ eth1<br/>Access VLAN 20"| H4

    SW2 ---|"eth2 ↔ eth1<br/>Access VLAN 30"| H5
    SW2 ---|"eth3 ↔ eth1<br/>Access VLAN 30"| H6
    SW2 ---|"eth4 ↔ eth1<br/>Access VLAN 40"| H7
    SW2 ---|"eth5 ↔ eth1<br/>Access VLAN 40"| H8

    SW3 ---|"eth2 ↔ eth1<br/>Access VLAN 50"| H9
    SW3 ---|"eth3 ↔ eth1<br/>Access VLAN 50"| H10
    SW3 ---|"eth4 ↔ eth1<br/>Access VLAN 50"| H11

```


### 3-Site WAN w/ Dual ISPs
```mermaid
flowchart TD
    ISP1["ISP1 - FRR<br/>AS 65001<br/>Lo: 10.255.0.1/32"]
    ISP2["ISP2 - FRR<br/>AS 65002<br/>Lo: 10.255.0.2/32"]

    ISP1 ---|"eth1 ↔ eth1<br/>10.0.0.0/31"| ISP2

    R1["R1 - Headquarters<br/>AS 65100<br/>Lo: 10.255.0.3/32"]
    R2["R2 - Branch A<br/>AS 65200<br/>Lo: 10.255.0.4/32"]
    R3["R3 - Branch B<br/>AS 65300<br/>Lo: 10.255.0.5/32"]

    ISP1 ---|"eth2 ↔ eth1<br/>10.0.0.2/31"| R1
    ISP1 ---|"eth3 ↔ eth1<br/>10.0.0.4/31"| R2
    ISP1 ---|"eth4 ↔ eth1<br/>10.0.0.6/31"| R3

    ISP2 ---|"eth2 ↔ eth2<br/>10.0.0.8/31"| R1
    ISP2 ---|"eth3 ↔ eth2<br/>10.0.0.10/31"| R2
    ISP2 ---|"eth4 ↔ eth2<br/>10.0.0.12/31"| R3

    subgraph HQ["Site 1 - Headquarters"]
        SW1["SW1 - Linux"]

        H1["Admin-PC<br/>192.168.10.11/24"]
        H2["Employee-PC<br/>192.168.10.12/24"]
        H3["Central Server<br/>192.168.20.11/24"]

        SW1 ---|"eth2 ↔ eth1<br/>Access VLAN 10"| H1
        SW1 ---|"eth3 ↔ eth1<br/>Access VLAN 10"| H2
        SW1 ---|"eth4 ↔ eth1<br/>Access VLAN 20"| H3
    end

    subgraph BA["Site 2 - Branch A"]
        SW2["SW2 - Linux"]

        H4["Employee-PC1<br/>192.168.30.11/24"]
        H5["Employee-PC2<br/>192.168.30.12/24"]
        H6["Branch Server<br/>192.168.40.11/24"]

        SW2 ---|"eth2 ↔ eth1<br/>Access VLAN 30"| H4
        SW2 ---|"eth3 ↔ eth1<br/>Access VLAN 30"| H5
        SW2 ---|"eth4 ↔ eth1<br/>Access VLAN 40"| H6
    end

    subgraph BB["Site 3 - Branch B"]
        SW3["SW3 - Linux"]

        H7["Employee-PC1<br/>192.168.50.11/24"]
        H8["Employee-PC2<br/>192.168.50.12/24"]
        H9["Branch Server<br/>192.168.60.11/24"]

        SW3 ---|"eth2 ↔ eth1<br/>Access VLAN 50"| H7
        SW3 ---|"eth3 ↔ eth1<br/>Access VLAN 50"| H8
        SW3 ---|"eth4 ↔ eth1<br/>Access VLAN 60"| H9
    end

    R1 ---|"eth3 ↔ eth1<br/>Trunk VLANs 10, 20"| SW1
    R2 ---|"eth3 ↔ eth1<br/>Trunk VLANs 30, 40"| SW2
    R3 ---|"eth3 ↔ eth1<br/>Trunk VLANs 50, 60"| SW3

```

### Hub-and-Spoke

```mermaid
flowchart TD
    R1["R1 - Hub"]
    R2["R2 - Spoke 1"]
    R3["R3 - Spoke 2"]

    R1 ---|"eth1 ↔ eth1<br/>10.0.0.0/31"| R2
    R1 ---|"eth2 ↔ eth1<br/>10.0.0.2/31"| R3

    R1 ---|"eth3 ↔ eth1"| SW1["SW1 - VLAN 10"]
    R2 ---|"eth2 ↔ eth1"| SW2["SW2 - VLAN 20"]
    R3 ---|"eth2 ↔ eth1"| SW3["SW3 - VLAN 30"]

    SW1 ---|"eth2 ↔ eth1"| H1["H1<br/>192.168.10.11/24"]
    SW1 ---|"eth3 ↔ eth1"| H2["H2<br/>192.168.10.12/24"]

    SW2 ---|"eth2 ↔ eth1"| H3["H3<br/>192.168.20.11/24"]
    SW2 ---|"eth3 ↔ eth1"| H4["H4<br/>192.168.20.12/24"]

    SW3 ---|"eth2 ↔ eth1"| H5["H5<br/>192.168.30.11/24"]
    SW3 ---|"eth3 ↔ eth1"| H6["H6<br/>192.168.30.12/24"]


```
