# Six-Router WAN with RIP Routing, NAT, and DNS

## Description
This is a wide area network implemented in Cisco Packet Tracer consisting of six routers, multiple client PCs, five web servers, and a DNS server. The network simulates a realistic internet-like environment where client machines can browse to named websites (e.g., www.facebook.com, www.bbc.co.uk) by resolving domain names through a DNS service and reaching web servers hosted on private subnets behind NAT-enabled routers.

The implementation covers three major networking concepts: static IP address assignment across a complex multi-router topology, dynamic routing using RIP (Routing Information Protocol) so all routers can discover one another's connected networks, and Network Address Translation (NAT) with Port Address Translation (PAT) on each server-hosting router so external traffic can reach privately addressed web and DNS servers using public IP addresses. All routers use three interfaces — FastEthernet0/0 for LAN connections and Serial2/0 and Serial3/0 for WAN links — with a subnet mask of 255.255.255.0 applied throughout.

The project was submitted as Assignment 2 for the Network Technologies module and is auto-graded on Moodle. Device labels, IP addresses, DNS records, and NAT configurations must match the assignment specification exactly.

## Project Overview

Six Router-PT devices interconnect in a hub-and-spoke style WAN. Router0 and Router1 serve client PCs; Routers 2 through 5 each host one or two servers on their local networks. A DNS server on Router1's network holds A records for all five web server URLs. RIP is configured on every router with the single shared Class A network address 10.0.0.0, propagating routing table information automatically across all six routers. NAT with static inside-source mappings translates private server addresses to unique public IP addresses on each serial interface, allowing client browsers to reach web servers by URL.

## Technologies

- **Simulation Tool:** Cisco Packet Tracer
- **Device Types:** Router-PT, 2960-24 Switch, Server-PT, PC-PT
- **Routing Protocol:** RIP (Routing Information Protocol)
- **NAT/PAT:** Static inside-source NAT on server-hosting routers
- **Application Services:** HTTP (web server), DNS (domain name resolution)
- **Protocols:** TCP (HTTP on port 80), UDP (DNS on port 53), ICMP
- **Addressing:** IPv4, static assignment, subnet mask 255.255.255.0 throughout
- **Assessment:** Auto-graded via Moodle submission

## Network Architecture

The network is built around six Router-PT devices linked by serial connections forming a WAN backbone. Each router connects to a local LAN switch and associated end devices via FastEthernet0/0.

### Router and Device Overview

| Router | LAN Devices | Role |
|--------|-------------|------|
| Router0 | Switch0, PC0–PC3 | Client network |
| Router1 | Switch1, PC4–PC5, DNS Server | Client network + DNS |
| Router2 | Switch2, www.rte.ie, www.gaa.ie | Web servers |
| Router3 | Switch3, www.facebook.com | Web server |
| Router4 | Switch4, www.bbc.co.uk, www.amazon.com | Web servers |
| Router5 | Switch5 | Additional server network |

### IP Address Tables

**PCs and Client Devices:**

| Device | IP Address | Subnet Mask | Default Gateway | DNS Server |
|--------|-----------|-------------|-----------------|------------|
| PC0–PC3 | Assigned per spec | 255.255.255.0 | Router0 FA0/0 | DNS public IP |
| PC4–PC5 | Assigned per spec | 255.255.255.0 | Router1 FA0/0 | DNS public IP |

**Router Interfaces — each router uses:**
- FastEthernet0/0: LAN-side gateway
- Serial2/0: First WAN link
- Serial3/0: Second WAN link
- Subnet mask 255.255.255.0 on all interfaces

> All addresses fall within the 10.x.x.x Class A space. RIP is configured with a single `network 10.0.0.0` entry on each router, which covers all connected interfaces automatically.

**Public NAT Addresses (Serial interface IPs used as public-facing addresses):**

| URL | Public IP | Protocol | Port |
|-----|-----------|----------|------|
| www.bbc.co.uk | 104.0.0.1 | TCP | 80 |
| www.rte.ie | (per spec) | TCP | 80 |
| www.gaa.ie | (per spec) | TCP | 80 |
| www.facebook.com | (per spec) | TCP | 80 |
| www.amazon.com | (per spec) | TCP | 80 |
| DNS server | (per spec) | UDP | 53 |

### Core Components

- **Router0** — Client-facing router hosting PC0–PC3 on Switch0. Configured with NAT inside/outside designations on all three interfaces and an access list permitting the 10.x.x.x network for PAT overload. Default route (0.0.0.0 0.0.0.0) via Serial2/0 for outbound traffic.
- **Router1** — Client-facing router hosting PC4–PC5 and the DNS server on Switch1. NAT configured similarly to Router0. DNS server accessible externally through a static NAT entry (UDP port 53).
- **Routers 2–5** — Server-hosting routers. Each has static NAT inside-source entries mapping the private web server address to the router's public serial interface IP on port 80 (TCP). Some routers host two web servers requiring two separate NAT mappings.
- **DNS Server (Server-PT)** — Hosted on Router1's LAN. Services configured with A records mapping each URL to its corresponding public IP address. DNS server itself accessible via NAT UDP port 53 translation on Router1.
- **Web Servers (Server-PT)** — Five servers across Routers 2–5. HTTP service enabled on each. Index HTML pages edited to display the site name (e.g., "RTÉ", "GAA", "Facebook") so browser tests can distinguish responses from different servers.
- **Switches (2960-24)** — One per router LAN, connecting local PCs and servers to the router's FastEthernet0/0 port.

### Key Design Decisions

- **RIP over Static Routing** — With six routers and many interconnections, RIP was used instead of static routes. A single `network 10.0.0.0` entry per router is sufficient as all addresses are in the same Class A space, allowing RIP to propagate all routes automatically.
- **NAT on All Routers** — NAT inside/outside is configured on every router interface to allow both inbound (server access) and outbound (client browsing) address translation. Routers 0 and 1 use PAT overload for client traffic; Routers 2–5 use static inside-source mappings for servers.
- **Public DNS IP for Client DNS Setting** — PCs must use the public (NAT-translated) IP address of the DNS server, not its private address, because DNS queries originate from outside Router1's network.
- **Exact Device and URL Naming** — Labels like `www.rte.ie`, `www.gaa.ie`, PC4, PC5, Switch0 through Switch5 must match the assignment diagram exactly. The auto-grader checks device names for correctness.
- **Serial Interface Consideration** — Both Serial2/0 and Serial3/0 on each router require `ip nat outside` designation. Missing either interface breaks connectivity for traffic traversing that WAN link.

## Features

### Static IP Configuration

- All devices assigned fixed IP addresses from the assignment specification table
- PCs, servers, and all router interfaces (LAN and WAN) statically configured
- Subnet mask 255.255.255.0 applied to all interfaces regardless of Class A default
- DNS server IP entered on PC0–PC5 using the public NAT address

### RIP Dynamic Routing

- RIP enabled on all six routers
- Single `network 10.0.0.0` entry per router — covers all connected interfaces
- Routers automatically share routing table information with neighbours
- After convergence, all routers know routes to all networks in the topology
- Routing table verified using `show ip route` in router CLI

### Network Address Translation (NAT)

**On client routers (Router0, Router1):**
- FastEthernet0/0 marked `ip nat inside` (LAN-facing)
- Serial2/0 and Serial3/0 marked `ip nat outside` (WAN-facing)
- Access list 1 permits 10.0.0.0 0.255.255.255 (entire Class A range)
- `ip nat inside source list 1 interface Serial2/0 overload` (PAT for client traffic)
- Default route configured to forward non-local traffic out Serial2/0

**On server routers (Routers 2–5):**
- FastEthernet0/0 marked `ip nat inside`
- Serial2/0 and Serial3/0 marked `ip nat outside`
- Static NAT entries for each server:
  - `ip nat inside source static tcp <private_ip> 80 <public_serial_ip> 80` for web servers
  - `ip nat inside source static udp <private_ip> 53 <public_serial_ip> 53` for DNS server

### DNS Service

- DNS server configured with A records for all five URLs
- Each A record maps the domain name to the public IP of the server's hosting router serial interface
- DNS service enabled on the Server-PT device
- PCs configured with the DNS server's public IP so lookups traverse the NAT boundary correctly

### Web Server Configuration

- HTTP service enabled on each of the five web server instances
- Index HTML page on each server edited to display the website name for visual distinction during browser testing
- Servers reachable by URL from PC0–PC5 once DNS, NAT, and RIP are all correctly configured

### Connectivity Testing

- Web browser on PC0–PC5 used to load each URL (e.g., `www.facebook.com`)
- Successful page load confirms DNS resolution, RIP routing, NAT translation, and HTTP all working end-to-end
- Ping used to verify basic reachability between networks
- `show ip nat translations` command on routers confirms active NAT entries

## Getting Started

### Prerequisites

- Cisco Packet Tracer (version 8.0 or higher recommended)
- Moodle account to download the unique assignment file

### Opening the Project

1. Download the `.pkt` file from the Moodle Assignment 2 section
2. Double-click to open in Cisco Packet Tracer
3. Routers are pre-placed and pre-connected — do not re-cable or move them
4. The assignment instructions PDF is also available on Moodle for reference

> **Important:** Work only on the downloaded file. Do not create a new Packet Tracer file from scratch. The file is unique to your student account and the auto-grader will reject submissions that do not match the original.

### Recommended Build Order

1. Add all end devices (PCs, servers) to each router's switch and assign IP addresses
2. Label all devices exactly as shown in the assignment diagram
3. Enable HTTP on web servers and edit index HTML pages
4. Configure the DNS service with all five A records
5. Set DNS server IP on PC0–PC5 (use the public address)
6. Configure RIP on all six routers (`network 10.0.0.0`)
7. Configure NAT on all six routers (inside/outside interfaces, access lists, static mappings)
8. Test with ping, then browser, then `show ip nat translations`

### Enabling Port Labels for Reference

Go to Options → Preferences → check **Always Show Port Labels in Logical Workspace**. This displays interface names (e.g., Serial2/0, FastEthernet0/0) on the canvas, making it easier to confirm correct IP-to-port mapping against the assignment address table.

## Implementation Details

### RIP Configuration (on each router)

```
Router> enable
Router# conf t
Router(config)# router rip
Router(config-router)# network 10.0.0.0
Router(config-router)# exit
```

### NAT Configuration — Client Router (Router0 / Router1)

```
enable
conf t

! Default route for outbound traffic
ip route 0.0.0.0 0.0.0.0 Serial2/0

! Access list permitting internal network
access-list 1 permit 10.0.0.0 0.255.255.255

! PAT overload using serial interface public IP
ip nat inside source list 1 interface Serial2/0 overload

! Mark inside interface
interface FastEthernet0/0
 ip nat inside

! Mark outside interfaces
interface Serial2/0
 ip nat outside

interface Serial3/0
 ip nat outside
```

### NAT Configuration — Server Router (e.g., Router1 with DNS)

```
enable
conf t

! Static NAT for web server (TCP port 80)
ip nat inside source static tcp 10.x.x.x 80 <serial_public_ip> 80

! Static NAT for DNS server (UDP port 53)
ip nat inside source static udp 10.x.x.x 53 <serial_public_ip> 53

! Interface designations
interface FastEthernet0/0
 ip nat inside

interface Serial2/0
 ip nat outside

interface Serial3/0
 ip nat outside
```

### DNS A Record Configuration (on DNS Server-PT)

Open the DNS Server → Services → DNS:
- Enable DNS service (toggle to On)
- For each URL, add a record:

| Name | Type | Address |
|------|------|---------|
| www.rte.ie | A Record | public IP of Router2 serial |
| www.gaa.ie | A Record | public IP of Router2 serial |
| www.facebook.com | A Record | public IP of Router3 serial |
| www.bbc.co.uk | A Record | public IP of Router4 serial |
| www.amazon.com | A Record | public IP of Router4 serial |

### Verifying NAT Translations

```
Router# show ip nat translations
```

Each successful connection from a client to a server creates a translation entry. After browsing to a URL, entries should appear showing inside local ↔ inside global ↔ outside address pairs, including the port numbers for TCP/UDP.

### Saving Configuration

After any router configuration change, save to NVRAM:

```
Router# conf t
Router(config)# exit
```

Or via GUI: Router → Config tab → Settings → click **Save**.

### Submitting the Assignment

1. Verify all URLs load correctly in the browser on PC0–PC5
2. Save all router configurations to NVRAM
3. Save the `.pkt` file (File → Save)
4. Rename the file to your first name and surname
5. Upload via the Assignment 2 submission link on Moodle before the deadline

## Author

Marykerin Naughton