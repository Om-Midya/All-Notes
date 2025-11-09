## 1. ARP – Address Resolution Protocol (Deeper Look)

### 1.1 Where ARP Lives Conceptually

- OSI-wise, ARP sits between **Layer 2 (Data Link)** and **Layer 3 (Network)**.
- It bridges the gap:
    - IP addresses (logical, Layer 3)
    - MAC addresses (physical, Layer 2)
- Sometimes called a **Layer 2.5 protocol**.

### 1.2 ARP’s Job

On a local network (LAN), devices communicate using **MAC addresses** inside Ethernet frames. IP uses IP addresses, but when one host wants to send an IP packet to another host on the same LAN, it must know the **destination MAC**.

ARP solves exactly this problem:

> Given an IP address on the same network, “Who has this IP? What is your MAC address?”

### 1.3 ARP Request / Reply Walkthrough

Assume:

- Your computer: IP `192.168.1.10`, MAC `AA:AA:AA:AA:AA:AA`
- Target host: IP `192.168.1.20`, MAC `BB:BB:BB:BB:BB:BB`

**Step 1 – Check ARP Cache**

- Your OS maintains an **ARP cache**: a table of `IP → MAC` mappings.
- When you want to send to `192.168.1.20`, the OS:
    - Checks if `192.168.1.20` is already in the ARP cache.
    - If found, the OS uses that MAC directly.
    - If not found, it must do an ARP query.

**Step 2 – ARP Request (Broadcast)**

- The OS constructs an **ARP Request** message:
    - “Who has IP `192.168.1.20`? Tell `192.168.1.10`.”
- This ARP request is placed inside an **Ethernet frame** with:
    - Destination MAC: `FF:FF:FF:FF:FF:FF` (broadcast)
    - Source MAC: `AA:AA:AA:AA:AA:AA`
- The switch forwards this broadcast frame out all ports in that VLAN/LAN.
- Every host on the LAN receives the ARP request and inspects it.

**Step 3 – ARP Reply (Unicast)**

- The host that owns IP `192.168.1.20` recognizes its own IP in the request.
- It sends an **ARP Reply** back:
    - “`192.168.1.20` is at `BB:BB:BB:BB:BB:BB`.”
- This reply is **unicast** to your MAC address:
    - Destination MAC: `AA:AA:AA:AA:AA:AA`
    - Source MAC: `BB:BB:BB:BB:BB:BB`

**Step 4 – Update Cache and Send Data**

- Your OS receives the ARP reply and updates its ARP cache:
    - `192.168.1.20 → BB:BB:BB:BB:BB:BB`
- Now, when you send an IP packet to `192.168.1.20`, the OS wraps it in an Ethernet frame whose destination MAC is `BB:BB:BB:BB:BB:BB`.

### 1.4 ARP and Routers

- Routers also use ARP:
    - On each interface, they need to know the MAC of the **next hop** (e.g., the host or another router).
- For remote networks:
    - Your host ARPs only for its **default gateway’s MAC**.
    - For example, sending to `8.8.8.8`:
        - Your host sees `8.8.8.8` is not in the local subnet.
        - It chooses the default gateway’s IP, say `192.168.1.1`.
        - ARPs for `192.168.1.1` → gets router’s MAC.
        - Sends Ethernet frame to router MAC; IP packet inside still has src IP `192.168.1.10`, dest IP `8.8.8.8`.

---

## 2. Transport Layer Basics (Layer 4)

### 2.1 What Layer 4 Actually Does

- Layers 1–3 move bits and packets between **machines**.
- Layer 4 moves data between **processes/applications** on those machines.
- Key responsibilities:
    - Multiplexing: many apps on one machine can share the network.
    - Process-to-process delivery: using **port numbers**.
    - Optional reliability (TCP) or low-overhead, best-effort delivery (UDP).

### 2.2 TCP vs UDP – Overview

**TCP (Transmission Control Protocol)**

- Connection-oriented.
- Reliable (acknowledgements, retransmissions).
- Ordered (delivers bytes in sequence).
- Stream-oriented (continuous byte stream, no inherent message boundaries).
- Heavier overhead (headers, connection state, algorithms like congestion control).
- Typical uses: HTTP(S), SSH, FTP, email, database connections.

**UDP (User Datagram Protocol)**

- Connectionless.
- Unreliable/best-effort (no built-in retransmission or ordering).
- Message-oriented (datagram-based: each send is one packet).
- Very low overhead, minimal headers.
- Typical uses: DNS, VoIP, online games, streaming, real-time telemetry.

### 2.3 Ports and Sockets

#### Ports

- A **port** is a 16-bit number (0–65535) used to identify a specific application on a host.
- IP identifies the host; port identifies the application process on that host.
- Types:
    - **Well-known ports** (0–1023): reserved (HTTP 80, HTTPS 443, SSH 22, etc.).
    - **Registered / user ports** (1024–49151): used by specific services.
    - **Ephemeral ports** (usually 49152–65535): chosen temporarily by clients.

#### Sockets

- A **socket** is the operating system abstraction representing one endpoint of a network communication.
- It typically includes:
    - IP address
    - Port number
    - Protocol (TCP or UDP)
- For a TCP connection, the full identifier is a **4-tuple**:
    - `(Source IP, Source Port, Destination IP, Destination Port)`
- Example:
    - Client: `(192.168.1.10, 52000)` → random ephemeral port
    - Server: `(142.251.42.14, 443)` → HTTPS
    - Together they define one unique connection.

This 4-tuple lets many connections coexist:

- Multiple clients can talk to the same server on port 443.
- One client can have many simultaneous connections to different servers.

---

## 3. Deep Dive into TCP

### 3.1 TCP as Connection-Oriented and Stream-Based

**Connection-Oriented**

- Before data is sent, both sides perform a **handshake** and agree on initial parameters (sequence numbers, options, etc.).
- Each side keeps **state**:
    - Current send and receive sequence numbers.
    - Buffers for unACKed and out-of-order data.
    - Congestion control variables.
- When done, they **tear down** the connection (FIN/ACK exchange).

**Stream-Based**

- TCP sees data as a **continuous stream of bytes**.
- The application calls `send()`/`write()` with arbitrary-sized chunks.
- TCP splits them into packets (segments) under the hood; the application doesn’t see individual packets.
- On the receiver side, `recv()`/`read()` reads bytes from this stream, regardless of original segment boundaries.

**Implication**: Message boundaries are not preserved by TCP. If your app cares about messages (e.g., lines, records), you must define your own framing on top of the byte stream (e.g., delimiters, length prefixes).

### 3.2 The Three-Way Handshake

Goal: Establish a connection and synchronize sequence numbers.

Let’s say client → server.

1. **SYN (synchronize)** – from client to server
    - Client picks a random initial sequence number, e.g., `x`.
    - Sends a TCP segment with:
        - `SYN = 1`
        - `Seq = x`
    - Meaning: “I want to start a connection; my first byte will be number `x`.”
2. **SYN-ACK** – from server to client
    - Server receives the SYN, allocates connection state.
    - Picks its own initial sequence number, `y`.
    - Sends segment with:
        - `SYN = 1`, `ACK = 1`
        - `Seq = y`
        - `Ack = x + 1` (acknowledging client’s SYN)
    - Meaning: “I accept; my sequence starts at `y`, and I’ve received your SYN.”
3. **ACK** – from client to server
    - Client receives SYN-ACK.
    - Sends final ACK:
        - `ACK = 1`
        - `Seq = x + 1` (could also start data here)
        - `Ack = y + 1`
    - Meaning: “Got your SYN; connection fully established.”

Now both sides know each other’s initial sequence numbers and are ready to send and receive data.

### 3.3 Sequence Numbers and ACKs

- Sequence numbers are assigned **per byte**, not per segment.
- If the first byte is numbered `x`, and you send 1000 bytes, the next expected sequence number is `x + 1000`.
- The receiver sends back **ACKs** indicating the next byte it expects.
    - If an ACK is `Ack = x + 1000`, it means: “I’ve successfully received all bytes up to `x + 999`; please send `x + 1000` next.”
- This enables:
    - Reliability (knowing what has safely arrived).
    - Reordering/out-of-order handling.

### 3.4 Data Transfer & Buffering (OS and Kernel Role)

When you use TCP in a program, you usually use **system calls** like `socket()`, `connect()`, `bind()`, `listen()`, `accept()`, `send()`, `recv()`.

Under the hood:

- The kernel maintains:
    - A **send buffer** per TCP socket.
    - A **receive buffer** per TCP socket.

**Sending Side**

- Application calls `send()` with some bytes.
- Data is copied from user-space memory into the kernel’s **send buffer**.
- TCP will then send segments from this buffer into the network, obeying:
    - Congestion control (cwnd).
    - Flow control (receiver’s advertised window).

**Receiving Side**

- When segments arrive from the network, the kernel’s TCP implementation:
    - Verifies checksums.
    - Uses sequence numbers to place bytes in the correct order in the **receive buffer**.
    - If there are gaps (missing segments), it may hold out-of-order bytes until the missing pieces arrive.
- The application calls `recv()` and data is copied from the kernel’s receive buffer to user-space.

This buffering allows:

- The network and app to run at different speeds.
- Short hiccups (momentary delays in the app or the network) to be masked.

### 3.5 TCP Optimizations and Reliability Mechanisms

We focus on three big ones:

- **Nagle’s Algorithm**
- **Retransmission & Fast Retransmit**
- **Congestion Control & Fast Recovery**

#### 3.5.1 Nagle’s Algorithm

**Problem**

- Applications sometimes send lots of tiny chunks (like typing characters one by one).
- Each tiny chunk could become its own TCP segment → huge overhead and too many packets.

**Idea**

- If there is **unacknowledged data in flight**, buffer small outbound data until:
    - An ACK is received for the outstanding data, or
    - Enough data is accumulated to send a full-sized segment (MSS).

**Example**

- Without Nagle:
    - Type `HELLO` with each letter sent immediately.
    - 5 segments, each with 1 byte payload + big headers.
- With Nagle:
    - First small segment sent, then while waiting for ACK, subsequent small writes are buffered.
    - Once ACK arrives, send buffered data (e.g., `ELLO`) in one go.

**Trade-off**

- Reduces overhead and improves throughput on slow links.
- Adds latency for apps that need ultra-low delay per message (e.g., games, high-frequency trading).
- Apps can disable Nagle with `TCP_NODELAY` when low latency matters more than efficiency.

#### 3.5.2 Retransmission – Reliable Delivery

**Basic Mechanism**

- Sender maintains a **retransmission timeout (RTO)** for each segment.
- If an ACK for that sequence range is not received in time, the segment is resent.
- RTO is dynamically calculated based on observed **round-trip time (RTT)**.

**Fast Retransmit – Early Loss Detection**

Instead of waiting for the timeout, TCP uses **duplicate ACKs**:

Scenario:

- Sender sends segments:
    - #1: bytes 1–1000
    - #2: bytes 1001–2000 (lost)
    - #3: bytes 2001–3000
    - #4: bytes 3001–4000

**Receiver behavior**

- Receives segment #1 → sends `ACK = 1001`.
- Segment #2 is lost.
- Receives segment #3 (out of order): still missing bytes 1001–2000.
    - Sends `ACK = 1001` again (duplicate ACK #1).
- Receives segment #4: still missing 1001–2000.
    - Sends `ACK = 1001` again (duplicate ACK #2).
- More segments may arrive out of order, generating more `ACK = 1001`.

**Sender behavior**

- Sees `ACK = 1001` repeatedly.
- After **3 duplicate ACKs** for the same sequence number:
    - It assumes the segment starting at 1001 is lost.
    - Immediately **retransmits** that segment **without** waiting for the timeout.

**Why 3 Duplicates?**

- 1 or 2 duplicates might happen due to minor reordering in the network.
- 3+ duplicates strongly indicate a genuine loss.

**Result**

- Fast loss recovery.
- Better performance than relying solely on timeouts.

#### 3.5.3 Congestion Control – Protecting the Network

**Goal**

- Prevent the sender from overwhelming the network.
- Achieve fair sharing of bandwidth among flows.

**Key variable: Congestion Window (cwnd)**

- Limits how many bytes (or segments) can be “in flight” without being acknowledged.
- Separate from the receiver’s **advertised window** (flow control).

Congestion control has several phases:

##### a) Slow Start

- Initial state when a connection begins.
- Start with small cwnd (e.g., 1–10 MSS).
- For each RTT where all ACKs are received without loss:
    - **cwnd doubles** (exponential growth).

Example progression (in units of MSS):

- RTT 1: cwnd = 1
- RTT 2: cwnd = 2
- RTT 3: cwnd = 4
- RTT 4: cwnd = 8
- RTT 5: cwnd = 16

This quickly ramps up bandwidth usage to discover the network’s capacity.

##### b) Congestion Avoidance (AIMD)

At some threshold (`ssthresh`), TCP switches to **Congestion Avoidance**:

- **Additive Increase**:
    - cwnd increases slowly, about +1 MSS per RTT.
- **Multiplicative Decrease**:
    - When loss is detected (usually via fast retransmit):
        - `ssthresh = cwnd / 2`
        - cwnd is reduced accordingly.

This creates a **sawtooth** pattern of cwnd over time:

- Linear growth.
- Drop on loss.
- Grow again.

##### c) Fast Recovery – Putting It All Together with Fast Retransmit

Fast Recovery works in tandem with Fast Retransmit.

**Before loss**

- Suppose cwnd = 16 MSS.

**On 3 duplicate ACKs**

- TCP assumes congestion and:
    - `ssthresh = cwnd / 2 = 8`
    - `cwnd = ssthresh + 3 = 11` (accounting for the 3 duplicate ACKs, indicating some packets are still in flight).
- Retransmit the missing segment (Fast Retransmit).

**During Fast Recovery**

- For each additional duplicate ACK:
    - Increase `cwnd` by 1 MSS.
    - This allows transmission of additional segments as ACKs prove packets are being delivered.

**Exiting Fast Recovery**

- When an ACK arrives that acknowledges **new data** (i.e., includes the retransmitted segment and beyond):
    - Set `cwnd = ssthresh` (e.g., 8 MSS).
    - Leave Fast Recovery and continue in Congestion Avoidance.

**Effect**

- cwnd is reduced (reacting to congestion) but **not** reset to 1 MSS.
- The connection recovers faster and avoids dramatic throughput collapses.

##### d) TCP Variants

- **TCP Reno**: Classic implementation with Fast Retransmit + Fast Recovery.
- **TCP NewReno**: Improves loss recovery, especially when multiple packets are lost in one window.
- **TCP CUBIC** (common in Linux): Uses a cubic function of time to grow cwnd, better suited for high-bandwidth, high-latency networks.
- **TCP BBR** (from Google): Models the network’s bandwidth and RTT explicitly to choose a sending rate; behaves very differently from AIMD.

---

## 4. Deep Dive into UDP

### 4.1 Connectionless Protocol

- UDP does **not** establish a connection (no handshake, no teardown).
- When you send a UDP datagram, you just specify:
    - Destination IP
    - Destination port
- The network forwards it; there is no guarantee the receiver is listening.

### 4.2 Datagram-Oriented

- Each call to `sendto()` corresponds to **one UDP datagram**.
- UDP preserves message boundaries—if you send 100-byte datagrams, the receiver will receive them as 100-byte chunks (or not at all).
- There is no reordering, retransmission, or in-order delivery guarantee by the protocol itself.

### 4.3 Typical Use Cases

Because it’s lightweight and low-latency, UDP is used for:

- **DNS** queries and responses (small, quick messages).
- **VoIP/audio/video streaming** (better to skip a packet than to wait for a late retransmission).
- **Gaming** (fast state updates; occasional packet loss is acceptable).
- **Real-time telemetry / sensor data**.

Applications can implement their own reliability, ordering, or correction _on top of_ UDP if needed.

---

## 5. Other Related Concepts

### 5.1 Heartbeat Protocols

**What is a Heartbeat?**

- A small, periodic message used to signal that a system or service is **alive and reachable**.

**Where Used**

- Distributed systems and clusters (e.g., one node checks if another is still running).
- Load balancers checking if backend servers are responsive.
- Monitoring systems verifying service health.

**Behavior**

- If heartbeats stop arriving within a timeout:
    - The system marks the node/service as **down**.
    - Another node may take over (failover), or traffic may be rerouted.

Examples:

- TCP **keep-alive**: optional feature where occasional probes are sent on idle TCP connections.
- Custom protocols over UDP or HTTP that say “I’m healthy” at intervals.

### 5.2 Huffman Encoding – Variable-Length Coding

**Motivation**

- We want to represent data in fewer bits on average by giving **short codes to frequent symbols** and longer codes to rare ones.

**Basic Idea Recap**

- You have a set of symbols and their probabilities.
- Construct a binary tree where:
    - Frequent symbols are closer to the root → shorter bit strings.
    - Rare symbols are deeper → longer bit strings.
- This yields **prefix-free codes**:
    - No valid code is the prefix of another.
    - Allows unambiguous decoding.

**Tiny Example**

- Symbols with frequencies:
    - A: 50
    - B: 30
    - C: 15
    - D: 5
- Naive fixed-length: 2 bits/symbol → 200 bits for 100 symbols.
- Huffman might produce:
    - A: `0`
    - B: `10`
    - C: `110`
    - D: `111`

Weighted average length:

- A: 1 × 0.5 = 0.5
- B: 2 × 0.3 = 0.6
- C: 3 × 0.15 = 0.45
- D: 3 × 0.05 = 0.15
- Total ≈ **1.7 bits per symbol**.

This is a **15% saving** over fixed-length 2-bit coding.

**Where Huffman is Used**

- As part of compression algorithms like **DEFLATE**:
    - ZIP files, gzip, PNG images.
- In image and audio codecs:
    - JPEG, MP3, AAC often use Huffman in their final entropy coding stage.
- In **HTTP/2 and HTTP/3**, header compression (HPACK/QPACK) draws on similar ideas to minimize transmitted header sizes.

### 5.3 Codecs – Coder/Decoder for Media Streams

**Definition**

- A **codec** is a system that **encodes** raw data (often media) into a compressed form and **decodes** it back.
- Short for **COder/DECoder**.

**Why Codecs Matter for Networking**

- Raw media (audio/video) is huge:
    - Uncompressed HD video can easily require Gbps of bandwidth.
- Network links often cannot support that.
- Codecs reduce the bitrate drastically while preserving perceived quality.

**Video Codec Example: H.264**

1. **Frame Types**:
    - I-frames: full image frames.
    - P-frames: predict from previous frames (store only differences).
    - B-frames: predict from both past and future frames.
2. **Transforms**:
    - Break each frame into blocks (e.g., 8×8 pixels).
    - Apply a math transform like DCT (Discrete Cosine Transform) to convert spatial information into frequency coefficients.
3. **Quantization**:
    - Coefficients that are small or not visually important are approximated or discarded.
    - This is where **lossy** compression happens.
4. **Entropy Coding (Huffman/Arithmetic)**:
    - Remaining values are encoded via Huffman or arithmetic coding based on their frequency.

Result:

- A raw 3 Gbps video stream might be reduced to **3–5 Mbps**, a ~1000× reduction.

**Audio Codec Example: Opus**

- Used in VoIP/Discord/WebRTC.
- Uses models of human hearing:
    - Certain frequencies are less audible.
    - Some sounds mask others.
- Encodes only what the ear can perceive well.
- Uses techniques like:
    - Transform coding.
    - Prediction.
    - Huffman-like entropy coding.

Result:

- Good-quality speech at 16–64 kbps instead of 1000+ kbps for raw audio.

**Relationship to Networking**

- Codecs reduce **bandwidth usage**.
- They help lower **latency** because there are fewer bits to transmit.
- They enable **adaptive bitrate streaming**:
    - If congestion is detected, the codec can switch to a lower bitrate.

### 5.4 “Backfill TCP Connection” – Interpreting the Term

This is not a standard, formal TCP term, but in context, it typically means one of:

1. **Re-using or resuming an existing TCP connection** to send data that was generated earlier but not yet delivered.
    - For example, a log streaming system where a client reconnects and the server backfills missed events.
2. **Sending historical/backlog data** on a live stream:
    - New TCP connection starts.
    - Server first sends past data (“backfill”), then continues with live updates.

Essentially, it’s about **filling in previously missing or delayed data over a TCP stream**, rather than a property of TCP itself.

---

## 6. Putting It All Together

- **Layer 2/3 (Ethernet, IP, ARP)**:
    - Determine how packets move between machines.
    - ARP maps IPs to MACs on local networks.
- **Layer 4 (TCP/UDP)**:
    - Decide how data moves between applications.
    - TCP: reliable, ordered byte stream with connection setup, buffering, retransmissions, congestion control.
    - UDP: simple, fast, connectionless datagrams.
- **Reliability & Performance in TCP**:
    - Nagle’s Algorithm reduces tiny-packet overhead.
    - Retransmission & Fast Retransmit recover from loss quickly.
    - Congestion Control & Fast Recovery maintain fairness and avoid network meltdown.
- **Above this, codecs and compression**:
    - Huffman encoding and more advanced codecs shrink the amount of data carried.
    - This directly interacts with the network by making communication faster and more efficient.

TCP/UDP are the trucks and roads of the network world; ARP and IP are the addressing and routing systems; codecs and compression determine how tightly we pack the cargo. Understanding all of these gives you a strong conceptual model for how real-world internet applications actually function end-to-end.