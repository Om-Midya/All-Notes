## 1. Why do we need encoding at all?

When we send digital data (0s and 1s) over a wire, we don’t just magically push “bits” down the line.  
We actually send **voltages** over time.

Typical mapping:

- `1` → High voltage (e.g., +5 V)
- `0` → Low voltage (e.g., 0 V)

So a _bitstream_ becomes a **voltage waveform**.

But two big problems appear:

1. **Where does one bit end and the next begin?**  
    The receiver needs to know _when_ to sample. That’s a **clock synchronization** problem.
2. **What happens if the signal stays high or low for a long time?**  
    That creates **DC bias** and can break certain types of circuits (especially AC-coupled links).

Manchester encoding, NRZ, and “self-clocking” are all strategies to deal with these realities.

---

## 2. NRZ Encoding (Non-Return-to-Zero)

### 2.1 What is NRZ?

**NRZ (Non-Return-to-Zero)** is the simplest digital encoding scheme.

- `1` → High voltage level (e.g., +5 V)
- `0` → Low voltage level (e.g., 0 V)
- The signal **stays at that level** for the entire bit duration.
- It does **not** “return to zero” between bits, hence the name.
    

Example for bits `1 0 1 1 0`:

```text
Bits:    1   0   1   1   0
Signal:  ‾‾‾___‾‾‾‾‾___
Time →  --- --- --- --- ---
```

Each flat region is one bit-period, and only **data changes** cause transitions.

### 2.2 Good things about NRZ

- **Simple** to implement.
    
- **Bandwidth-efficient**:
    - Signal only changes when the data changes.
    - Long sequences of same bits (e.g., `11111`) produce no transitions.
- **Used in many simpler systems**, like:
    - UART/serial links (with separate or implicit timing).
    - Internal chip communication where clock is shared or very stable.
        

### 2.3 Problems with NRZ

1. **No self-clocking**
    
    - If you send: `1 1 1 1 1 1`  
        The signal looks like a flat high line:
        ```text
        ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
        ```
        
    - The receiver can’t tell:
        - How many bits passed?
        - Where are bit boundaries?
    - If the receiver’s clock is even slightly faster or slower than the sender’s clock, it will **drift** and start sampling at the wrong moments → bit errors.
2. **DC bias (more on this later)**
    - Long runs of 1s or 0s skew the average voltage level, causing problems for some transmission media.

---

## 3. Clocking & Synchronization

### 3.1 What is “clocking”?

In digital communication, both the **sender** and the **receiver** operate at some **bit rate** (e.g., 10 Mbps).

- The sender’s clock decides: _“I will output one new bit every T seconds.”_
- The receiver must know _exactly when_ to look at the line to read a bit reliably.

If their timings don’t match, even by a tiny amount, the receiver will:
- Sample too early (before the signal settles), or
- Sample too late (after it changed to the next bit).
    

This causes **bit errors**.

### 3.2 Options to synchronize

You can:

1. Use a **separate clock line**
    - Extra wire dedicated to clock signal.
    - Used in some protocols (e.g., SPI).
2. **Embed the clock** into the data signal itself
    - This is where **self-clocking encodings** like Manchester come in.
        

---

## 4. Self-Clocking: The Core Idea

### 4.1 What is self-clocking?

A **self-clocking** signal is one where the **data line itself** carries enough timing information (through transitions) for the receiver to recover the clock.

Key idea:

> Regular, predictable transitions in the signal act like timing “beats” that the receiver can lock onto.

The receiver:
- Watches the line.
- Detects voltage transitions.
- Uses them as reference points to align its internal sampling clock.
    

### 4.2 Why self-clocking is needed

Without self-clocking:
- Long runs of identical bits (e.g., `0000000` or `1111111`) produce no edges.
- No edges = no obvious timing reference.
- Receiver’s clock drifts → it can’t reliably know bit boundaries.

With self-clocking:
- Encodings **guarantee transitions periodically**, regardless of data pattern.
- Receiver constantly recalibrates timing using those transitions.

---

## 5. Manchester Encoding

### 5.1 What is Manchester encoding?

Manchester encoding is a way to encode both **data** and **clock** into a single signal.
Each bit period is split into **two halves**, and there is **always a transition** in the middle.
There are two common conventions; we’ll use the IEEE 802.3 (Ethernet) one:

- `0` → **Low → High** transition in the middle of the bit.
- `1` → **High → Low** transition in the middle of the bit.
    

So for each bit:
- First half = one level.
- Second half = opposite level.
- Middle = guaranteed transition (the “clock tick”).
    

### 5.2 Example

Take a bitstream: `1 0 1 0`

Using Manchester (IEEE convention):

- `1` → High → Low (‾|_ )
- `0` → Low → High ( _\‾ )

So the waveform looks like:

```text
Bits:      1      0      1      0
Manchester:‾|_   _|‾   ‾|_   _|‾
Time →    -- -- -- -- -- -- -- --
           ^     ^     ^     ^
         mid-bit transitions (clock points)
```

- Every bit has a **mid-bit transition**.
- The **direction** of that mid-bit transition encodes the data (0 or 1).

### 5.3 Properties of Manchester

- **Self-clocking**:
    - Because of the guaranteed mid-bit transition, receiver always sees an edge each bit.
    - These edges are used for timing (clock recovery).
        
- **DC-balanced**:
    - Within each bit:
        - Half time high, half time low.
    - Over time, the average voltage tends toward zero → very little DC bias.
- **Simpler to recover clock**, but:
    - Requires **more bandwidth** (more transitions, higher frequency content).
        

---

## 6. How Self-Clocking Works in Manchester

### 6.1 The role of transitions

In Manchester:

- Every bit guarantees **one transition in the middle**.
- Sometimes there may also be a transition between bits (if the next bit requires starting at a different level), but the **mid-bit** one is guaranteed.
    

These transitions:

- Let the receiver know:
    - “A new bit is in progress.”
    - “This transition marks the middle of a bit period.”

The receiver uses these regular transitions as timing references.

### 6.2 Clock recovery (high-level view)

The receiver has:
- An internal clock (oscillator).
- A circuit called a **Phase-Locked Loop (PLL)**.
##### Process:

1. The receiver watches the incoming Manchester signal.
2. It detects **edges** (voltage transitions).
3. For each transition, it compares:
    - When the transition _should_ have occurred (based on its own clock)  
        vs.
    - When it **actually** occurred on the line.
4. The difference is called **phase error**.
5. The PLL uses this error to slightly:
    - Speed up the clock if transitions arrive early (clock is slow).
    - Slow down the clock if transitions arrive late (clock is fast).
6. Over time, it **locks**:
    - The receiver’s clock becomes phase-aligned with the sender’s embedded timing in the signal.

Analogy:

- Two drummers:
    - Sender: plays beats at perfect tempo.
    - Receiver: listens and adjusts his tempo whenever he’s early or late.
- Eventually, both drum in sync → that’s “phase-locked”.
    

Because Manchester guarantees a transition **every bit**, the receiver gets a timing correction opportunity **every bit**, which keeps synchronization tight.

---

## 7. DC Bias and Why It’s a Problem

### 7.1 What is DC bias?

- “DC” = Direct Current → constant voltage.
- **DC bias** = the **average** value of the signal over time is not zero; it’s skewed to one side.

In NRZ:

- Long run of `1`s → signal stays high:
```text
	1 1 1 1 1 1 1
	‾‾‾‾‾‾‾‾‾‾‾‾‾‾
```
    Average voltage ≈ +V (e.g., +5 V).
- Long run of `0`s → signal stays low:
```text
    0 0 0 0 0 0 0
    _____________
```
    Average voltage ≈ 0 V.

So the average (DC component) depends on data pattern → **biased**.

### 7.2 AC coupling and why DC is bad

Many communication systems are **AC-coupled**:

- They use capacitors or transformers in the signal path.
- These components **block DC** (steady voltage) and pass only **changes** (AC components).

If the signal has strong DC bias:

- The constant part gets filtered out.
- The slow variations in level drift toward zero.
- The signal shape at the receiver gets distorted, making correct decoding hard or impossible.

### 7.3 How Manchester helps here

Manchester encoding is **DC-balanced**:

- For each bit:
    - Half the bit is high.
    - Half the bit is low.
- Over time:
    - The average voltage tends toward **zero**.
    - Very little DC component.

Example:

```text
Bits:      1       0       1       0
Manchester:‾|_    _|‾    ‾|_    _|‾
High time:  50%   50%    50%   50%
Low time:   50%   50%    50%   50%
```

This makes Manchester:
- Friendly to AC coupling.
- More robust over certain mediums.

---

## 8. Which Is Faster: NRZ vs Manchester?

### 8.1 What do we mean by “faster”?

Two ways to talk about it:

1. **Bit rate**: bits per second (bps).
2. **Signal bandwidth / transition rate**: how fast the signal must change to carry those bits.

The physical channel (copper cable, fiber, etc.) can only handle frequencies up to some limit. More transitions per second = more bandwidth required.

### 8.2 Transitions per bit
- **NRZ**:
    - Transitions only when data changes.
    - Long runs of 1s or 0s → **no transitions**.
    - Effective transition rate depends on actual data pattern.
- **Manchester**:
    - At least **one transition per bit** (in the middle).
    - Sometimes two (if bit boundaries also cause transitions).
    - So transitions per bit ≈ 1–2, but guaranteed ≥ 1.
        

Result:

> Manchester’s signal has **roughly twice** the fundamental frequency content of NRZ for the same bit rate.

### 8.3 Bandwidth vs bit rate

Assume the channel can only handle transitions up to some frequency `F_max`.

- With **NRZ**:
    - You can push bits at a rate close to `F_max`.
    - Example: `F_max = 10 MHz` ⇒ NRZ bit rate ≈ `10 Mbps`.
- With **Manchester**:
    - Each bit _must_ have a mid-bit transition.
    - To send `N` bits per second, you need about `2N` transitions per second.
    - So with `F_max = 10 MHz`, Manchester bit rate ≈ `5 Mbps`.

So for the **same physical channel**:

> **NRZ can carry roughly twice the data rate of Manchester.**

### 8.4 Trade-off summary

- **NRZ**
    - ✅ Better bandwidth efficiency (higher max bit rate on same channel).
    - ❌ No inherent self-clocking.
    - ❌ DC bias issues.
    - ✅ Good where:
        - Clock is shared or slow.
        - Data patterns are constrained.
        - Link is short or simple.
- **Manchester**
    - ✅ Self-clocking (clock embedded via mid-bit transitions).
    - ✅ DC-balanced (good for AC-coupled links).
    - ❌ Requires ~2× bandwidth for same bit rate.
    - Used historically in:
        - Early Ethernet (10BASE-T).
        - Some RFID and IR communication.

In short:

> Your intuition was correct: **NRZ is “faster”** in the sense that, for the same channel bandwidth, it can carry a higher bit rate than Manchester.  
> Manchester trades raw speed for **synchronization and signal integrity**.

---

## 9. Conceptual Storyline Recap

1. **NRZ encoding**:
    - Map bits directly to high/low voltages.
    - Simple and bandwidth-efficient.
    - But can have long flat sections → no edges → receiver loses timing.
    - DC bias can be a problem.
2. **Need for clock synchronization**:
    - Sender and receiver must agree on _when_ each bit starts/ends.
    - Without edges, the receiver’s clock drifts, causing errors.
3. **Self-clocking**:
    - Design the encoding so the signal itself carries **timing information**.
    - Regular transitions act as clock ticks.
4. **Manchester encoding**:
    - Each bit has a **mid-bit transition**.
    - Direction of that transition encodes the bit (0 or 1).
    - Guarantees transitions → easy clock recovery.
    - DC-balanced → no long-term drift in average voltage.
    - Costs extra bandwidth.
5. **Clock Recovery with PLL (high level)**:
    - Receiver generates its own clock.
    - Watches transitions in the incoming signal.
    - Measures how early/late they are.
    - Slowly adjusts its own clock to match — becomes “phase-locked”.
        

---

If you want to go further from here, the next natural steps are:

- Looking at **NRZI**, **4B/5B**, **8B/10B**, etc.
- Seeing how modern systems keep self-clocking and DC-balance but with _better bandwidth efficiency_ than Manchester.