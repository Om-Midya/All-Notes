## 1. Layered View: How L1/L2 Connect to L3 and Beyond

You already know:

- **Physical Layer (Layer 1)**
  - Concerned with raw bits on the wire or over the air.
  - Encoding schemes like **NRZ** and **Manchester**:
    - [[Layer 1 - Digital Line Encoding- NRZ, Manchester, Self-Clocking, and DC Bias#2. NRZ Encoding (Non-Return-to-Zero)|NRZ]]: represents bits by constant voltage levels (e.g., high = 1, low = 0).
    - [[Layer 1 - Digital Line Encoding- NRZ, Manchester, Self-Clocking, and DC Bias#5. Manchester Encoding|Manchester]]: encodes each bit with a transition in the middle of the bit interval, making the signal **[[Layer 1 - Digital Line Encoding- NRZ, Manchester, Self-Clocking, and DC Bias#4. Self-Clocking The Core Idea|self-clocking]]** (the receiver can recover clock from transitions).
  - Issues like **clock synchronization** and **DC bias** are handled at this layer.

- **Data Link Layer (Layer 2)**
  - Takes bits and groups them into **frames**.
  - Examples:
    - **Ethernet framing** (used in LANs):
      - Uses **MAC addresses** for local device identification.
      - Frame includes source MAC, destination MAC, EtherType, payload, and FCS (Frame Check Sequence) for error detection.
    - **HDLC framing** (often on point‑to‑point links):
      - Uses flags and **bit stuffing** to delimit frames.
  - Provides:
    - **Local delivery** (within a single link or broadcast domain).
    - **Error detection** via FCS/CRC.
    - Different topologies: point‑to‑point, multipoint, broadcast.

**But L2 is local.** It knows nothing about the wider Internet. To move across multiple networks, we need **Layer 3 – the Network Layer**.

---

## 2. The Big Picture: End-to-End Journey of a Packet

We’ll use a concrete scenario:

> You are at home on Wi‑Fi, and you type `www.example.com` into your browser.

We follow the steps from your laptop all the way to the web server.

High‑level phases:
1. DNS lookup: Resolve domain → IP.
2. Your host builds an IP packet (Layer 3).
3. Host decides where to send it next using its **routing table** (default gateway).
4. Host uses **ARP** to find the gateway’s MAC and encapsulates the packet into an **Ethernet/Wi‑Fi frame**.
5. The frame is delivered locally (switches, APs) to the router.
6. The router decapsulates the frame, examines the IP packet, uses its routing table, and (often) applies **NAT**.
7. The packet traverses multiple routers and autonomous systems using **BGP‑based global routing**.
8. The destination network’s router delivers it to the final server via local ARP + Ethernet.
9. Response follows the reverse path (respecting NAT state on the way back).

We’ll now unpack each piece.

---

## 3. Step 1 – DNS: From Name to IP Address

Before your machine can send anything to `www.example.com`, it needs an IP address.

1. Your OS checks local caches (browser cache, OS cache, `/etc/hosts`, etc.).
2. If not found, it sends a **DNS query** to its configured DNS resolver (often your home router or an ISP DNS server).
3. The resolver, if needed, walks:
   - Root servers → `.com` TLD servers → `example.com` authoritative servers.
4. Ultimately, it gets a response like:
   - `www.example.com → 93.184.216.34`

Now your system knows **which IP** to talk to, but not yet how to get there.

---

## 4. Step 2 – Building the IP Packet (Layer 3)

Your browser constructs an **HTTP request** (application layer data).

That request flows down the stack:
- **Transport layer (TCP)** wraps it:
  - Adds source port (e.g. 50234), destination port (80 / 443), sequence numbers, flags.
- **Network layer (IP)** wraps the TCP segment:
  - **Source IP**: your local IP, e.g. `192.168.1.10` (private address on your LAN).
  - **Destination IP**: `93.184.216.34` (the server).

So now you have a **packet**: `IP(192.168.1.10 → 93.184.216.34)` containing a TCP segment containing your HTTP data.

But a packet alone is an abstract thing; to actually transmit it over your LAN, it must be encapsulated into a **frame** suited for the local medium.

---

## 5. Step 3 – Host Routing Table and Default Gateway

Your host has its own small **routing table**. A typical home client’s table might conceptually look like:

- `192.168.1.0/24 →` directly connected via Wi‑Fi interface
- `0.0.0.0/0 →` default gateway `192.168.1.1` via Wi‑Fi

To decide where to send the packet:

1. It checks: is the destination IP `93.184.216.34` in `192.168.1.0/24`?
   - Apply the subnet mask `255.255.255.0` to both source and destination.
   - Your IP: `192.168.1.10` → network part `192.168.1.0`
   - Destination: `93.184.216.34` → not `192.168.1.x`
2. So the destination is **not on the local network**.
3. The routing table says: for anything not local, send to **default gateway** `192.168.1.1`.

This is where **subnet masks** matter: they determine whether a host is local (directly reachable at L2) or remote (must go via a router).

---

## 6. Step 4 – ARP: Mapping IP → MAC on the Local Network

The host now knows:
> "I must send this IP packet to `192.168.1.1` (the router)."

But Layer 2 (Ethernet/Wi‑Fi) doesn’t know IPs; it uses **MAC addresses**.

To send a frame, the host needs the **MAC address of the default gateway**.

1. The host checks its **ARP cache**:
   - If an entry exists: `192.168.1.1 → 00:AA:BB:CC:DD:EE`, it can use it directly.
2. If not, it sends an **ARP request** (a broadcast frame):
   - `Who has IP 192.168.1.1? Tell 192.168.1.10.`
3. All devices receive this broadcast, but only the router with IP `192.168.1.1` replies:
   - `192.168.1.1 is at MAC 00:AA:BB:CC:DD:EE`.
4. The host stores this in its ARP cache.

ARP is effectively a bridge between **L3 (IP)** and **L2 (MAC)** inside a single local network.

---

## 7. Step 5 – Encapsulation into an Ethernet/Wi‑Fi Frame

Now the host can build the Layer 2 frame.

**Ethernet frame (conceptual):**

- Destination MAC: router’s MAC `00:AA:BB:CC:DD:EE`
- Source MAC: host’s MAC `02:11:22:33:44:55`
- EtherType: 0x0800 (for IPv4)
- Payload: the IP packet
- FCS: frame check sequence for error detection

Frame structure:
```text
[ Dest MAC ][ Src MAC ][ EtherType ][ IP Packet ... ][ FCS ]
````

The **IP packet** inside still says:

- Source IP: `192.168.1.10`
- Destination IP: `93.184.216.34`

That frame is then encoded at L1 using your chosen line encoding (NRZ, OFDM for Wi‑Fi, etc.) and put onto the medium.

---

## 8. Step 6 – Local Delivery: Switches, APs, and MAC Learning

Within the LAN:

- If wired: frames go through **Ethernet switches**.
    - Switches maintain a **MAC address table** mapping MAC → port.
    - The first time they see a source MAC on a port, they learn that association.
    - When forwarding a frame:
        - If the destination MAC is known, they send only out that port.
        - If unknown, they flood the frame out all ports (except the one it came in on).
- If wireless: the **Wi‑Fi access point** acts as a bridge between wireless and wired Ethernet segments.

Either way, the frame eventually reaches the **router’s interface**.

The router’s NIC:

- Checks the FCS.
- Verifies that the destination MAC is its own.
- Strips off the Ethernet header and FCS.
- Passes the resulting **IP packet** up to Layer 3 on the router.

At this point, we’ve gone:

> Host L3 → Host L2 → Host L1 → LAN → Router L1 → Router L2 → Router L3

---

## 9. Step 7 – Router Processing: Routing and NAT

At the router, the **IP packet** is examined.

### 9.1 Routing Table on the Router

The router looks at the **destination IP**: `93.184.216.34`.

Its routing table might conceptually look like:

- `192.168.1.0/24` → LAN interface
- `0.0.0.0/0` → ISP next‑hop on WAN interface (e.g. PPPoE link, cable link)

It decides:

- This packet should go out the **WAN interface** towards the ISP.

### 9.2 NAT: Mapping Private to Public

Your host’s IP `192.168.1.10` is in a private range (e.g. 192.168.0.0/16). This is **not routable on the public Internet**.

So the router performs **Network Address Translation (NAT)**, specifically PAT/NAPT in home scenarios.

Assume the router has a public IP: `49.204.10.5`.

- Original 4‑tuple (from host):
    - Source IP/Port: `192.168.1.10:50000`
    - Dest IP/Port: `93.184.216.34:80`

The router:

1. **Rewrites the source IP and possibly port**:
    - Source becomes: `49.204.10.5:32010` (public IP + a chosen source port).
2. Stores a mapping in its **NAT table**:
    - `192.168.1.10:50000 ↔ 49.204.10.5:32010`

Thus, any reply coming back to `49.204.10.5:32010` can be mapped back to the correct internal host and port.

This is **PAT (Port Address Translation)**:

- Many internal private addresses share a single public IP.
- NAT distinguishes them by using different source ports in the public side.

### 9.3 Encapsulation for the Next Hop (ISP)

The router now has a modified IP packet:

- Source IP: `49.204.10.5`
- Destination IP: `93.184.216.34`

To send it to the ISP’s router on the WAN link, it:

1. Uses ARP (or a similar mechanism, depending on link type) on the WAN side to find the **MAC address of the ISP’s router**.
2. Builds a new Layer 2 frame:
    - Destination MAC: ISP router’s WAN MAC.
    - Source MAC: home router’s WAN MAC.
    - Payload: the NAT‑modified IP packet.

Again, Layer 2 is **local to that link**. At every hop, MAC addresses change, but IP addresses (after NAT) stay the same end‑to‑end.

---

## 10. Step 8 – Through the ISP and the Wider Internet (Routing & Forwarding)

Once the packet enters your **ISP’s network**:

- It passes through multiple **routers**.
- Each router does:
    1. Receive a frame on some interface.
    2. Strip L2 header, verify FCS.
    3. Look at the destination IP in the IP header.
    4. Consult its **routing table** to find the **next hop**.
    5. Forward the packet out the chosen interface.
    6. Re‑encapsulate into an appropriate L2 frame for the next link.

Key distinction:

- **Forwarding** = the act of sending a packet out a chosen interface based on the routing table.
- **Routing** = the process of constructing and maintaining those tables (possibly using dynamic routing protocols).

In the core of the ISP and the global Internet, routers use:

- Internal routing protocols (within an AS): OSPF, IS‑IS, iBGP, etc.
- External routing protocol (between ASes): **BGP (Border Gateway Protocol)**.

The packet might pass through:

- Your local ISP (AS A)
- One or more upstream providers or transit ASes (AS B, AS C)
- The destination AS that owns `93.184.216.0/24`.

At each AS boundary, routers exchange BGP routes.

---

## 11. NAT Types and Their Behavior (Deeper Dive)

We discussed different forms of NAT and how they behave.

### 11.1 Why NAT Exists

- IPv4 has ~4.3 billion addresses, which turned out insufficient.
- NAT allows many devices to share a single public IP using private address ranges (like 192.168.x.x, 10.x.x.x).
- Your home router acts like a **bouncer**:
    - Inside: many devices, private IPs.
    - Outside: one public IP.

### 11.2 Static NAT (One‑to‑One)

- Fixed mapping between a private IP and a public IP.
- Example:
    - `192.168.1.10 ↔ 49.204.10.5`
    - `192.168.1.11 ↔ 49.204.10.6`
- Used for servers that must be reachable from outside with a stable public address.
- Requires many public IPs.

### 11.3 Dynamic NAT (Pool‑Based)

- Router has a **pool** of public IPs.
- When an internal host initiates a connection, it is temporarily mapped to one IP from the pool.
- Mapping expires after a timeout / connection close.
- Still needs multiple public IPs, but more flexible than static NAT.

### 11.4 PAT / NAPT (Port Address Translation)

- Most common in home and small office networks.
- Many internal private IPs share **one public IP**.
- Differentiation happens via **port numbers**.

Example NAT table:

|Private IP:Port|Public IP:Port|
|---|---|
|192.168.1.10:50000|49.204.10.5:32010|
|192.168.1.11:50001|49.204.10.5:32011|

When reply packets come to `49.204.10.5:32010`, the NAT knows they belong to `192.168.1.10:50000`.

### 11.5 Interaction with TCP/UDP

- NAT tracks **transport‑layer ports**.
- For TCP:
    - NAT sees the connection setup (SYN, SYN‑ACK, ACK) and teardown (FIN, RST).
    - It can maintain state and free mappings cleanly.
- For UDP:
    - No built‑in connection semantics.
    - NAT uses idle timeouts (e.g., delete mapping if no packets seen for N seconds).

---

## 12. The Problem with NAT: Peer-to-Peer and Inbound Connections

NAT works naturally for **outgoing** connections:

- Internal host initiates → NAT creates mapping → replies are matched and forwarded.

But for **incoming** connections from the outside:

- A random packet arriving at your public IP/port doesn’t automatically map to an internal host.
- NAT doesn’t know which device should receive that traffic unless configured.

Solutions / workarounds:

1. **Port Forwarding**
    - Manual rule on the router:
        - `49.204.10.5:8080 → 192.168.1.10:80`
    - Exposes a specific internal service publicly.
2. **UPnP / NAT‑PMP**
    - Protocols allowing applications to ask the router to set up temporary port mappings.
    - Used by games, torrent clients, some P2P applications.
3. **STUN / TURN / ICE (used in VoIP, WebRTC)**
    - **STUN**: a server on the Internet tells a client what public IP:port the NAT is using for it; helps in NAT traversal.
    - **TURN**: acts as a **relay** server when direct P2P paths fail; both peers connect to TURN.
    - **ICE**: a framework trying multiple candidate paths (direct, STUN‑discovered, relayed) to establish the best possible connection.

Different NATs have different behaviors (cone, symmetric, etc.), which is why NAT traversal is a whole sub‑field.

### 12.1 Philosophical Issues with NAT

- Breaks the original **end‑to‑end principle** of the Internet.
- Makes hosting services, P2P communication, and some protocols more complex.
- Requires helper mechanisms (ALGs, port forwarding, tunneling, etc.).

**But** it significantly extended IPv4’s usable life.

### 12.2 IPv6 and NAT

- IPv6 has a vast address space (128 bits): enough for unique public addresses for all devices.
- In principle, this removes the need for NAT.
- It restores end‑to‑end connectivity: devices can be globally reachable.
- Some networks still use variants of NAT for policy or privacy, but it’s not required like in IPv4.

## 13. Roles of Key Concepts (Cheat Sheet)

### 13.1 IP Addresses vs MAC Addresses

- **IP Address (Layer 3):**
    - Logical, routable across networks.
    - Used end‑to‑end from source host to destination host.
    - Decides whether traffic is local vs remote (with subnet mask).
- **MAC Address (Layer 2):**
    - Physical (or at least link‑level) identifier for a NIC.
    - Used **only within a single local network / link**.
    - Changes hop‑by‑hop (new MAC headers for each link), while IP addresses remain the same end‑to‑end (ignoring NAT).

### 13.2 Subnet Mask

- Divides IP into **network ID** and **host ID**.
- Used by hosts to decide:
    - "Is the destination IP on my local network?"
    - If yes → send directly with ARP.
    - If no → send to default gateway (router).

### 13.3 ARP (Address Resolution Protocol)

- Maps **IP → MAC** on a local network.
- Used whenever one host or a router wants to send a frame to another device on the same LAN and only knows its IP.

### 13.4 Routing vs Forwarding

- **Routing:**
    - Building and maintaining routing tables.
    - May involve protocols (OSPF, BGP, etc.) and policies.
- **Forwarding:**
    - The per‑packet action: look up destination IP in routing table, choose an interface, send the packet out.

### 13.5 NAT

- Translates private, internal IP addresses to one or more external, public IPs.
- Maintains state for connections (especially in PAT) via mappings of IP:port.
- Enables IPv4 address sharing but complicates inbound connections and P2P.

### 13.6 BGP and ASes

- **AS (Autonomous System):** administrative domain with its own routing policies.
- **BGP:** routing protocol that connects ASes and allows the global Internet to function.
- Routers use BGP to learn which ASes can reach which IP prefixes and to choose best paths.

---

## End-to-End Summary

Putting it all together:

1. **Application layer** creates data (HTTP request).
2. **Transport layer** (TCP) wraps it with ports and reliability mechanisms.
3. **Network layer** (IP) wraps it with source and destination IP addresses.
4. **Host routing table** decides whether destination is local or remote.
5. If remote, packet is sent to **default gateway** (router).
6. **ARP** maps gateway IP → MAC; packet is placed into an **Ethernet/Wi‑Fi frame**.
7. **Switches/APs** deliver the frame locally using MAC address tables.
8. The **router** decapsulates the frame, examines the IP, uses its **routing table**, and possibly applies **NAT**.
9. The packet traverses multiple routers and **ASes**, guided by **BGP** at the global level.
10. At the destination AS, a router recognizes the destination network, uses **ARP** to find the final host’s MAC, and delivers the packet over the local LAN.
11. The destination host processes the packet up the stack (IP → TCP → HTTP → application).
12. Responses return via the reverse path, with NAT translating addresses/ports on your edge router back to your internal host.

This is the full dance: bits → frames → packets → across many networks → back to frames → back to bits, all orchestrated by a stack of protocols from Layer 1 to Layer 7.