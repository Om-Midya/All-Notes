
## 1. What is Framing?

Framing is the process at the **Data Link layer** of taking raw bits from the Network layer (e.g., an IP packet) and packaging them into a structure called a **frame** to be sent over the Physical layer.

A frame provides:

- **Start and end markers** so the receiver knows where a frame begins and ends.
- **Addressing and control info** (e.g., MAC addresses, control fields).
- **Error detection** using fields like **FCS (Frame Check Sequence)**, often calculated via **CRC (Cyclic Redundancy Check)**.

Without framing, the receiver simply sees one long stream of bits with no clear boundaries between messages.

---

## 2. Different Framing Strategies

There are multiple ways to mark where a frame starts and ends:

1. **Fixed-length framing**
    - Every frame has the same size (N bytes).
    - Easy to implement, but not flexible and wastes bandwidth if data is smaller.
2. **Length-field framing**
    - The header contains a field stating the length of the payload.
    - Once the receiver knows the length, it knows where the frame ends.
    - Used in **Ethernet** (Type/Length field) and many other protocols.
3. **Delimiter-based framing**
    - Special bit or byte patterns mark the start and end of frames.
    - Used in **HDLC**, **PPP**, **SLIP**, etc.
4. **Time-gap framing**
    - Frames are separated by periods of idle time on the line.
    - More primitive and less common now.

Each method has pros and cons around complexity, efficiency, and robustness.

---

## 3. Ethernet Framing (IEEE 802.3 / Ethernet II)

Ethernet is a Data Link layer protocol meant for **LANs** where multiple devices share a network (multi-access / broadcast environment).

### 3.1 Ethernet Frame Structure (Ethernet II)

A simplified Ethernet II frame looks like this:

```text
Preamble (7B) | SFD (1B) | Dest MAC (6B) | Src MAC (6B) | EtherType (2B) | Payload (46–1500B) | FCS (4B)
```

- **Preamble (7 bytes)**
    - Value: `0x55` repeated 7 times → bit pattern `01010101...`.
    - Purpose: provide a clock synchronization pattern so the receiver can lock onto the bit timing.
- **SFD (Start Frame Delimiter, 1 byte)**
    - Value: `0xD5`.
    - Marks the end of preamble and the true beginning of the frame fields.
- **Destination MAC (6 bytes)**
    - Hardware address of the receiver on the local network.
    - Can be unicast, multicast, or broadcast (e.g., `FF:FF:FF:FF:FF:FF`).
- **Source MAC (6 bytes)**
    - Hardware address of the sender.
- **EtherType / Length (2 bytes)**
    - In Ethernet II: indicates the upper-layer protocol (e.g., IPv4, ARP).
    - In 802.3: can be used as a length field instead.
- **Payload (46–1500 bytes)**
    - Contains the upper-layer data (e.g., IP packet).
    - Minimum payload size is 46 bytes; if data is shorter, it must be padded.
- **FCS (Frame Check Sequence, 4 bytes)**
    - 32-bit CRC (CRC-32) used to detect transmission errors.
- **Inter-Frame Gap (IFG)**
    - After sending a frame, the sender must wait a certain idle time (12 byte-times) before sending the next.

### 3.2 Minimum and Maximum Frame Size

- **Minimum frame size** (from Destination MAC to FCS): 64 bytes.
    - Ensures that collisions can be detected in traditional CSMA/CD networks.
    - If the payload is too small, padding bytes are added to reach this minimum.
- **Maximum payload size**: typically 1500 bytes (standard MTU).
    - Larger frames (e.g., jumbo frames) can exist on some networks, but all devices must support them.

### 3.3 VLAN Tagging (802.1Q)

- In VLAN-tagged Ethernet frames, a 4-byte VLAN tag is inserted after the Source MAC address.
- This shifts where the EtherType appears.
- Still uses the same overall framing concept (preamble, MAC addresses, payload, FCS).

### 3.4 No Bit Stuffing in Ethernet

- Ethernet does **not** use bit stuffing.
- Frame boundaries are determined by:
    - The preamble + SFD to mark start.
    - The length/type field and physical signaling to know where the frame ends.
- Error detection is through CRC in the FCS.

---

## 4. HDLC Framing (High-Level Data Link Control)

HDLC is a **bit-oriented** Data Link layer protocol typically used on **point-to-point** or **serial** links.

### 4.1 HDLC Frame Structure

An HDLC frame looks like this:

```text
Flag | Address | Control | Information (Payload) | FCS | Flag
```

- **Flag**
    - Bit pattern: `01111110` (0x7E).
    - Appears at both the start and end of the frame.
- **Address**
    - Identifies the station (mainly used in multipoint setups).
- **Control**
    - Contains control and sequencing information.
- **Information (Payload)**
    - Contains the upper-layer data.
- **FCS (Frame Check Sequence)**
    - Typically 16-bit or 32-bit CRC.

### 4.2 Need for Bit Stuffing

Problem:

- The same pattern used as a flag (`01111110`) might accidentally appear in the payload.
- If this happens, the receiver could think the frame ended earlier than it really did.

**Solution: Bit Stuffing**

- When transmitting, HDLC **scans the data bits**.
- Whenever it sees **five consecutive 1s** (`11111`), it automatically inserts a `0` bit.
- This prevents the occurrence of the full flag pattern `01111110` inside the payload.

Example (conceptual):

- Suppose payload has bits that would form `01111110` inside.
- After stuffing, they become something like `011111010` instead, which is no longer equal to the flag.

On the receiver side:

- The receiver reads bits between two flag patterns.
- Whenever it sees five consecutive `1`s followed by a `0`, it removes that `0` (it knows it was stuffed).
- If it sees `01111110`, it recognizes that as the actual frame boundary flag.

This process ensures that the flag pattern only appears at frame boundaries, never inside the payload.

### 4.3 Byte Stuffing (Character Stuffing)

On byte-oriented links (e.g., asynchronous serial), many protocols use **byte stuffing** instead of bit stuffing.

- A special **END** or **FLAG** byte marks frame boundaries.
- If this special byte appears inside the payload, it is replaced (escaped) with a sequence like `ESC` + another code.

Example: **SLIP** and **PPP (async mode)**

- Use `0xC0` or `0x7E` as frame delimiters.
- If that byte appears in the payload, it gets escaped using a scheme with an `ESC` (0xDB or 0x7D) byte.
- The receiver reverses this process (unescapes) to recover the original payload.

### 4.4 Summary: HDLC vs Ethernet Framing

- HDLC uses:
    - **Flags (01111110)** to mark frame boundaries.
    - **Bit stuffing** to avoid accidental flags in payload.
    - Typically used on **point-to-point links**.
- Ethernet uses:
    - **Preamble + SFD** to mark frame start.
    - **Length/Type field** and physical-level timing to know frame end.
    - **No bit stuffing**.
    - Used in **broadcast/multi-access LANs**.

Both operate at the Data Link layer but solve framing in different ways for different link types.

---

## 5. FCS and CRC: Error Detection in Frames

### 5.1 What is FCS?

- The **Frame Check Sequence (FCS)** is a field at the end of a frame used for **error detection**.
- In Ethernet, the FCS is a 4-byte (32-bit) value.
- It is computed using **CRC (Cyclic Redundancy Check)** over the frame contents (typically from Destination MAC through the last byte of the payload/padding).

Process:

- Sender computes the CRC value and appends it as FCS.
- Receiver recomputes the CRC on the received bits and compares it with the received FCS.
    - If they match → frame assumed not corrupted.
    - If they differ → frame is considered corrupted and is discarded.

### 5.2 What is CRC (Cyclic Redundancy Check)?

CRC is a mathematical method to compute a **checksum-like value** with very strong error-detection properties.

Conceptual idea:

- Treat the entire bit sequence of the frame as one big binary number.
- Treat another fixed bit pattern (the **generator polynomial**) as a divisor.
- Perform **binary polynomial division**.
- The **remainder** of that division is the CRC value.

Steps (conceptual):

1. Take the message bits.
2. Append `n` zeros to the end, where `n` is one less than the number of bits in the generator polynomial.
3. Divide this extended bit sequence by the generator polynomial using binary division (XOR is used instead of subtraction).
4. The remainder (n bits) is the CRC.
5. Append this remainder to the original message; this whole combination is sent.

At the receiver:

- The receiver divides the entire received bit sequence (message + CRC) by the same generator polynomial.
- If the remainder is zero, the frame passes the CRC check.
- If not, an error is detected.

### 5.3 Why CRC is Powerful

- Detects all single-bit errors.
- Detects many patterns of multiple-bit errors (especially burst errors).
- Efficient to implement in hardware.

Ethernet uses **CRC-32**, i.e., a 32-bit remainder, which provides strong error detection for typical frame sizes.

---

## 6. Link Types: Point-to-Point, Multipoint, and Broadcast

Understanding link types explains why different framing methods (Ethernet vs HDLC) exist.

### 6.1 Point-to-Point Links

- A **point-to-point** link connects exactly **two devices**.

Example:

```text
Device A  <--------->  Device B
```

Characteristics:

- Only one sender and one receiver share the link.
- No collisions from other devices because no one else is on the medium.
- No need for complex addressing at Layer 2: the other device is always the destination.
- Framing can be done using simple flags and bit stuffing.

Typical protocols:

- **HDLC**
- **PPP (Point-to-Point Protocol)**

These protocols often use flag-based framing and bit/byte stuffing mechanisms.

### 6.2 Multipoint Links

- **Multipoint** (or multidrop) links have **multiple devices sharing the same physical medium**, but not necessarily in a full broadcast sense.

Example:

```text
A —— B —— C —— D  (all on one shared bus)
```

Characteristics:

- Multiple devices share the same cable or medium.
- Only one device can successfully transmit at a time.
- Addressing is needed to specify which device a frame is for.
- A control mechanism may be required to coordinate who can talk when (e.g., token passing, polling).

### 6.3 Broadcast / Multi-access Links

- **Broadcast** or **multi-access** links are typical LAN environments where multiple devices are connected such that a frame sent by one device can be seen by all others on that segment.

Example: Ethernet LAN

```text
     +----------------+
     |     SWITCH     |
     +----------------+
       |      |      |
       |      |      |
       A      B      C
```

Characteristics:

- Multiple devices share a logical medium.
- A frame transmitted by one can reach all devices on the same LAN segment (or VLAN).
- Each device has a **MAC address** and will accept or ignore frames based on the destination MAC.
- Collisions can occur in older shared-cable Ethernet (hubs), though switches reduce this by segmenting collision domains.

Protocols:

- **Ethernet**
- **Wi-Fi (IEEE 802.11)** (also uses the idea of broadcast and MAC addresses, though framing is different).

Because the medium is shared by many, Ethernet frames need:

- **Source and Destination MAC addresses**.
- Rules for dealing with multiple senders (CSMA/CD historically, switching now).

---

## 7. Ethernet as a Broadcast/Multi-access Technology

### 7.1 Ethernet Addresses

Each Ethernet interface has a **MAC address**, which is globally unique (or intended to be):

- Example addresses:
    - A: `AA-AA-AA-AA-AA-AA`
    - B: `BB-BB-BB-BB-BB-BB`
    - C: `CC-CC-CC-CC-CC-CC`

Frames contain:

- **Destination MAC**: who the frame is for.
- **Source MAC**: who sent the frame.

### 7.2 Unicast, Broadcast, Multicast

- **Unicast frame**:
    - Destination MAC = a single device's MAC.
    - Only that device should accept the frame.
- **Broadcast frame**:
    - Destination MAC = `FF:FF:FF:FF:FF:FF`.
    - All devices on the LAN segment receive and accept it.
    - Used for things like ARP requests, DHCP discovery.
- **Multicast frame**:
    - Destination MAC has special patterns (e.g., starting with certain bits set).
    - Intended for a group of devices that have joined a multicast group.

### 7.3 How a Frame Moves in a Switched Ethernet LAN

Consider three hosts A, B, and C connected to a switch.

1. **A wants to send data to B (unicast)**
    - A creates an Ethernet frame with:
        - Destination MAC = B's MAC (`BB-BB-BB-BB-BB-BB`).
        - Source MAC = A's MAC (`AA-AA-AA-AA-AA-AA`).
    - A sends the frame to the switch.
2. **What the switch does (learning)**
    - The switch notes that frames with source `AA-AA-AA-AA-AA-AA` arrive on port 1 → maps that MAC to port 1 in its MAC table.
    - It looks up the destination MAC (`BB-BB-BB-BB-BB-BB`):
        - If unknown, it **floods** the frame out all other ports.
3. **B and C receive the frame**
    - B receives the frame, sees its MAC as the destination, and accepts the frame.
    - C receives the frame, sees that the destination MAC does not match its own and discards it.
4. **Switch learns B's MAC**
    - When B replies to A, the frame from B will have:
        - Source MAC = `BB-BB-BB-BB-BB-BB`.
    - The switch sees this on B's port and learns the mapping: B's MAC → B's port.
    - From then on, frames destined to B's MAC are sent only out that specific port, not flooded.

This whole process is how switches create efficient forwarding without needing manual configuration.

### 7.4 Broadcast Example

- If A sends a frame to destination MAC `FF:FF:FF:FF:FF:FF` (broadcast):
    - The switch will forward that frame out all ports.
    - All devices on the LAN segment receive the broadcast and pass it up the stack.

Broadcasts are used to discover information like:

- "Who has this IP address?" (ARP).
- "Is there a DHCP server?" (DHCP Discover).

---

## 8. Ethernet vs HDLC: Core Conceptual Difference

Even though both are Data Link layer protocols, they are designed for **different environments** and use **different framing methods**.

### 8.1 Ethernet

- Target environment: **broadcast / multi-access LANs**.
- Uses:
    - **Preamble + SFD** to mark frame start.
    - **MAC addresses** for source and destination.
    - **CRC-32 (FCS)** for error detection.
    - **No bit stuffing**.
- Supports unicast, broadcast, and multicast.
- Originally used CSMA/CD for collision detection on shared media; now mostly switched.

### 8.2 HDLC

- Target environment: **point-to-point links**.
- Uses:
    - **Flag pattern (`01111110`)** at start and end of frame.
    - **Bit stuffing** to prevent flag pattern appearing in the payload.
    - Optional address field (for multipoint).
    - **FCS** using CRC for error detection.
- No need for MAC addresses like Ethernet because the link is usually just between two devices.

### 8.3 Why Ethernet Does Not Use HDLC

- They are different protocols at the **same layer**, not layered on top of each other.
- Ethernet framing is its own design and does not use HDLC-style flags.
- HDLC is suitable for serial, point-to-point links.
- Ethernet is suitable for multi-access LANs with many devices.

In short:

- **Ethernet framing ≠ HDLC framing**.
- Ethernet does **not** "use" HDLC.
- They are separate approaches to framing tailored to different physical and logical link types.

---

## 9. Mental Models and Analogies

### 9.1 Point-to-Point vs Broadcast

- **Point-to-point link (HDLC, PPP)**
    - Like a private phone call between two people.
    - No need to label who is talking to whom; it's implicit.
    - Simple framing using flags is enough.
- **Broadcast LAN (Ethernet)**
    - Like a big office with many desks.
    - Everyone can hear someone shout, but letters (frames) are addressed to specific people.
    - Need "To:" and "From:" labels (MAC addresses).
    - The switch acts as a mail sorter, learning who sits at which desk.

### 9.2 CRC as a Smart Checksum

- Imagine you send a handwritten letter and write "Word count: 354" at the bottom.
- Receiver recounts the words; if the count doesn't match, they know something is missing or changed.
- CRC is a much more advanced version of this for bits:
    - It reliably detects bit flips and burst errors.
    - It is computed mathematically using polynomial division.

---

## 10. Summary

- **Framing** is the process of marking the boundaries of messages on a raw bitstream and adding link-layer info like addresses and error detection.
- **Ethernet** and **HDLC** are both Data Link layer protocols but:
    - Ethernet is for **broadcast/multi-access LANs**, uses **preamble + SFD**, **MAC addresses**, and **CRC-32** without bit stuffing.
    - HDLC is for **point-to-point (and some multipoint) serial links**, uses **flag bytes (`01111110`)** and **bit stuffing** to mark frame boundaries.
- **FCS/CRC** provides strong error detection by treating the bitstream as a polynomial and computing a remainder.
- **Link type (point-to-point vs broadcast)** heavily influences framing design, addressing needs, and how collisions or multiple senders are handled.

These concepts tie together the ideas of framing, error detection, link types, and specific protocols like Ethernet and HDLC, and help explain why they look and behave differently even though they live at the same OSI layer.
