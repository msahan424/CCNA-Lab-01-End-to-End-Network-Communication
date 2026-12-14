# CCNA Lab 01 — End-to-End Network Communication and Packet Analysis

A hands-on Cisco Packet Tracer lab demonstrating IPv4 addressing, static routing, Ethernet and serial WAN connectivity, troubleshooting, and TCP/HTTP packet analysis across four routed hops.

## Project overview

I built this lab while studying the *CCNA 200-301 Official Cert Guide, Volume 1, Second Edition*. Rather than memorising the answer to a practice question, I recreated the network, configured the devices manually, diagnosed missing routes, and inspected real simulated protocol headers.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI, Simulation Mode.  
**Outcome:** Host A successfully reached Server 1 with 0% ICMP packet loss on the final test and loaded its HTTP web page.

## 1. Network topology

![Physical topology](01-topology.png)

The topology contains five Cisco 2911 routers (R2–R5 and ISP), three Cisco 2960-24TT switches, one PC and one server. The ISP is a simulated neighbouring router, not a real Internet connection.

```mermaid
flowchart LR
 A[Host A] --- S1[SW1] --- R2[R2] --- S2[SW2] --- R3[R3]
 R3 ---|Serial HDLC| R4[R4] --- R5[R5] --- S3[SW3] --- B[Server 1]
 R3 --- ISP[ISP]
```

### Cabling decisions

| Connection | Interfaces | Cable |
|---|---|---|
| Host A — SW1 | Fa0 — Fa0/1 | Straight-through |
| SW1 — R2 | Gi0/1 — Gi0/0 | Straight-through |
| R2 — SW2 | Gi0/1 — Gi0/1 | Straight-through |
| SW2 — R3 | Gi0/2 — Gi0/0 | Straight-through |
| R3 — R4 | S0/3/0 — S0/3/0 | Serial DCE/DTE |
| R4 — R5 | Gi0/0 — Gi0/0 | Crossover |
| R5 — SW3 | Gi0/1 — Gi0/1 | Straight-through |
| SW3 — Server 1 | Fa0/1 — Fa0 | Straight-through |
| R3 — ISP | Gi0/1 — Gi0/0 | Crossover |

The switch port numbers above reflect the planned cabling; the screenshots do not independently verify every switch port. Straight-through and crossover selections follow traditional Ethernet MDI/MDI-X conventions. Modern auto-MDI/MDIX ports may support either cable. I selected the 2911 because it provides multiple Gigabit Ethernet ports and supports additional serial modules.

## 2. Serial WAN configuration

I installed HWIC-2T modules in slot 3 on R3 and R4 to provide serial interfaces. This reproduces the serial WAN segment in the study topology and allows comparison of Ethernet and Cisco HDLC encapsulation.

![HWIC-2T installed](02-serial-module.png)

![Serial interfaces detected by IOS](03-serial-interfaces.png)

I verified the DCE side using `show controllers serial 0/3/0`. R3 provides the clock signal, while R4 is the DTE side. I selected a clock rate of 64,000 bps for demonstration; the original simulated clock rate was 2 Mbps.

```cisco
configure terminal
interface serial 0/3/0
clock rate 64000
no shutdown
end
```
![DCE identification](06-dce-verification.png)

![Clock configuration and neighbour ping](07-clock-rate-and-ping.png)

## 3. IPv4 addressing plan

| Device | Interface | IPv4 address | Prefix | Default gateway |
|---|---|---|---|---|
| Host A | Fa0 | 10.12.0.22 | /24 | 10.12.0.2 |
| R2 | Gi0/0 | 10.12.0.2 | /24 | — |
| R2 | Gi0/1 | 10.123.0.2 | /24 | — |
| R3 | Gi0/0 | 10.123.0.3 | /24 | — |
| R3 | Gi0/1 | 192.168.1.3 | /24 | — |
| R3 | S0/3/0 | 10.34.0.3 | /29 | — |
| R4 | S0/3/0 | 10.34.0.4 | /29 | — |
| R4 | Gi0/0 | 10.45.0.4 | /24 | — |
| R5 | Gi0/0 | 10.45.0.5 | /24 | — |
| R5 | Gi0/1 | 10.5.0.5 | /24 | — |
| Server 1 | Fa0 | 10.5.0.51 | /24 | 10.5.0.5 |
| ISP | Gi0/0 | 192.168.1.1 | /24 | — |

A /24 uses mask `255.255.255.0`; a /29 uses `255.255.255.248` and provides six usable host addresses. I retained the /29 specified in the study topology, although a /30 would also accommodate the two serial endpoints. Each host uses its local router interface as its default gateway to reach remote networks.

### Router interface configuration

Example from R2:

```cisco
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
 ip address 10.12.0.2 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 10.123.0.2 255.255.255.0
 no shutdown
 exit
end
show ip interface brief
copy running-config startup-config
```

`enable` enters privileged EXEC mode; `configure terminal` enters global configuration mode; `interface` selects a port; `ip address` assigns its IPv4 address and mask; `no shutdown` enables the interface. `show ip interface brief` verifies its status, and copying the running configuration saves the settings for the next boot.

![R2 interfaces up/up](04-r2-interfaces.png)

### R4 Interface Verification

![R4 serial interface up/up](08-r4-interfaces.png)

### ISP Interface Verification

![ISP interface up/up](09-isp-interfaces.png)

## 4. Troubleshooting before static routing

I tested local connectivity first. Host A reached R2 and Server 1 reached R5 with zero packet loss.

![Host A gateway test](05-host-gateway-ping.png)

![Server gateway test](10-server-gateway-ping.png)

However, the first end-to-end ping failed with `Destination host unreachable` from R2 (10.12.0.2).

![Failed end-to-end ping before routing](11-before-routing.png)

I used `show ip route` to diagnose the failure. R2 had only connected and local routes, with no route to 10.5.0.0/24 and no default route.

![R2 routing table before static routes](12-r2-before-routing.png)


This isolated the problem to Layer 3 routing rather than the local Ethernet connection. An earlier neighbour ping showed 80% success; initial ARP resolution is a plausible explanation, but it was not independently confirmed.

## 5. Static routing

I configured six static routes to provide forward and return paths between the two endpoint LANs. A next hop identifies the neighbouring router to which the packet should be forwarded.

| Router | Destination | Mask | Next hop |
|---|---|---|---|
| R2 | 10.5.0.0 | 255.255.255.0 | 10.123.0.3 |
| R3 | 10.5.0.0 | 255.255.255.0 | 10.34.0.4 |
| R3 | 10.12.0.0 | 255.255.255.0 | 10.123.0.2 |
| R4 | 10.5.0.0 | 255.255.255.0 | 10.45.0.5 |
| R4 | 10.12.0.0 | 255.255.255.0 | 10.34.0.3 |
| R5 | 10.12.0.0 | 255.255.255.0 | 10.45.0.4 |

Run the relevant commands in global configuration mode on each router:

**R2**
```cisco
ip route 10.5.0.0 255.255.255.0 10.123.0.3
```
**R3**
```cisco
ip route 10.5.0.0 255.255.255.0 10.34.0.4
ip route 10.12.0.0 255.255.255.0 10.123.0.2
```
**R4**
```cisco
ip route 10.5.0.0 255.255.255.0 10.45.0.5
ip route 10.12.0.0 255.255.255.0 10.34.0.3
```
**R5**
```cisco
ip route 10.12.0.0 255.255.255.0 10.45.0.4
```

I verified the routes using `show ip route`. The `S` code indicates a static route; `[1/0]` indicates administrative distance 1 and metric 0. Both forward and return paths are required for bidirectional communication.

![R2 static route](13-r2-static-route.png)

![R3 static routes](14-r3-static-routes.png)

![R4 static routes](15-r4-static-routes.png)

![R5 static route](16-r5-static-route.png)

## 6. End-to-end verification

From Host A, I ran `ping 10.5.0.51` again after routing was configured.

| Metric | Final result |
|---|---|
| Sent / received | 4 / 4 |
| Packet loss | 0% |
| Round-trip minimum / maximum / average | 1 / 2 / 1 ms |
| Reply TTL | 124 |

![Before and after static routing](17-end-to-end-ping.png)

The TTL of 124 is consistent with four router hops from an initial TTL of 128. Layer 2 switches do not decrement IP TTL.

## 7. HTTP web server

I enabled the HTTP service on Server 1 and opened `http://10.5.0.51` from Host A's web browser. This confirmed that application traffic works across the routed network, not just ICMP.

![HTTP page loaded from Host A](18-http-browser.png)

## 8. Simulation Mode and packet analysis

I used the ARP, TCP and HTTP filters and stepped through events using Capture/Forward. The event list confirms the TCP packet travelled through the expected devices.

![TCP packet journey](19-simulation-events.png)

![OSI inbound and outbound layers at Server 1](20-server-osi.png)

![Inbound Ethernet and IPv4 headers at Server 1](21-server-ip-header.png)

### TCP three-way handshake

| Field | SYN | SYN-ACK | ACK |
|---|---|---|---|
| Direction | Client → server | Server → client | Client → server |
| Source port | 1026 | 80 | 1026 |
| Destination port | 80 | 1026 | 80 |
| Sequence number | 0 | 0 | 1 |
| Acknowledgment number | 0 | 1 | 1 |
| Flags (binary) | 00000010 | 00010010 | 00010000 |

The SYN flag initiates the connection and consumes one sequence number. SYN-ACK acknowledges the client's SYN and sends the server's own SYN. The final ACK completes the handshake when received by the server.

![SYN](22-tcp-syn.png)

![SYN-ACK](23-tcp-syn-ack.png)

![ACK](24-tcp-ack.png)

### HTTP request and response

| Field | Request leaving Host A | Response arriving at Host A |
|---|---|---|
| Source IP | 10.12.0.22 | 10.5.0.51 |
| Destination IP | 10.5.0.51 | 10.12.0.22 |
| Source MAC | 0060.7012.1B47 | 0000.0C92.3001 |
| Destination MAC | 0000.0C92.3001 | 0060.7012.1B47 |
| TCP source port | 1026 | 80 |
| TCP destination port | 80 | 1026 |
| TTL | 128 | 124 |
| TCP flags | PSH + ACK | PSH + ACK |
| IPv4 total length | 118 bytes | 491 bytes |

![HTTP request at Host A](25-http-request.png)

![HTTP response](26-http-response.png)

The response contains `Content-Length: 369` and `Connection: close`. The content length describes the HTTP message body, not the entire IP packet. Packet Tracer is a simulator, and its displayed header values are not a substitute for a wire-level capture. In particular, the request length and subsequent acknowledgment number shown by the simulator should not be used to infer an exact HTTP payload byte count without further validation.

### Encapsulation and forwarding findings

- Layer 4: TCP identifies the application endpoints using source and destination ports.
- Layer 3: IPv4 source and destination addresses remain unchanged in a given direction because NAT is not configured. TTL decreases at each router.
- Layer 2: Ethernet headers are rebuilt at routed Ethernet boundaries; switches forward frames without replacing their source and destination MAC addresses.
- Layer 1: Physical links carry the data; the synchronous serial link uses DCE clocking.

At Host A, the outgoing destination MAC is the local gateway's MAC, not the remote server's. At Server 1, the inbound SYN has source MAC `0001.C9DD.4102` (R5's server-facing interface, inferred from the topology) and destination MAC `00E0.B009.DC92` (Server 1). The intermediate serial segment uses Cisco HDLC rather than Ethernet MAC addressing. Individual router MAC ownership and every intermediate frame have not been independently captured in this evidence set.

## 9. Lessons learned

- A router needs a route to the destination network and, on Ethernet, the next-hop MAC address to forward a frame. ARP resolves local IPv4-to-MAC mappings.
- Hosts do not need the MAC address of a remote-subnet server; they use their default gateway's MAC address.
- Static routing was sufficient for this lab. A dynamic protocol such as OSPF could learn the same routes automatically, but was not configured here.
- A serial link may represent a traditional service-provider leased line; a LAN switch between routers does not by itself establish provider ownership.
- IOS mode matters: configuration commands fail in user EXEC mode (`>`). Enter privileged EXEC mode using `enable` first. `no ip domain-lookup` avoids unwanted DNS lookups during CLI practice.

## 10. Lab reproduction and scope

To reproduce this lab:

1. Create the network topology and install the required serial interface modules.
2. Configure IPv4 addresses and subnet masks according to the addressing table.
3. Enable the required router interfaces.
4. Configure the DCE clock rate on R3.
5. Implement the six static routes for bidirectional communication.
6. Save router configurations using `copy running-config startup-config`.
7. Verify local and end-to-end connectivity using ICMP.
8. Test HTTP communication from Host A to Server 1.
9. Analyse Ethernet, IPv4, TCP and HTTP headers using Simulation Mode.

### Lab scope and limitations

This project focuses on end-to-end communication between Host A and Server 1. Internet connectivity, NAT, ACLs, dynamic routing and full reachability across all transit networks are outside the current project scope.

Final startup configuration persistence for every router and individual MAC addresses at every intermediate hop have not been independently verified.

The Cisco Packet Tracer project file is included in this repository for reproduction and further experimentation.
## 11. Future improvements

- Implement single-area OSPF and compare dynamic routing with static routing.
- Analyse ARP tables and MAC address forwarding at every Ethernet hop.
- Capture and examine Cisco HDLC frames.
- Extend routing to the ISP-side network.
- Implement NAT, ACLs and additional network security controls.
- 
## 12. Technical skills demonstrated

### Network Infrastructure
- Network topology design
- Cisco routers and Layer 2 switches
- Ethernet and serial WAN connectivity
- Physical interface configuration

### IP Networking and Routing
- IPv4 addressing and subnetting
- Default gateway configuration
- Static routing
- Next-hop forwarding
- Routing table analysis

### Network Protocols
- ARP
- ICMP
- TCP/IP
- HTTP
- Ethernet II
- Cisco HDLC

### Network Troubleshooting
- Layer 1, Layer 2 and Layer 3 troubleshooting
- Interface status verification
- Routing failure diagnosis
- End-to-end connectivity testing
- Packet encapsulation and decapsulation
- TCP three-way handshake analysis

### Tools and Technologies
- Cisco Packet Tracer
- Cisco IOS CLI
- Packet Tracer Simulation Mode
- GitHub
- Markdown documentation
## 13. Reference

- CCNA 200-301 Official Cert Guide, Volume 1, Second Edition.
- Cisco Packet Tracer.
- Cisco IOS CLI.

The network implementation, configuration outputs, troubleshooting results and packet analysis screenshots were produced during my own hands-on networking lab.
