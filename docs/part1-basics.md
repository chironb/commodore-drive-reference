# Part 1: The basics

- [1. About this document](#1-about-this-document)
- [2. Words used](#2-words-used)
- [3. The drive families at a glance](#3-the-drive-families-at-a-glance)

## 1. About this document

This is a reference for people who write software or build hardware that talks to Commodore disk drives:

- tools on a PC that copy disks and files through an adapter such as the ZoomFloppy,
- new adapters, such as one built on a Raspberry Pi Pico,
- programs on a Commodore 64 or a PET that talk to drives directly,
- emulators that use real drives,
- people and coding agents who want to do any of this in their own way.

It is not a guide to one program. Everything here was learned while building [ZoomBlaster](https://github.com/chironb/ZoomBlaster), a replacement for OpenCBM's tools with the ZoomFloppy, and it was checked against real drives wherever possible. But the point is the knowledge, not ZoomBlaster. Take what is useful and write your own code.

### How sure is each statement?

Each important statement has a mark that says where it comes from:

| Mark | Meaning |
|---|---|
| **[Real]** | Measured or seen on a real drive. |
| **[Sim]** | Seen in ZoomBlaster's simulator. Some simulated drives run Commodore's real DOS ROM (1541, 1571, 1581, 2031); the IEEE-488 drives with two processors and the MSD are models. |
| **[Source]** | From Commodore's own source code (preserved in [cbmsrc](https://github.com/mist64/cbmsrc)), from the drive's ROM, or from a manual. |
| **[Firmware]** | From the source code of the ZoomFloppy's firmware (xum1541, version 8). |
| **[Code]** | What ZoomBlaster does. It works in its tests, and where noted on real drives, but nobody claims it is the only way. |

Statements without a mark are common knowledge about these drives, or follow directly from the ones around them.

### What is not here

- Commodore's ROM code. Routines in the ROM are named by their address and by what they do, and how to call them. That is enough to use them. A disassembly is not reproduced.
- Tape drives, parallel cables and drive modifications. They were out of scope.
- Fast loaders for the C64 itself, as in games. The fast transfers described here are between a drive and an adapter, but the same ideas apply.

### Where the code is

The drive programs that this document talks about are in the [listings](../listings) folder, with their original license notes. Most are ZoomBlaster's own (GPL version 2 or later). Some come from OpenCBM, by Joe Forster/STA and Michael Klein, under OpenCBM's BSD-style license. See [chapter 15](part4-fast.md#15-the-program-listings).

## 2. Words used

Each word is explained here once. The chapters use them freely.

| Word | Meaning |
|---|---|
| **Drive, device, unit** | A *device* is one box on the bus, with a device number (usually 8 to 11). Some devices hold two *drives* (or *units*), numbered 0 and 1: the 4040, 8050, 8250 and MSD SD-2. |
| **DOS** | The program in the drive's ROM that understands commands, files and disks. Commodore numbered the versions: DOS 1 (2040, 3040), 2.0 (early 4040), 2.1 (later 4040), 2.5 (8050), 2.6 (1541, 2031), 2.7 (8250, SFD-1001), 3.0 (1571), 10 (1581). The MSD SD-1 and SD-2 have their own DOS 2.3. |
| **IEC, serial bus** | The bus of the VIC-20, C64, C128 and their drives: three signal wires (ATN, CLOCK, DATA) plus RESET. Slow, but cheap. |
| **IEEE-488** | The parallel bus of the PET and CBM computers and their drives (2031, 2040, 3040, 4040, 8050, 8250, SFD-1001, and the MSD on its second port). Eight data wires and a three-wire handshake. |
| **ATN** | "Attention". The computer pulls it to send *commands* (who should listen or talk) instead of data. Both buses have it. |
| **DAV, NRFD, NDAC** | The IEEE-488 handshake. The talker sets the data and pulls DAV ("data valid"). Listeners hold NRFD ("not ready for data") until they are ready, and hold NDAC ("not data accepted") until they have taken the byte. |
| **EOI** | "End or identify". On IEEE-488 a wire that marks the last byte. On IEC the same meaning, signalled by timing. |
| **Talk, listen** | Commands under ATN. LISTEN tells a device to take data; TALK tells it to send data. UNLISTEN and UNTALK end that. |
| **Secondary address, channel** | Sent right after TALK or LISTEN. It selects one of the device's channels: 0 to 14 for files, 15 for commands and status. |
| **Command channel** | Channel 15. Commands go in (such as `I0` or `N0:NAME,ID`), and the status message comes out (such as `00, OK,00,00`). |
| **Status message, error number** | The drive's answer on channel 15: number, text, track, sector. Numbers under 20 are fine. |
| **M-R, M-W, M-E** | Memory read, memory write and memory execute: commands that read the drive's memory, write it, and run code in it. This is how programs get into a drive. |
| **Job, job queue** | How the DOS asks the part that works the disk (the *disk controller*) to read or write a sector. A job is a code in a table, one per buffer. The disk controller replaces the code with a result when it is done. |
| **Buffer** | A 256-byte page of the drive's memory that holds one sector. Each job belongs to one buffer. |
| **Disk controller** | The code that moves the head and reads and writes the bits. In the 4040, 8050, 8250 and SFD-1001 it runs on a second processor. In the 1541, 2031 and MSD it runs on the same processor as the DOS, in its timer interrupt. |
| **Sector, block** | 256 bytes on the disk. In a file, the first two bytes of a sector point to the next sector (track and sector), so a sector carries 254 bytes of the file. |
| **Track, zone** | A ring on the disk. Outer tracks are longer, so they hold more sectors. Tracks with the same number of sectors form a *zone*. |
| **Interleave, skip** | How far apart two sectors are that are read or written one after the other. A good skip means the next sector arrives under the head just as the drive is ready for it. A bad one costs a whole turn of the disk. |
| **GCR** | "Group code recording": how the 1541 family, the 2031, the 40x0, 8x50 and the MSD put bytes on the disk, 4 bits as 5. The 1581 uses MFM instead. |
| **BAM** | "Block availability map": the list of free sectors, kept in the disk's header area. |
| **Header (of a disk)** | The sector with the disk's name and ID. For a 1541 disk it is track 18 sector 0, which also holds the BAM. |
| **Disk ID** | Two characters given when a disk is formatted. They are written into every sector header, so the drive can tell when a disk was changed. |
| **Directory entry** | 32 bytes for one file: its type, where it starts, its name and how many blocks it has. |
| **REL file** | A file of records of one fixed length, with an index (*side sectors*) so the drive can go straight to any record. |
| **Side sector, super side sector** | The index of a REL file. A *super side sector* is one more level, used by DOS 2.7 and the 1581 for very large REL files. |
| **Image file** | A file on the PC that holds every sector of a disk: `.d64`, `.d71`, `.d81`, `.d80`, `.d82`, `.d67`. |
| **Error map** | Extra bytes at the end of an image file, one per sector, that record which sectors could not be read and why. |
| **Fast transfer** | Any way of moving bytes faster than the drive's own DOS does: a small program is put into the drive with M-W and started with M-E. |
| **ZoomFloppy, xum1541** | A USB adapter by Jim Brain (RETRO Innovations). It has a serial and an IEEE-488 connector. Its firmware is the xum1541 by Nate Lawson and others. |
| **OpenCBM** | The usual software for the ZoomFloppy and older adapters, by Michael Klein, Spiro Trikaliotis, Wolfgang Moser and others. |
| **Signature** | Two bytes of a drive's ROM that tell families apart without reading the whole ROM. |

## 3. The drive families at a glance

Disks for these drives fall into a few shapes. "Sectors" lists each zone as *last track: sectors per track*.

| Family | Models | Bus | Processors | DOS | Drives in the box | Tracks (sides) | Sectors per zone | Blocks | Image |
|---|---|---|---|---|---|---|---|---|---|
| 1541 | 1540, 1541, 1541C, 1541-II, SX-64's drive | IEC | 1 (6502) | 2.6 | 1 | 35 (1) | 17: 21, 24: 19, 30: 18, 35: 17 | 683 | `.d64` |
| 1571 | 1570, 1571, C128D's drive | IEC (with burst mode) | 1 (6502, 1 or 2 MHz) | 3.0 | 1 | 35 per side; 70 with both sides (1570: one side) | as the 1541, per side | 1366 | `.d71` (`.d64` for one side) |
| 1581 | 1581 | IEC (with burst mode) | 1 (6502) + WD1772 | 10 | 1 | 80 (both sides of a physical track together make one track of 40 sectors) | 80: 40 | 3200 | `.d81` |
| 2031 | 2031, 2031LP | IEEE-488 | 1 (6502) | 2.6 | 1 | 35 (1) | as the 1541 | 683 | `.d64` |
| 2040 | 2040, 3040 | IEEE-488 | 2 | 1 | 2 | 35 (1) | 17: 21, 24: 20, 30: 18, 35: 17 | 690 | `.d67` |
| 4040 | 4040, 3040 with DOS 2 | IEEE-488 | 2 | 2.0 (early) or 2.1 | 2 | 35 (1) | as the 1541 | 683 | `.d64` |
| 8050 | 8050 | IEEE-488 | 2 | 2.5 (or 2.7) | 2 | 77 (1) | 39: 29, 53: 27, 64: 25, 77: 23 | 2083 | `.d80` |
| 8250 | 8250, 8250LP, SFD-1001 | IEEE-488 | 2 | 2.7 | 2 (SFD-1001: 1) | 154 (77 per side) | as the 8050, per side | 4166 | `.d82` |
| MSD | MSD SD-1, SD-2 | IEC **and** IEEE-488 | 1 (Rockwell 6511Q) | MSD 2.3 | 1 (SD-1) or 2 (SD-2) | 35 (1) | as the 1541 | 683 | `.d64` |

Notes:

- The 1541 and 2031 have the same disk side: the 2031 is, in effect, a 1541 with an IEEE-488 port, and came first. **[Source]**
- The 8250 and SFD-1001 use the same DOS (2.7). The SFD-1001 has one drive, the 8250 two. Both write both sides of a disk. An 8050 writes one side, with the same track layout. **[Source]**
- "Blocks" counts every sector, including the directory track.
- The MSD is a 1541 kind of drive from another maker: its disks are 1541 disks, and its DOS works much like Commodore's, but its processor, its memory map and its ports are different. **[Real]**

Where each family keeps its disk name, BAM and directory is in [chapter 8](part3-drives.md#8-disk-layouts). How to tell the families apart from the bus is in [chapter 7](part3-drives.md#7-telling-drives-apart).
