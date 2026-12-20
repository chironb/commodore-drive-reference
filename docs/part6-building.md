# Part 6: Building on this

- [18. What an adapter must do](#18-what-an-adapter-must-do)
- [19. Notes for programs on the Commodore itself](#19-notes-for-programs-on-the-commodore-itself)
- [20. Testing](#20-testing)

## 18. What an adapter must do

This chapter is a list of requirements for a new USB adapter, such as one built on a Raspberry Pi Pico. It comes from everything above, and from what the ZoomFloppy does well and badly. It does not prescribe a design.

### The wires

- **IEC**: ATN, CLOCK, DATA, RESET, all open collector, with pull-ups on the drive side (the drives have their own). Read each wire back while driving it. SRQ is optional.
- **IEEE-488**: DIO1 to DIO8, DAV, NRFD, NDAC, EOI, ATN, IFC (and REN, SRQ if wanted), all open collector. Bus transceivers made for IEEE-488 (such as the 75160 and 75161) protect the chip and give the right levels for long cables and several devices.
- **Voltage**: the buses are 5 V. A 3.3 V microcontroller needs level shifting or open-collector buffers that tolerate 5 V.
- Being able to read every wire at any moment, separately from driving it, is what makes the checks of [chapter 5](part2-buses.md#things-that-real-drives-do) possible (for example "is anybody listening?").

### What the firmware must offer the PC

From what ZoomBlaster needs **[Code]**:

1. **Standard IEC and IEEE-488**: send bytes with or without ATN, with EOI on the last; read bytes until EOI or a count; report whether the last byte had EOI.
2. **Wire-level access**: read all wires; pull and release single wires; wait (with a time limit) until a wire is pulled or released. Ending a fast serial program needs this ([chapter 4](part2-buses.md#ending-a-fast-program-on-the-serial-bus)).
3. **The s1 fast protocol** on IEC (or any other that the drive programs use), in both directions, by count.
4. **Reset**: of the bus (RESET or IFC), of the drives, and of the adapter's own state, *even while a command hangs*. The ZoomFloppy's control requests do this; an adapter where a hung command blocks everything forces the user to unplug it.
5. **A hello** that reports the firmware version, the bus that was found, and whether an earlier session was cut off.
6. **Time limits on everything**, with a clear "timed out" answer rather than a silent short read.
7. **An "is anybody there?" answer** that is honest on both buses. On IEEE-488, after addressing, look at NRFD and NDAC ([chapter 5](part2-buses.md#things-that-real-drives-do), point 4).

### What to do better than the ZoomFloppy

These habits of the ZoomFloppy shaped every drive program in this document. A new adapter is free to avoid them **[Firmware, Real]**:

- **Do not hold back the last byte of a write.** Send it when it is given. If EOI is needed, let the PC say which byte is the last one. Holding it back until the next write or ATN is why the drive programs need a spare byte at the end.
- **Do not hold NRFD and NDAC after a read.** Release them when the read ends, so the PC can write again without an ATN in between. Then drive programs could talk and listen in turn, which would make protocols such as "read a sector, then the next request" possible on IEEE-488.
- **Make the read timeout a parameter.** 1.3 seconds is long for a byte; a short read with a clear "timeout" status, with a limit that the PC chooses, makes polling cheap.
- **Report "device not present" separately** from "timed out" and from "0 bytes".
- **Handle the IEEE-488 handshake in hardware or with interrupts on all three lines**, so it is never fooled by the order of two reads (the MSD's fault in [chapter 5](part2-buses.md#things-that-real-drives-do) is exactly this kind of bug, on the drive's side).
- **Timestamp-friendly**: a millisecond counter that the PC can read makes timing measurements on real drives (sector gaps, track times) much easier.

### Speed

The drive is almost always the limit, not the adapter: the fast programs here move a whole disk in about a minute on IEEE-488 and two to five minutes on IEC ([Appendix A](appendices.md#a-measured-timings)). The adapter needs to keep up with a drive that talks at full speed: on IEEE-488 a byte every few microseconds while a sector is sent, then a pause while the next is read. Buffering a few sectors in the adapter is plenty.

### Compatibility

To use existing software, an adapter can speak the xum1541's USB protocol ([Appendix E](appendices.md#e-the-zoomfloppy-usb-protocol)). Then OpenCBM, ZoomBlaster and VICE (through a stand-in `opencbm.dll`) work with it unchanged. A protocol of its own can be better, but then each tool needs a new transport layer. In ZoomBlaster that layer is about 175 lines (`transport_libusb.c`), behind an interface of eight functions (`transport.h`).

## 19. Notes for programs on the Commodore itself

A C64, C128, VIC-20 or PET program that talks to drives (such as a command-line shell or a file manager) can use most of this document directly. What changes:

- **The KERNAL does the bus** for you: `LISTEN`, `SECOND`, `CIOUT`, `UNLSN`, `TALK`, `TKSA`, `ACPTR`, `UNTLK` (or `OPEN`, `CHKIN`, `CHROUT` and friends) send exactly the command bytes of [chapter 6](part2-buses.md#command-bytes-under-atn). The status word `ST` reports timeouts and EOI.
- **Recognizing drives** ([chapter 7](part3-drives.md#7-telling-drives-apart)) works the same way, with M-R through the command channel: read $FF40, $FFFE and the greeting. The ROM checksum program runs in the drive just the same, and takes 2 seconds instead of minutes.
- **The traps of M-R** ([chapter 6](part2-buses.md#the-traps-of-m-r)) are the drive's, so they apply on a Commodore too: never 13 bytes, never across a page.
- **The IEEE-488 drive quirks** ([chapter 5](part2-buses.md#things-that-real-drives-do)) are the drive's too. A PET's IEEE-488 code is slower than the ZoomFloppy, so the SFD-1001's "not ready after addressing" problem may never show, but the MSD's fault can, with any fast enough talker.
- **The drive programs** in the listings run unchanged in the drive. Their *other half* (sending track and sector, taking the records) must be written for the computer's bus routines. The IEEE-488 programs use the standard handshake on the drive side, so a PET's standard IEEE-488 routines can read their output as ordinary bytes from a TALKing device. The serial programs use s1, which needs a matching routine on the C64 side (OpenCBM's xu1541 firmware and the ZoomFloppy have one; C64 fast loaders use the same idea).
- **Timing**: on a C64 the VIC-II steals cycles ("bad lines") and interrupts run; the s1 protocol handshakes each bit, so it does not care, but any protocol that counts cycles must blank the screen or avoid bad lines.
- **The DOS's own disk work** (picking sectors, writing the BAM, building REL indexes, [chapters 13 and 14](part4-fast.md#13-files-without-the-dos)) is plain logic on sector images, and is easy to port.
- **Device numbers** can be changed until the drive is reset: on the 1541, 1571 and 2031 by writing $20 + *n* and $40 + *n* to $0077 and $0078 (its LISTEN and TALK addresses), on the 2040 to 8250 the same at $000C and $000D, and on the 1581 and others with the command `U0>` followed by the number as a byte. Change the first drive before switching on the second, so two drives never share a number. **[Code]**

## 20. Testing

Most of what is in this document was found on real drives. But real drives are slow, worn and few. A simulator that is good enough to run the drive's real ROM makes it possible to test every change in minutes, and to test failures that are hard to cause on purpose.

### How ZoomBlaster's simulator is built **[Code]**

- **The adapter**: the ZoomFloppy's original firmware (xum1541, version 8) is compiled for the PC and runs as a coroutine. Every time it touches a pin, the USB port or the watchdog, or asks for a delay, the simulated clock advances (16 MHz, about 4 ticks per register access) and the drive runs up to the same moment. So the tool under test talks to the real firmware.
- **The 1541 and 1571**: a 6502 (documented instructions), both 6522 chips, the head stepper and a spinning disk turned from a `.d64` into GCR, closely enough for the original DOS ROM and for uploaded fast programs. Writing works byte by byte, which is enough for the DOS to format a disk. Of the 1571, only what GCR disks need: both heads, 2 MHz, and "byte ready" in port A; no MFM, no burst mode.
- **The 1581**: the processor, the parts of the 8520 that the DOS uses, and a WD1772 with a turning disk, where every byte arrives when it would. Formatting works. No burst mode.
- **The 2031**: the 1541's simulation with IEEE-488 at $1800, running the real 2031 ROM.
- **The 4040, 8050, 8250, SFD-1001 and MSD**: *models* of their DOS, because their ROMs are larger and the two-processor drives need both. The model answers commands and runs uploaded programs on a 6502 in step with the bus. Its disk controller picks jobs as Commodore's source of it does (QUE and FSNUM), with a sector's data ending 0.8 ms before the next header and 0.3 ms between two jobs. The MSD's model runs its jobs in the timer interrupt and simulates the DOS routines its writer calls, with their time on a disk that turns every 200 ms. It can also *imitate the MSD's handshake fault*, at a chosen rate.
- **The ROMs are not included**: they belong to Commodore. The tests that need them take the file names as arguments; the IEEE-488 model makes do with look-alike ROMs that have the right checksums and the bytes the programs check.

### What to test **[Code]**

- Every command on every drive family, with a good disk, a blank one, a write-protected one, one with errors at chosen sectors (from an error map), and none.
- Jams at chosen moments: the drive freezes for a while, or the adapter is "unplugged", during detection, reading, writing, formatting.
- Ctrl+C at chosen moments.
- The disk after every write: not only the data, but the BAM and the directory, checked by an independent program that walks every file and compares with the BAM (a 40-line Python checker found a bug in the simulator's own DOS model).
- Speed: a test fails if a fast operation takes longer than it should, so a lost optimization is noticed.
- Timing quirks: drives that lose bytes after being addressed, that are slow between blocks, that stop mid-answer.

ZoomBlaster's tests (about 245) take about 50 minutes on two cores; a single family's take a few minutes. They are in `tests/run_tests.py`.

### What a simulator cannot tell you

The simulator only knows what was put into it. These were all found on real drives, *not* in the simulator: the SFD-1001's lost bytes after addressing, its slowness between file blocks, the MSD's handshake fault, the MSD writer's 60 ms need between sectors, the real 8050's best skips, the 1581 that is silent for seconds after power-on. Each was then added to the simulator so it stays fixed. Test on real drives before calling anything done, and keep a log of every bus transfer when you do.
