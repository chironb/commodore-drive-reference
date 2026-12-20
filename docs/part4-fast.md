# Part 4: Doing it fast

- [10. How the fast programs work in general](#10-how-the-fast-programs-work-in-general)
- [11. Reading](#11-reading)
- [12. Writing](#12-writing)
- [13. Files without the DOS](#13-files-without-the-dos)
- [14. REL files](#14-rel-files)
- [15. The program listings](#15-the-program-listings)

## 10. How the fast programs work in general

Every Commodore drive is a computer with its own processor, memory and ROM. Its DOS is slow, but its hardware is not. The fast way is always the same:

1. **Check** that the drive's ROM is the one the program expects.
2. **Load** a small program into a free part of the drive's memory with M-W.
3. **Start** it with M-E (or `U3`/`U4`, which jump to $0500/$0503).
4. **Talk** to it in a protocol of its own, which skips the DOS's slow parts.
5. **End** it so that the DOS works normally afterwards.

### Check the ROM before you use it

Most fast programs call routines in the ROM or use the DOS's variables. Those are only where the program expects them in the ROM versions it was written for. Before loading a program, read the bytes at each address it relies on and compare them with what they should be. If any differ, use the standard way instead; it is slower, but it works with every ROM. **[Code, Real]**

ZoomBlaster keeps a list of address and bytes for each program family; for example, for the MSD's DOS 2.3, nine short pieces of the routines that its writer calls, and the code that the DOS's own ID check runs. This is cheap (a few short M-Rs, remember the page and 13-byte rules of [chapter 6](part2-buses.md#the-traps-of-m-r)) and it means an unknown ROM never crashes. The exact lists are in ZoomBlaster's `disk_transfer.c` and `file_writer.c`; the addresses are in [chapter 9](part3-drives.md#9-the-dos-from-the-inside).

### Where the programs go

| Drive | Program | Byte mover | Started with |
|---|---|---|---|
| 1541, 1571 (sectors) | $0500 | $0700 | `U4:` |
| 1541, 1571, 1581 (files) | $0500 | $0680 | `U4:` |
| 1581 (sectors) | $0500 | $0700 | `U4:` (read, at $0503) or `U3:` (write, at $0500) |
| MSD on IEC (sectors) | $4800 | $4D00 | M-E $4800; drive number at $4803 |
| MSD on IEC (files) | $4D6C | $4D00 | M-E $4D6C; the free buffer's page at $4D6F |
| 4040, 8050, 8250, SFD-1001 | $1100 (DOS buffer 0) | — | M-E $1100; parameters at $1103 on |
| 2031 | $0300 (buffer 0) | — | M-E $0300; parameters at $0306 on |
| MSD on IEEE-488 | $4800 | — | M-E $4800; parameters at $4803 on |

**[Code, Real]**. On IEEE-488 the program does its own handshake, so it needs no separate byte mover.

### The shape of the fast IEEE-488 programs

The ZoomFloppy cannot write to the bus right after reading from it ([chapter 5](part2-buses.md#things-the-zoomfloppy-does)). So each IEEE-488 program goes in **one direction at a time**: it gets everything it needs *before* it starts (from M-W into its parameter bytes), and then only talks (reading) or only listens (writing). A writer talks once at the very end, to report. **[Firmware, Real]**

Parameters, at the program's start address + 3 (the first three bytes are a `jmp start`):

| Offset | Meaning |
|---|---|
| +3 | drive (0 or 1) |
| +4, +5 | where the DOS keeps this drive's disk ID (dual-processor drives) |
| +6 | first track |
| +7 | last track |
| +8 | skip: from one sector to the next asked for |
| +9 to +24 | the zones: 8 pairs of *last track, sectors per track* |
| +25 | (2031 and MSD) how many sectors further the next track starts |

**ATN ends every program at once**: each wait loop also looks at ATN. To stop one, the PC sends a command byte, such as UNTALK, which the DOS ignores. Then the program cleans up and returns to the DOS. **[Real]**

### Doing the handshake yourself

On the dual-processor drives and the 2031, the programs use the DOS's own handshake (from its TALK and LISTEN code), without the DOS's search for the next byte. On the MSD, the handshake is ZoomBlaster's own, because the DOS's has the fault described in [chapter 5](part2-buses.md#things-that-real-drives-do) **[Real]**. The rules for doing it right with the ZoomFloppy:

- **Talking**: wait for NRFD released; put the byte out (inverted) and pull DAV; wait until **NDAC alone** is released; release DAV; wait until NDAC is pulled again. Never decide "nobody is listening" from two separate reads of NRFD and NDAC.
- **Starting to talk**: after the ZoomFloppy has been sending, NRFD and NDAC are both released, which looks like "byte taken". So after switching to talk, first wait until the ZoomFloppy pulls NDAC (it has started listening). **[Real]**
- **Listening**: hold NRFD and NDAC pulled while not ready; release NRFD only while actually waiting for a byte, so the ZoomFloppy never offers one while the drive is busy with something else; on DAV, pull NRFD, take the byte, release NDAC; on DAV released, pull NDAC again. **[Real]**
- **The last byte**: the ZoomFloppy keeps back the last byte of each write until the next one, so the PC sends one spare byte that the drive never takes. **[Firmware, Real]**
- **With interrupts off** while talking or listening. On the single-processor drives this also keeps the DOS's disk jobs from running in the middle of a byte.

The MSD versions are in [msdbus.inc](../listings/msdbus.inc): 60 lines, the clearest place to see all of this.

### Ending cleanly

A program must leave the drive as the DOS expects it:

- the bus lines released, the talk/listen direction as before, interrupts as before,
- on the MSD, port B given back to the bus, and buffer 7 converted back from GCR if a write left it in GCR (see [chapter 9](part3-drives.md#the-msd-sd-1-and-sd-2)),
- the DOS's timer variables as the DOS's own jobs leave them,
- anything the DOS keeps in a buffer the program used, read again: after the 2031 programs, `I0`, because buffer 4 held the BAM; after writing on the 2031 or MSD, `I0`, so the DOS reads the new BAM. **[Real]**

When something goes wrong while a program runs, often only a reset ends it. That is why every wait must have a time limit ([chapter 16](part5-failures.md#16-failures-and-recovery)).

## 11. Reading

### What decides the speed

A disk turns five times a second (300 rpm), so one turn takes **200 ms** **[Source]**. A track of 21 sectors passes in 200 ms, about 9.5 ms per sector. If the drive asks for sector 5 just after sector 5 has passed, it waits almost a whole turn. Reading a track in sector order 0, 1, 2… usually costs one turn *per sector*. The whole art is to ask for each sector just before it arrives.

How long a drive needs between two sectors (to decode one, send it, and be ready again) decides how many sectors to skip:

> skip = ceil(time between two sectors × sectors on this track / 200 ms)

Then read sector 0, skip, 2·skip, … and then 1, 1+skip, …, until all are read. With the right skip, a whole track takes *skip* turns.

### Serial drives (1541, 1571, MSD on IEC)

OpenCBM's turbo programs read one sector per request: the PC sends track and sector (2 bytes with s1), the drive answers with a status byte and 256 bytes. Track 0 ends the program. **[Real]** The PC chooses the order. Measured needs between two sectors with the fast programs **[Sim, with margin]**:

| Drive | Reading | Writing |
|---|---|---|
| 1541 | about 186 ms | about 186 ms |
| 1571 (2 MHz) | about 110 ms | about 120 ms |
| 1581 | — (the whole track is in its memory: skip 1) | — |

At standard speed, through the DOS: interleave 10 for reading and 14 for writing on the serial drives worked best **[Sim]**.

**Tuning while reading.** Measure the time of each track. If it took longer than the plan (more than 20 ms per sector over the expected time), sectors are being missed by a little: make the gap one sector longer for the next track. If even the longest gap misses, fall back to "three sectors further, one turn later", which works with any drive. **[Code, Real]**

### The IEEE-488 drives with two processors (4040, 8050, 8250, SFD-1001)

Here the drive itself can do the ordering, because its disk controller chooses among waiting jobs by itself ([chapter 9](part3-drives.md#drives-with-two-processors-4040-8050-8250-sfd-1001)). The program ([fastieee.a65](../listings/fastieee.a65)):

1. Uses nine buffers (3 to 11) and keeps a read job waiting in each: the sectors of the current track, queued *skip* apart, then the next track's.
2. Copies the drive's disk ID into each job header.
3. Sends each sector as soon as its job is done: track, sector, the job's answer (1 = fine), 256 bytes.
4. Gives the buffer the next sector at once.
5. Sends each track whole, in any order of its sectors, and the tracks in order.

The PC simply reads 259-byte records, checks that each belongs to the expected track and has not been seen yet, and puts it into place. **[Real]** A skip of **3** for reading and **2** for writing was best on a real 8050 **[Real]**. With this, an 8050 disk reads in 0:57 instead of 4:35, and a full SFD-1001 disk in 1:55 instead of 9:06 **[Real]**.

**Dead tracks.** "No sync" (error 21 for the track, code 3 for the sector) means the drive found nothing at all on the track. Each such sector costs the drive many seconds of searching (about ten, at standard speed). After three no-sync answers on a track and not one good sector, mark the rest of the track the same way without asking. **[Real]**

### The single-processor IEEE-488 drives (2031, MSD on IEEE-488)

Their disk jobs run in the timer interrupt, one at a time, and a read job waits for its own sector to come round. So the program ([fast2031.a65](../listings/fast2031.a65), [fastmsdi.a65](../listings/fastmsdi.a65)) asks for **one sector at a time**, always the first one not yet read that is at least *skip* sectors after the last one: the one that will come round just after the last one has been decoded and sent. **[Real]**

- While it sends a sector, interrupts are off, so the PC gets a whole sector or nothing yet; the ZoomFloppy's 1.3-second timeout then simply means "wait again".
- A sector that reads wrong gets two more goes first, as the DOS would give it.
- The next track's first sector is chosen a few sectors (*turn*, 4) further than the last one, to allow for the step.
- Skip 8 is used on both drives. A 2031 disk reads in 1:11 instead of 2:37, an MSD disk on IEEE-488 in 1:03 **[Real]**.

The MSD's program uses buffer 7 ($4700), so no file may be open while it runs, and it needs port B back from the disk after each job (the DOS's $FE11) **[Real]**.

### Reading single sectors fast

Files are read sector by sector, following their chains. With the drives that have a fast sector reader (serial drives, 1581), use it per sector. On the MSD on IEEE-488, where each DOS answer risks a stop of 1.3 seconds, it is faster to read the **whole track** around a wanted sector with the track reader and keep the rest for later: a 72-block file then reads in 11 seconds **[Real]**.

## 12. Writing

### What the DOS does, and what is worth leaving out

When the DOS writes a sector (U2, or a write job), it writes it when it comes round, and then **reads it back on the next turn** to check it. That check costs one whole turn of the disk per sector: 200 ms. For a 683-sector disk that alone is over two minutes, and the 8050 family waits even longer. **[Source, Real]**

The fast writers leave out that read-back. Instead, the PC reads the whole disk back at the end with the fast reader and compares it. Sectors that do not match are written again the standard way (with the DOS's check) and compared again. **[Code, Real]** This is safer than the DOS's check, because it also catches data that was damaged on the way.

### The dual-processor IEEE-488 drives

[fastieeew.a65](../listings/fastieeew.a65) listens for records: track, sector, 256 bytes. Each goes into a free buffer with a write job ($90 + drive); the controller writes them in the order they come round, nine jobs at a time. While no buffer is free, NRFD stays pulled and the PC waits. Track 0 ends the records (followed by a spare byte for the ZoomFloppy). Then the drive talks once: how many jobs did not say "fine" (at most 48 are kept), whether there were more, and for each: track, sector, the job's answer. After "write protect on" (8) nothing more is written; the rest is taken and dropped, so the PC can finish. **[Real]**

The PC sends each track's sectors *skip* apart (0, skip, 2·skip, …, then 1, 1+skip, …), so the waiting jobs are spread round the track. Skip 2 was best on a real 8050. Writing and checking an 8050 disk takes 2:39 instead of 17:10, a 4040 disk 1:31 instead of 5:58, an SFD-1001 disk about 5 minutes instead of an estimated 34. **[Real]**

### The single-processor drives: 2031 and MSD

These do one job at a time, so the PC chooses the order, as for reading: the first sector not yet written that is at least *skip* after the last one.

- **2031** ([fast2031w.a65](../listings/fast2031w.a65)): each sector goes into buffer 3 and is written by an *execute* job ($E0) for buffer 2, whose code calls the DOS's own routines: checksum, GCR, find the header, write; and ends the job without the read-back ([chapter 9](part3-drives.md#drives-with-one-processor-1541-2031)). Skip 8. Writing and checking: 2:09 **[Real]**.
- **MSD** ([fastmsdiw.a65](../listings/fastmsdiw.a65)): the DOS's write job runs inside the interrupt with no way to leave out the read-back, so the program does the job's work itself, with interrupts off, calling the DOS's routines in the same order as its write job: motor, seek, port B to the disk, read any header (to know a disk is there), the disk ID check, write protect, checksum, GCR, find the header and write. **[Real]**

The MSD writer needs about **60 ms between two sectors**: on a real SD-2, 63 ms apart works, 57 ms does not. So its skip depends on the track: ceil(63 ms × sectors / 200 ms), which is 7 on tracks 1 to 17 and 6 elsewhere. With it, a whole disk is written in 52 seconds and checked in 62. **[Real]**

**One bug worth knowing about**: after its final report, the MSD writer must jump to its clean-up and return, not fall through into its write routine. A version that fell through rewrote the last sector from a GCR buffer and left the drive busy. It looked exactly like a fault of the DOS. **[Real]**

### Serial drives

OpenCBM's turbo writers take track, sector and 256 bytes, and answer with a status byte (0 = fine, or the DOS error). They use the drive's own disk routines. **[Real]** For the 1571 one instruction had to be corrected: `ora $20` should be `ora #$20` (switch to 2 MHz) **[Real]**. A 1541-II disk is written and checked in 5:36, a 1571 disk in 5:47, a 1581 disk in 12:34, an MSD disk on IEC in 7:21 **[Real]**.

### Standard speed on IEEE-488

Without a fast program, each sector costs a U2 with its read-back. The best gap between sectors cannot be judged as for reading, because of the read-back. ZoomBlaster tries 150, 165 and 180 ms on the first three tracks and uses the fastest for the rest. A real SFD-1001 needs more than 110 ms between two sectors for writing and more than 96 ms for reading. **[Real]**

## 13. Files without the DOS

The DOS writes a file one sector at a time, each with its read-back. On most drives a small program in the drive can still feed the bytes faster *to the DOS*, and let the DOS do the disk work:

- **1541, 1571, 1581**: OpenCBM's `turbowrite` of libcbmcopy (here [filewrite1541.a65](../listings/filewrite1541.a65) and its siblings) take the file in blocks and hand them to the DOS's own routines. In the 1571 version one instruction (`jsr $9600`, to find the sector) can be left out, which makes it faster. **[Real]**
- **MSD on IEC** ([filewritemsd.a65](../listings/filewritemsd.a65)): the PC opens the file as usual on channel 1; the program takes each block whole into a free buffer, then hands it to the DOS byte by byte through the same ROM routines the MSD uses for listening (find the channel, put the byte in). If the DOS meets an error, it lets go of both wires between blocks, so the PC notices at once. **[Real]**

But on the MSD on IEEE-488 that is not enough: the DOS itself is slow, at about 36 seconds for a 72-block file, and every answer from it risks a stop. So there, ZoomBlaster does **the DOS's own work**: it decides where the file goes, writes the data with the fast writer, and then writes the BAM and the directory entry itself. **[Real]**

### The steps

1. **Read the BAM and the directory** (on the MSD, the whole track 18 with the fast reader). Check that the BAM looks as expected: bytes 0 and 1 are 18, 1, and byte 2 is `A`. If not, let the DOS do it.
2. **Check the name and the space.** A file of the same name already there: error 63, "file exists". Not enough free blocks (on all tracks but 18): error 72, "disk full". The disk name and the free blocks come from the same BAM, so no slow directory listing is needed.
3. **Find a directory entry**: the first entry with type 0 in the chain from 18/1. If all are used, take a new directory sector on track 18 (3 sectors after the last one), mark it used in the BAM, link the last sector to it, and fill it with zeros and the link 0, $FF.
4. **Pick the data sectors** the way a 1541 does ([chapter 8](part3-drives.md#how-the-1541-dos-picks-sectors)), and mark them used in the BAM: clear their bits and lower the track's free count.
5. **Build the sectors**: each links to the next; the last one has 0 and (bytes in it + 1).
6. **Write the data sectors** with the fast writer.
7. **Only then write the BAM and the directory sector(s)**, in a second, short run of the writer.
8. **Send `I0`**, so the DOS forgets its own copy of the BAM and reads the new one.
9. **Read the file back** and compare it, as always.

### Why this order

If anything goes wrong before step 7, the disk is exactly as it was: the new data sits in sectors that the BAM still calls free, and no directory entry points to them. If the writer jams during step 6, the PC can reset the drive and let the DOS write the file the slow way instead. Only a failure in the middle of step 7 can leave the disk in between, and even then the worst case is a few blocks marked used with no file in them, which `V0` (validate) repairs. **[Code]**

If a file of the same name is to be replaced, let the DOS delete the old one first (`S0:NAME`); the real DOS frees its sectors in the BAM and writes the BAM. **[Real on the MSD with the DOS]**

### What it gains

On a real MSD SD-2 on IEEE-488, the 72-block file went from 1:03 to 26 seconds, including reading it back: the data itself in 7.1 seconds instead of 36, the BAM and directory in 1.3 seconds. **[Real]**

### A file that was cut off

If writing stops in the middle (Ctrl+C, a jam), something may be on the disk. If the drive had closed the file, the DOS can delete it normally. If not, deleting would follow the file's chain beyond its end and could free sectors of other files, so then only clear its directory entry and send `I0` so the DOS forgets its BAM. Let Ctrl+C take effect only between two blocks. **[Code]**

## 14. REL files

The DOS is very slow at making REL files: a 1541 needs about **5 minutes for 50 KB**. But the result can be built much faster, with the same contents as the DOS would make:

1. Have the DOS write **two ordinary files**, which is fast (with the fast file writer): one with the records, and a small one with as many blocks as the index will need. That way the DOS still decides which blocks to use, and keeps the BAM right.
2. Read where both files' sectors are.
3. **Write the index** (the side sectors, and the super side sector if the drive uses one) into the blocks of the small file, as described in [chapter 8](part3-drives.md#rel-files).
4. **Change the directory**: the records' entry becomes type REL ($84), with the first side sector in bytes 21 and 22 and the record length in byte 23, and the block count of both files together; the small file's entry is cleared.

Details that matter **[Code, Real for the DOS's acceptance]**:

- Fill the last block with empty records ($FF, then zeros), as the DOS does.
- If the records exactly fill their last block, the DOS reserves one block more than it uses. So write the records' file one byte short, and add that last byte when joining.
- Compare the records *before* the index is written, while the file is still ordinary.
- Point the directory to the index only after the index is written.
- Some drives need one block more than the records and index, so check for space with one extra.

The index needs (blocks of records + 119) / 120 side sectors, plus one super side sector where it is used. Whether the drive uses one: the 1581 always; DOS 2.7 if the byte at $43A4 is 0; others never ([chapter 8](part3-drives.md#rel-files)).

**On the PC side**, a REL file needs its record length, which an ordinary file on a PC cannot hold. The PC64/VICE format `.R00` (and `.P00`, `.S00`, `.U00` for the other types) has a heading with the exact Commodore name and the record length ([Appendix D](appendices.md#d-image-and-file-formats)).

## 15. The program listings

All drive programs that this document mentions are in the [listings](../listings) folder, as they are in ZoomBlaster. Each starts with a comment that says how it is used. They assemble with **ca65** from [cc65](https://cc65.github.io/), with `--feature labels_without_colons --feature pc_assignment --feature loose_char_term`, and link with `ld65 --target none`.

| File | Drive | What it does | Origin and license |
|---|---|---|---|
| [s1.a65](../listings/s1.a65) | 1541, 1571 | moves bytes the fast serial way ("s1") | OpenCBM, Michael Klein, BSD-style |
| [s1w.a65](../listings/s1w.a65) | 1541, 1571 | the same, for the file writers | OpenCBM, Michael Klein, BSD-style |
| [s1-1581.a65](../listings/s1-1581.a65), [s1w-1581.a65](../listings/s1w-1581.a65) | 1581 | the same for the 1581 (sectors at $0300 instead of $3000) | OpenCBM, Michael Klein, BSD-style; changes marked |
| [turboread1541.a65](../listings/turboread1541.a65), [turbowrite1541.a65](../listings/turbowrite1541.a65) | 1541 | read and write sectors | OpenCBM, Joe Forster/STA, BSD-style |
| [turboread1571.a65](../listings/turboread1571.a65), [turbowrite1571.a65](../listings/turbowrite1571.a65) | 1571 | read and write sectors (one instruction corrected) | OpenCBM, Joe Forster/STA, BSD-style |
| [filewrite1541.a65](../listings/filewrite1541.a65), [filewrite1571.a65](../listings/filewrite1571.a65), [filewrite1581.a65](../listings/filewrite1581.a65) | 1541, 1571, 1581 | feed a file to the DOS quickly | OpenCBM (libcbmcopy's turbowrite), Joe Forster/STA, BSD-style |
| [fast1581.a65](../listings/fast1581.a65) | 1581 | reads and writes sectors, straight from the disk when the track cache refuses | ZoomBlaster, GPL-2.0-or-later |
| [s1-msd.a65](../listings/s1-msd.a65) | MSD on IEC | s1 on the MSD's ports | ZoomBlaster, GPL-2.0-or-later |
| [fastmsd.a65](../listings/fastmsd.a65), [fastmsdw.a65](../listings/fastmsdw.a65) | MSD on IEC | read and write sectors through the DOS's job queue | ZoomBlaster, GPL-2.0-or-later |
| [filewritemsd.a65](../listings/filewritemsd.a65) | MSD on IEC | feeds a file to the DOS quickly | ZoomBlaster, GPL-2.0-or-later |
| [msdtest.a65](../listings/msdtest.a65) | MSD on IEC | tests fast transfer both ways | ZoomBlaster, GPL-2.0-or-later |
| [msdbus.inc](../listings/msdbus.inc) | MSD on IEEE-488 | talk, listen, send and get with a correct handshake | ZoomBlaster, GPL-2.0-or-later |
| [fastmsdi.a65](../listings/fastmsdi.a65), [fastmsdiw.a65](../listings/fastmsdiw.a65) | MSD on IEEE-488 | read and write whole disks (or chosen sectors) | ZoomBlaster, GPL-2.0-or-later |
| [msdieeetest.a65](../listings/msdieeetest.a65) | MSD on IEEE-488 | tests the handshake both ways | ZoomBlaster, GPL-2.0-or-later |
| [fastieee.a65](../listings/fastieee.a65), [fastieeew.a65](../listings/fastieeew.a65) | 4040 (DOS 2.0), 8050, 8250, SFD-1001 | read and write whole disks with nine jobs at once | ZoomBlaster, GPL-2.0-or-later |
| [ieeetest.a65](../listings/ieeetest.a65) | 2040 to SFD-1001 | measures how fast the drive can send | ZoomBlaster, GPL-2.0-or-later |
| [fast2031.a65](../listings/fast2031.a65), [fast2031w.a65](../listings/fast2031w.a65) | 2031 | read and write whole disks | ZoomBlaster, GPL-2.0-or-later |
| [romcheck.a65](../listings/romcheck.a65) | every drive, and the 8250/SFD-1001 controller | CRC-32 of a piece of ROM, inside the drive | ZoomBlaster, GPL-2.0-or-later |

The ROM versions each program was checked with are in [chapter 9](part3-drives.md#9-the-dos-from-the-inside). To use one of them elsewhere, keep its license note, and check the ROM bytes it relies on as [chapter 10](#check-the-rom-before-you-use-it) describes.
