# Appendices

- [A. Measured timings](#a-measured-timings)
- [B. ROM checksums](#b-rom-checksums)
- [C. Error numbers](#c-error-numbers)
- [D. Image and file formats](#d-image-and-file-formats)
- [E. The ZoomFloppy USB protocol](#e-the-zoomfloppy-usb-protocol)
- [F. Credits and sources](#f-credits-and-sources)

## A. Measured timings

All times are for a **whole disk**, measured with real drives and a ZoomFloppy (firmware 8) unless marked. "Fast" means with the drive programs of this document. Times in minutes:seconds.

### Serial drives

| Drive | Reading, standard | Reading, fast | Writing and checking, fast |
|---|---|---|---|
| 1541-II | 8:09 (Sim) | 2:47 | 5:36 |
| 1571, both sides | 16:06 | 2:47 | 5:47 |
| 1581 (with JiffyDOS) | 35:13 | 5:23 | 12:34 |
| MSD SD-2 | 8:04 | 2:22 | 7:21 |

### IEEE-488 drives

| Drive | Reading, standard | Reading, fast | Writing and checking, standard | Writing and checking, fast |
|---|---|---|---|---|
| 8050 | 4:35 | 0:57 | 17:10 | 2:39 |
| 4040 (DOS 2.0) | 1:35 | 0:25 | 5:58 | 1:31 |
| SFD-1001, both sides | 9:06 | 1:55 | about 34:00 (estimated) | about 5:00 |
| 2031 | 2:37 | 1:11 | about 7:30 (Sim, real ROM) | 2:09 |
| MSD SD-2 on IEEE-488 | — (its DOS keeps stopping) | 1:03 | — | 1:56 (52 s writing, 62 s checking) |

### Single files

| Drive | What | Time |
|---|---|---|
| MSD SD-2 on IEEE-488 | read a 72-block file | 0:11 |
| MSD SD-2 on IEEE-488 | write and check a 72-block file, through the DOS | 1:03 (of which the DOS writing: 36 s) |
| MSD SD-2 on IEEE-488 | write and check a 72-block file, without the DOS ([chapter 13](part4-fast.md#13-files-without-the-dos)) | 0:26 (of which the data: 7 s, BAM and directory: 1.3 s) |

### Other times

| What | Time |
|---|---|
| One turn of the disk (300 rpm) | 200 ms |
| Full format, 1541 | about 1.5 minutes |
| Full format, SFD-1001 | about 2.5 to 3 minutes |
| ROM checksum inside a 1541 (16 KB) | about 2 seconds |
| A stop of the MSD's DOS on IEEE-488 | about 1.3 to 1.6 seconds each |
| ZoomFloppy reset | up to 1.6 seconds |
| Track 18 of an MSD with the fast reader | about 1.7 seconds |
| Best gaps between sectors | see [chapters 11 and 12](part4-fast.md#11-reading) |

## B. ROM checksums

CRC-32 (the common one, polynomial $EDB88320) of the whole ROM range named in [chapter 7](part3-drives.md#step-5-the-exact-rom-by-checksum), with Commodore's part numbers. The checksums come from the [MAME](https://github.com/mamedev/mame) project's descriptions of these drives, by Curt Coder.

| Checksum | ROM |
|---|---|
| 29ae9752 | 325302-01 (1540, 1541) |
| 10b39158 | 325303-01 |
| 9a48d3f0 | 901229-01 |
| b29bab75 | 901229-02 |
| 9126e74a | 901229-03 |
| 102457cd | 901229-04 |
| 361c9f37 | 901229-05 |
| 3a235039 | 901229-06 |
| bc7e4aeb | JiffyDOS 6.01 for the 1541 |
| 22f7757e | 1541 Flash! |
| 1b3ca08d | 251968-01, for the 1541C |
| 2d862d20 | 251968-02, for the 1541C |
| 899fa3c5 | 251968-03, for the 1541-II |
| 57224cde | 325302-01 and 901229-05 (some 1541-II have the same in one chip, 355640-01) |
| dd409902 | JiffyDOS 6.01 for the 1541-II |
| 783575f6 | JiffyDOS 6.01 for the SX-64's drive |
| 5a0c7937 | 315090-01 (1570) |
| 3889b8b8 | 310654-03 (1571) |
| 49cc496d | 310654-04 |
| 5755bae3 | 310654-05 |
| f24efcc4 | 318047-01, for the drive in a C128DCR |
| fe6cac6d | JiffyDOS 6.01 for the 1571 |
| ecc223cd | a 1581 test version from before the drive was sold |
| 113af078 | 318045-01 (1581) |
| a9011b84 | 318045-02 |
| 98873d0f | JiffyDOS 6.01 for the 1581 |
| ee4b893b | 901484-03 (2031) |
| 6a629054 | 901484-05 |
| 25b5eed5 | 901468-06 (2040, 3040, 4040) |
| 9b09ae83 | 901468-07 |
| b7157458 | 901468-11 |
| 02c44ff9 | 901468-12 |
| cbd785b3 | 901468-13 |
| bc4d4872 | 901468-14 |
| b6970533 | 901468-15 |
| 1f5eefb7 | 901468-16 |
| 09a609b9 | 901482-03 (8050, 8250) |
| 1bcf9df9 | 901482-04 |
| 3cbd2756 | 901482-06 |
| c7532d90 | 901482-07 |
| 0073b8b2 | 901887-01 (SFD-1001, 8250LP) |
| de9b6132 | 901888-01 |
| 96e3b209 | DOS 2.7B, for the 8250LP |
| 46cc260f, 88cfd505 | SpeedDOS for the 8250LP |
| 566df630 | 300517-001 (D9060, D9090) |
| 2d758a14 | 300516-002 |
| f0382bc3 | 300517-002 |
| d6a3e88f | 300516-003 |
| 2a9ad4ad | 300517-003 |

Disk controller ROMs (8250 family, see [chapter 7](part3-drives.md#step-5-the-exact-rom-by-checksum)):

| Checksum | ROM | Drives |
|---|---|---|
| f0aa31bd | 251257-02A (upper 1 KB) | 1, SFD-1001 |
| 9e9a9f90 | 901884-01, for Tandon or Matsushita mechanisms | 2 |
| bab998c9 | 901885-04, for Micropolis mechanisms | 2 |
| 2915327a | 901869-01, for MPI mechanisms | 2 |
| 13a24482 | DOS 2.7B (2 KB), 8250LP | 2 |
| 253e760f | SpeedDOS (2 KB), 8250LP | 2 |

When a drive shows a checksum that is not here, it is worth reporting with the drive's model and the chips' labels.

## C. Error numbers

The DOS's status messages are `NN, TEXT,TT,SS`. The common ones (standard Commodore DOS, the same on all these drives):

| Number | Text | Meaning |
|---|---|---|
| 00 | OK | |
| 01 | FILES SCRATCHED | after `S`: the track field says how many |
| 20 | READ ERROR | header not found |
| 21 | READ ERROR | no sync: no disk, or the track is not formatted |
| 22 | READ ERROR | data block missing |
| 23 | READ ERROR | data checksum wrong |
| 24 | READ ERROR | byte decoding error |
| 25 | WRITE ERROR | the sector did not verify after writing |
| 26 | WRITE PROTECT ON | |
| 27 | READ ERROR | header checksum wrong |
| 28 | WRITE ERROR | data block too long |
| 29 | DISK ID MISMATCH | the header belongs to another disk (see [chapter 16](part5-failures.md#the-foreign-id-trap)) |
| 30 to 34 | SYNTAX ERROR | the command was not understood |
| 50 | RECORD NOT PRESENT | REL files: past the last record (also normal when extending a file) |
| 51 | OVERFLOW IN RECORD | REL files: more data than the record length |
| 52 | FILE TOO LARGE | REL files: no room |
| 60 | WRITE FILE OPEN | |
| 61 | FILE NOT OPEN | |
| 62 | FILE NOT FOUND | |
| 63 | FILE EXISTS | |
| 64 | FILE TYPE MISMATCH | |
| 65 | NO BLOCK | the block asked for is in use; the track and sector fields name the next free one |
| 66 | ILLEGAL TRACK OR SECTOR | |
| 67 | ILLEGAL SYSTEM T OR S | |
| 70 | NO CHANNEL | |
| 71 | DIR ERROR | the BAM does not match the disk |
| 72 | DISK FULL | |
| 73 | (the DOS's name) | after a reset or `UI`: the greeting. Otherwise: wrong DOS format (see [chapter 6](part2-buses.md#the-1541s-and-1571s-dos-refuses-to-write-a-disk-of-another-format)) |
| 74 | DRIVE NOT READY | no disk, or no such drive |

Job result codes (from the disk controller, and from the fast programs) are the error number minus 18 for 20 to 29: 1 fine, 2 = 20, 3 = 21, and so on up to 11 = 29. 15 is used for "drive not ready" in error maps.

## D. Image and file formats

### Disk images

An image is every sector of the disk in order: track 1 sector 0, track 1 sector 1, and so on. Optionally one more byte per sector follows: the *error map*, with the codes of [chapter 16](part5-failures.md#error-map-codes).

| Ending | Disk | Sectors | Size | With error map |
|---|---|---|---|---|
| `.d64` | 1541, 2031, 4040, MSD; 35 tracks | 683 | 174,848 | 175,531 |
| `.d71` | 1571, both sides | 1366 | 349,696 | 351,062 |
| `.d81` | 1581 | 3200 | 819,200 | 822,400 |
| `.d80` | 8050 | 2083 | 533,248 | 535,331 |
| `.d82` | 8250, SFD-1001 | 4166 | 1,066,496 | 1,070,662 |
| `.d67` | 2040, 3040 | 690 | 176,640 | 177,330 |

`.d64` files of 40 or 42 tracks also exist, for disks that use the tracks beyond 35. Writing those back needs care: not all drives can step there.

### Single files: PC64 and VICE

The formats `.P00` (PRG), `.S00` (SEQ), `.U00` (USR) and `.R00` (REL) keep the exact Commodore name and, for REL files, the record length. The number in the ending counts up (`.P01`, …) when names collide on the PC. A 26-byte heading comes first, then the file:

| Bytes | Meaning |
|---|---|
| 0 to 7 | `C64File` and a zero byte |
| 8 to 23 | the Commodore name, 16 bytes, filled up with zeros |
| 24 | 0 |
| 25 | the record length (REL files), else 0 |

## E. The ZoomFloppy USB protocol

How a program on the PC talks to a ZoomFloppy with xum1541 firmware versions 7 and 8, as ZoomBlaster uses it. From the firmware's source, by Nate Lawson and others. **[Firmware, Real]**

### Control requests

These go through the USB control channel, which still works when a bulk command hangs.

| Request | Number | Meaning |
|---|---|---|
| INIT ("hello") | 1 | returns 8 bytes: [0] firmware version, [1] capabilities, [2] state: bit 0 = an earlier command was cut off (the hello has reset it), bit 4 = an IEEE-488 drive was found when the adapter started, bit 5 = tape. Seeing an unfinished command, it resets the drives and drops it. Takes up to 1.6 seconds |
| RESET | 2 | resets the drives |
| SHUTDOWN | 3 | "all done": the adapter's light stops blinking |

### Bulk commands

A command is 4 bytes on the bulk OUT pipe: command, then three bytes of arguments. Commands that report something answer with 3 bytes on the bulk IN pipe: 2 ("ready"), then a 16-bit value, low byte first.

| Command | Number | Arguments | What it does |
|---|---|---|---|
| WRITE | 9 | mode, length (16 bits) | sends *length* bytes, which follow on the OUT pipe. Mode: $10 normal, $20 fast (s1); plus 1 = talk (turn around after the command) and 2 = under ATN. Answers with how many were accepted (normal mode) |
| READ | 8 | mode, length (16 bits) | reads up to *length* bytes from the bus; they come on the IN pipe. Mode $10 normal, $20 fast (s1). A normal read ends early at EOI, or after about 1.3 s without a byte on IEEE-488 |
| GET_EOI | 23 | — | was the last byte read the last one (EOI)? |
| POLL | 27 | — | the wires, 1 = pulled: on IEC bit 0 DATA, bit 1 CLOCK, bit 2 ATN; on IEEE-488 bit 0 NDAC, bit 1 NRFD |
| WAIT | 28 | wire, state | waits until the wire is pulled (state 1) or released (0) |
| SET_RELEASE | 29 | set, release | pulls the wires in *set* and releases those in *release* |

The firmware on IEEE-488 holds back the last byte of every write and sends it with EOI before the next ATN, and holds NRFD and NDAC after a read until the next ATN ([chapter 5](part2-buses.md#things-the-zoomfloppy-does)).

## F. Credits and sources

This document was written by **Chiron Bramberger** ([Chiron-Studios](https://www.chiron-studios.com/)), from the work on [ZoomBlaster](https://github.com/chironb/ZoomBlaster).

It stands on the work of many people:

- **OpenCBM**, by Michael Klein, Spiro Trikaliotis, Wolfgang Moser and many others: [github.com/OpenCBM/OpenCBM](https://github.com/OpenCBM/OpenCBM). The fast serial programs in the listings by **Joe Forster/STA** and **Michael Klein** come from it, as does the first table of ROM signatures.
- **The ZoomFloppy and the xum1541 firmware**: **Nate Lawson**, with **Jim Brain** (RETRO Innovations), who makes the ZoomFloppy; IEEE-488 support by **Thomas Winkler**; the fast serial code follows **Till Harbaum**'s xu1541. [ZoomFloppy](https://store.go4retro.com/zoomfloppy/), [source](https://github.com/go4retro/ZoomFloppy).
- **Commodore's source code** of the DOS and of the disk controllers, preserved by **Michael Steil** and **Steve Gray** in [cbmsrc](https://github.com/mist64/cbmsrc): how the 8050, 8250 and SFD-1001 differ inside, how the controller chooses jobs, how REL files are built.
- **MAME** ([github.com/mamedev/mame](https://github.com/mamedev/mame)), where **Curt Coder** described these drives: the checksums of the ROM chips.
- The places of the DOS greetings come from Chiron Bramberger's research for [ChiCLI](https://github.com/chironb/ChiCLI).
- The MSD SD-2 manual, for the MSD's memory and ROM routines.
- [cc65](https://cc65.github.io/), whose ca65 assembler builds the listings.

Commodore's ROMs and documents remain Commodore's. Nothing of them is reproduced here beyond addresses and short byte patterns needed to identify them.
