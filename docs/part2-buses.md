# Part 2: The buses

- [4. IEC serial, as drives really behave](#4-iec-serial-as-drives-really-behave)
- [5. IEEE-488, as drives really behave](#5-ieee-488-as-drives-really-behave)
- [6. Talking to the DOS](#6-talking-to-the-dos)

Both buses carry the same *language*: the same command bytes under ATN, the same channels, the same DOS commands. Only the wires and the handshake differ. So a program can be written once for the language, with a small layer for each bus. That is how ZoomBlaster is built, and it is a good shape for any new tool.

## 4. IEC serial, as drives really behave

### The wires

| Wire | Driven by | Use |
|---|---|---|
| ATN | the computer only | pulled while a command byte is sent |
| CLOCK | whoever talks | the talker's signal |
| DATA | both | the data bits, and the listener's answers |
| RESET | the computer | resets every device |
| SRQ | — | wired on the C64, not used by the drives here |

All wires are *open collector*: anybody can pull a wire low, nobody drives it high. A wire is high only when everybody lets go of it. That is what makes the handshake work: a listener can hold a wire to say "wait", whatever the talker does. Manuals disagree about which level is "true", so this document only says *pulled* (low) and *released* (high).

### How a byte travels, in short

1. The talker releases CLOCK: "ready to send".
2. Each listener releases DATA when it is ready. DATA is high only when *all* listeners are ready.
3. The talker sends 8 bits, lowest first. For each bit it puts the bit on DATA, releases CLOCK to say "valid", and pulls CLOCK again.
4. The listener pulls DATA to say "got the byte" within a millisecond; if nobody does, the talker knows nobody is there.
5. **EOI**: before the last byte, the talker waits longer than usual (about 200 µs) after step 2; a listener that sees this pulls DATA briefly to acknowledge it.

The exact timings are in Commodore's manuals for the VIC-20 and C64 (the "serial bus" timing table) and are not repeated here. In practice every adapter and drive copes with a range around them; the ZoomFloppy's firmware already does this standard protocol, so a tool on the PC side does not have to.

### The drive's side: the 1541's port at $1800

Drive programs read and write the bus through one port. In the 1541, 1571 and their relatives it is port B of the 6522 at $1800 **[Sim, Source]**:

| Bit | Direction | Meaning |
|---|---|---|
| 0 | in | DATA (1 = pulled) |
| 1 | out | DATA (1 = pull it) |
| 2 | in | CLOCK (1 = pulled) |
| 3 | out | CLOCK (1 = pull it) |
| 4 | out | ATN acknowledge. While ATN is pulled and this bit does not match, the *hardware* pulls DATA by itself |
| 5, 6 | in | the device number switches (device 8 + this value) |
| 7 | in | ATN (1 = pulled) |

The ATN acknowledge bit is why a 1541 always answers a command in time, even while its program is busy: the hardware does it. A drive program that wants to keep the bus must keep this bit in step with ATN, or the computer's next command will see DATA pulled by the hardware.

The MSD SD-1 and SD-2 have their serial bus on the ports of their own processor, a Rockwell 6511Q **[Real]**:

| Port | Bits |
|---|---|
| port A ($00), reading | bit 4 DATA, bit 5 CLOCK; 1 = released |
| port C ($02), writing | bit 5 DATA, bit 4 CLOCK; 1 = released |

### Why the serial bus is slow, and the usual fast way

The standard protocol spends most of its time waiting: the drive's DOS was written for safety with several listeners, and the C64 blanks its screen or not, so the margins are wide. A whole 1541 disk takes about 8 minutes at standard speed **[Sim]**.

Every fast loader replaces the protocol with one that uses both CLOCK and DATA, with a program in the drive. The one that the ZoomFloppy's firmware understands, and that this document calls **"s1"**, is Michael Klein's from OpenCBM ([s1.a65](../listings/s1.a65)). In it:

- each bit has its own handshake, so neither side needs exact timing,
- the bits go lowest first,
- 8 bits make a byte, with no byte-level acknowledge,
- ATN plays no part, so the drive program must be ended some other way (see below).

Because each bit is handshaked, s1 works with any drive speed, including the 1571 at 2 MHz and the MSD's 6511Q. ZoomBlaster's MSD version ([s1-msd.a65](../listings/s1-msd.a65)) is s1 with only the port bits changed. **[Real]**

With s1 and a program that reads sectors in the right order, a 1541-II reads a whole disk in 2:47 instead of about 8:09 **[Real; the 8:09 is Sim]**. All measured times are in [Appendix A](appendices.md#a-measured-timings).

### Ending a fast program on the serial bus

A program that speaks s1 does not watch ATN, so the PC must tell it to stop in its own protocol. The convention of OpenCBM's turbo programs: send **track 0**, and the program returns to the DOS. One trap: right after it has taken the last bit of that byte, the drive program is gone, so the last bit's handshake gets no answer. ZoomBlaster sends that last byte bit by bit with the adapter's wire commands, and does not wait for the final answer **[Code, Real]**. See `fast_stop` in ZoomBlaster's `disk_transfer.c`.

## 5. IEEE-488, as drives really behave

### The wires

| Wire | Driven by | Use |
|---|---|---|
| DIO1 to DIO8 | the talker | the data, *inverted*: a pulled wire is a 1 |
| DAV | the talker | "data valid": pulled while the data on DIO is good |
| NRFD | every listener | "not ready for data": a listener holds it until it is ready |
| NDAC | every listener | "not data accepted": a listener holds it until it has taken the byte |
| EOI | the talker | pulled together with DAV on the last byte |
| ATN | the computer | pulled while command bytes are sent |
| IFC | the computer | "interface clear": resets the bus and the drives |
| SRQ, REN | — | not used by these drives |

All of them are open collector too. NRFD is released only when *all* listeners are ready; NDAC is released only when *all* have taken the byte.

### One byte, step by step

1. The talker waits until NRFD is released.
2. It puts the byte on DIO (inverted) and pulls DAV.
3. Each listener pulls NRFD (busy), takes the byte, and releases NDAC.
4. When NDAC is released (everybody has it), the talker releases DAV.
5. Each listener pulls NDAC again, and releases NRFD when it is ready for the next byte.

**If NRFD and NDAC are both released while the talker wants to send, nobody is listening.** The ZoomFloppy's firmware reports "device not present" in that case **[Firmware]**. This rule matters below: a drive's DOS that checks it at the wrong moment decides nobody is there.

### The drive's side

The DOS processor of the 4040, 8050, 8250 and SFD-1001 has the bus on two chips **[Source, Real]**:

| Address | Bits |
|---|---|
| $0200 | data in, inverted |
| $0202 | data out, inverted |
| $0280 | bit 0 ATN acknowledge, bit 1 NDAC (1 = pulled), bit 2 NRFD (1 = released), bit 3 EOI and bit 4 DAV (0 = pulled); reading: bit 6 DAV (1 = released), bit 7 ATN (1 = the computer pulls it) |
| $0282 | bit 6 NDAC and bit 7 NRFD (1 = released) |

The 2031 has them at $1800 (a 6522, like the 1541) **[Source, Sim]**:

| $1800 bit | Meaning |
|---|---|
| 0 | ATN acknowledge (0 = the hardware answers ATN by itself) |
| 1 | NRFD (1 = released) |
| 2 | NDAC (1 = released) |
| 3 | EOI (0 = pulled) |
| 4 | talk: 1 = the drive drives DAV, EOI and the data |
| 6 | DAV (0 = pulled) |
| 7 | ATN (1 = pulled) |

The data is at $1801, inverted.

The MSD's IEEE-488 port is on its processor's ports, as its DOS 2.3 uses them **[Real]**:

| Port | Bits |
|---|---|
| $00 bit 2 | ATN, 1 = the computer pulls it |
| $01 | the data, inverted; $FF lets go of it |
| $02 | bit 0 DAV, bit 1 EOI, bit 2 NRFD, bit 3 NDAC; 1 = released. A bit set to 1 can be read, so each side drives only its own |
| $03 bit 3 | 1 = talking: the drive drives DAV, EOI and the data |

The MSD's port B ($01) also reads and writes the disk. The DOS gives it to the bus with its routine at $FE11 and back to the disk with the one at $FE1A, for each job **[Real]**. A drive program that uses the bus after a disk job must call $FE11 first.

### Things that real drives do

These were all found on real drives, and each cost a lot of time to find. A new tool should expect them.

**1. Some drives are not quite ready right after being addressed.** On a real SFD-1001, among the first five data bytes after LISTEN and the secondary address, bytes whose six lowest bits are all set ($3F, $7F, $BF, $FF) got lost or changed, and $3F, which is also the command byte UNLISTEN, made the drive hang up. **[Real]** A pause of 15 ms after addressing prevents all of it. ZoomBlaster pauses only when such a byte is among the data, so ordinary commands are not slowed down. **[Code]**

**2. A drive is busy for a moment after each block of a file.** When writing a file, the DOS writes a block to the disk when the first byte of the *next* block arrives, and is not ready again right after that. On a real SFD-1001 a $FF at that moment made the rest of the file vanish, and the drive still reported `00, OK`. **[Real]** ZoomBlaster sends the first two bytes of each 254-byte block one at a time, with a pause after each, and waits until NRFD is released before going on **[Code]**.

**3. A busy drive may answer the status channel with nothing, or with the end of an older message.** Read channel 15 again until the answer starts with two digits. **[Real]**

**4. The adapter may claim that a drive answered when nobody is there.** With the ZoomFloppy on IEEE-488, LISTEN to a missing device can still report success. A drive that is there and listening holds NDAC or NRFD, so after addressing, look at those wires. **[Real, Firmware]**

**5. The MSD's DOS stops in the middle of an answer.** This is the big one. After it pulls DAV, the MSD's DOS looks at NRFD and *then* at NDAC, in two separate reads. The ZoomFloppy takes a byte quickly: between the two reads it can pull NRFD (busy with the byte) and release NDAC (taken). So the DOS can see NRFD still released in its first read (before the ZoomFloppy pulled it) and NDAC already released in its second (after the ZoomFloppy took the byte). Together that looks like "both released": it decides that nobody is listening, and stops. **[Real]** The ZoomFloppy already has the byte, but the DOS thinks it was not taken: asked again, it starts with the same byte.

On a real MSD SD-2 these stops happen mostly right after the first byte of an answer, mostly on status messages. Each costs the ZoomFloppy's read timeout, about 1.3 seconds. **[Real]** Two ways around it:

- *Living with it.* When a read ends without EOI and without all the bytes, send UNTALK, TALK again, read one byte and drop it (it is the repeat), and carry on. ZoomBlaster does this for every read from an MSD on IEEE-488 **[Code, Real]**. Memory reads (M-R) are asked for one byte at a time, which always comes through **[Real]**.
- *Avoiding it.* For bulk transfers, put a program into the drive that does the handshake itself, waiting for NDAC alone, as the standard has it ([msdbus.inc](../listings/msdbus.inc)). With it the MSD sends whole disks with no stops at all **[Real]**. See [chapter 10](part4-fast.md#10-how-the-fast-programs-work-in-general).

### Things the ZoomFloppy does

The ZoomFloppy's firmware is used as it is, and it has habits that shape everything a tool does on IEEE-488 **[Firmware, Real]**:

- **It holds back the last byte of every write.** The last byte of a write is kept until the next write or the next ATN, and then sent with EOI. So a drive program that listens for a fixed number of bytes needs one *spare* byte at the end, or the last one never arrives.
- **Its read gives up after about 1.3 seconds** without a byte (20 tries of 65 ms). A read that ends that way returns fewer bytes and no EOI. For a drive program that is still working, that is harmless: nothing was lost, so simply read again.
- **After reading, it holds NRFD and NDAC until the next ATN.** So it cannot write to the bus right after reading from it, only after a command. A drive program that wants data from the PC should therefore *listen first and talk afterwards*, never the other way round, or the PC has to send a command in between.
- **Each written byte waits at most 65 ms** for the listener to take it.
- **A reset takes it up to 1.6 seconds**, during which it says nothing on USB.

How to talk to the ZoomFloppy over USB is in [Appendix E](appendices.md#e-the-zoomfloppy-usb-protocol).

## 6. Talking to the DOS

### Command bytes under ATN

The same on both buses:

| Byte | Meaning |
|---|---|
| $20 + device | LISTEN |
| $3F | UNLISTEN |
| $40 + device | TALK |
| $5F | UNTALK |
| $60 + channel | secondary address: data on this channel |
| $E0 + channel | CLOSE this channel |
| $F0 + channel | OPEN this channel; the name follows as data |

Typical sequences:

- *Send a command*: LISTEN, $6F, the command as data, UNLISTEN.
- *Read the status*: TALK, $6F, read until EOI, UNTALK.
- *Open a file*: LISTEN, $F0 + channel, the name, UNLISTEN.
- *Read from it*: TALK, $60 + channel, read until EOI, UNTALK.
- *Close it*: LISTEN, $E0 + channel, UNLISTEN.

### Commands this document uses

| Command | Meaning |
|---|---|
| `I0` | Initialize drive 0: read the BAM and the disk ID again |
| `UI` | A gentle reset that keeps the device number. The drive answers with its 73 message, which names the DOS |
| `U1:ch dr tr se` | Read a sector into the buffer of channel *ch* ("block read") |
| `U2:ch dr tr se` | Write the buffer of channel *ch* to a sector ("block write"), with the DOS's check |
| `B-P:ch pos` | Set the position in the buffer of channel *ch* |
| `#` (as a file name) | Open a direct-access channel with a buffer of its own |
| `N0:NAME,ID` | Format (full). Without `,ID`: quick format, only a new directory, needs a disk that was formatted before |
| `S0:NAME` | Delete ("scratch") files |
| `R0:NEW=OLD` | Rename a file |
| `V0` | Validate: rebuild the BAM from the files |
| `M-R lo hi n` | Read *n* bytes of the drive's memory; the answer comes on channel 15 |
| `M-W lo hi n data` | Write *n* bytes into the drive's memory |
| `M-E lo hi` | Run code at that address (it ends with RTS) |
| `U0>M1` | 1571 only: use both sides |
| `U3`, `U4` | Jump to $0500 and $0503: how OpenCBM's turbo programs are started |

### The traps of M-R

Reading the drive's memory is how a tool finds out what drive it has, checks the ROM before using its routines, and reads results. It has traps **[Real, Sim]**:

- **Never ask for exactly 13 bytes.** The DOS takes a 13 at the end of a command for its carriage return, drops it, and sends one byte and a CR instead. Ask for 12 and then 1.
- **Never cross the end of a page.** The 1541's and 2031's DOS go back to the start of the same page.
- **The oldest DOS versions give one byte each time**, however many are asked for. Asking for one byte at a time always works.
- **M-W takes at most about 32 bytes at once** comfortably; ZoomBlaster sends 32 at a time.

### Reading the status

A status message is `NN, TEXT,TT,SS` and a carriage return. Read until EOI. Treat anything that does not start with two digits as "not ready yet" and ask again ([chapter 5](#things-that-real-drives-do), point 3). The common numbers are in [Appendix C](appendices.md#c-error-numbers).

### How long to wait

A drive can be silent for a long time and still be fine **[Real, Sim]**:

| Situation | Silent for |
|---|---|
| A 1541 looking for one missing sector on track 35 | up to 21 seconds (Sim, with the real DOS) |
| A 1581 just switched on, with an unformatted disk | more than 7 seconds: it looks for a boot program first (Real) |
| A full format: 1541 | about 1.5 minutes (Real) |
| A full format: SFD-1001 | about 2.5 minutes (Real) |

ZoomBlaster waits 5 seconds for short answers, 30 seconds for anything that touches the disk, 15 seconds for a 1581 that may just have been switched on, and 10 minutes for a full format. Being impatient during a format would ruin the disk. **[Code]**

### The 1541's and 1571's DOS refuses to write a disk "of another format"

Byte 2 of a 1541 disk's BAM (track 18 sector 0) names the disk format, normally `A`. The DOS keeps a copy of it at $0101 after reading the BAM. If it is not `A`, the 1541 and 1571 refuse to write to the disk, with error 73. When a whole image is written, that check is pointless, because the BAM is replaced too. Writing `A` to $0101 (with M-W) before writing avoids it **[Code, Sim]**.

### The 2040, 3040 and 4040 write their BAM on every close

Their DOS writes its copy of the BAM (track 18 sector 0) to the disk whenever a direct-access channel is closed, changed or not. Later DOS versions write it only when it changed. After a whole image has been written sector by sector, that copy still belongs to the *old* disk, and closing the channel puts it back over the new one. Send `I0` *before* closing: it lets go of the channel without writing anything, and reads the new BAM from the disk. **[Real]**
