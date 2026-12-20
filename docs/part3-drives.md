# Part 3: The drives one by one

- [7. Telling drives apart](#7-telling-drives-apart)
- [8. Disk layouts](#8-disk-layouts)
- [9. The DOS from the inside](#9-the-dos-from-the-inside)

## 7. Telling drives apart

A tool needs to know the exact drive before it does anything clever: which disk shape to expect, whether a fast program fits its ROM, how many drives are in the box. All of the following works without a disk in the drive, and reads only memory, with M-R. **[Real]** for the 1541-II, 1571, 1581, MSD SD-2, 2031, 4040, 8050 and SFD-1001; the rest from OpenCBM's tables, Commodore's source and MAME.

### Step 1: the signature at $FF40

Read two bytes at $FF40. They tell the family **[Real, from OpenCBM's detect.c]**:

| $FF40 | Drive |
|---|---|
| $AAAA | 1541 — *or* a 2031, 8250 or SFD-1001 (see step 2) |
| $F00F | 1541-II |
| $CD18 | 1541C |
| $8085 | 1541 with JiffyDOS |
| $10CA | 1541 with DolphinDOS |
| $6F10 | 1541 with SpeedDOS |
| $2710 | 1541 with ProfessionalDOS |
| $AEEA | 1541 with 64'er DOS |
| $180D | 1541 with Turbo Access |
| $094C | 1541 with Prologic DOS |
| $FED7 | 1570 |
| $02AC | 1571 |
| $01BA | 1581 |
| $FEB6 | 2031 |
| $20F0, $32F0 | 2040 or 3040 (DOS 1) |
| $C320, $20F8 | 4040, or 3040 with DOS 2 |
| $F2E9 | 8050 |
| $C866, $C611 | 8250, SFD-1001 or 8050 |
| $CAD5 | D9060 or D9090 hard disk |

### Step 2: $AAAA is only filler

$AAAA means "nothing here": plain 1541 ROMs have filler at $FF40, but so do the 2031, 8250 and SFD-1001. Then read the interrupt vector at $FFFE. A 1541 has $FE67 there; anything else is the real signature, looked up in the same table. **[Real]** This was found with a real SFD-1001, which OpenCBM calls an 8250 and gets wrong.

### Step 3: the greeting text

Every DOS has a text such as `CBM DOS V2.6 1541`, which it shows after a reset. Where it is depends on the ROM **[Real]**:

| Address | Found in |
|---|---|
| $E5B7 | 1541 family, 1571, 2031 |
| $A6DA | 1581 |
| $EF93 | 8250, SFD-1001 (DOS 2.7) |
| $EEE5 | D9060, D9090 |
| $D8A5, $D89C | 4040 |
| $E441, $E62F, $FEA0, $EE04 | other versions, worth trying when the signature is unknown |

In Commodore's message tables the first and the last letter of a text have their top bit set. Read 32 bytes, strip the top bits, and stop after a letter with its top bit set. A text with `DOS` in it is a greeting.

The greeting is more exact than the signature: `1541`, `1571`, `1570`, `1581`, `2031`; `V170` means a 1540; `JIFFYDOS 6.01` names JiffyDOS and its version; `V3.1 1571` is the drive inside a C128DCR; `CMD HD` and `CMD FD` are CMD's drives; `M.S.D.` is an MSD. It also works for versions that nobody has put in a table yet. **[Real]**

### Step 4: the details of each family

- **MSD SD-1 or SD-2**: the same DOS in both. The byte at $00B7 is non-zero if there is a second drive. A JiffyDOS MSD says `JDOS` and its version in the greeting. **[Real]**
- **8250, SFD-1001 or 8050 with DOS 2.7**: two jumpers on the disk controller's board say what kind of mechanism it has, and the DOS keeps them. $10AC holds the number of sides (1 or 2); $10EA is 0 for the 4040's format and non-zero for the 8050's. So: $10EA = 0 means a 4040 with DOS 2.7, sides = 1 an 8050, sides = 2 an 8250 or SFD-1001. **[Real, Source]** This fixes OpenCBM's issue #131, where an 8050 with DOS 2.7 is called an 8250.
- **8250 or SFD-1001**: ask the disk controller (step 5), or ask it to do something with drive 1: the SFD-1001 has no drive 1 and refuses at once, an 8250 first starts its motor. Job $B1 (seek, drive 1) in the controller's job queue answers within 150 ms on an SFD-1001. **[Code, Source]** Wait until any job you started is finished before going on.
- **D9060 or D9090**: the byte at $109D is the number of heads, 4 or 6. **[Source]**
- **A serial drive's ROM seen on IEEE-488**: impossible, so treat it as unknown. **[Code]**
- **Not a Commodore drive** (SD2IEC, Pi1541 and others): they answer M-R with a message, or with nonsense. Send `UI`, wait for the drive to come back, and read the 73 message: its text after the first comma is the device's own name. `UI` keeps the device number. **[Code]**

### Step 5: the exact ROM, by checksum

To name the exact ROM chips (with Commodore's part numbers), compute a CRC-32 of the ROM. Reading 16 or 32 KB through the bus would take minutes at standard speed, so do it *inside the drive*: put a small program into a free buffer, run it with M-E, and read four bytes of answer ([romcheck.a65](../listings/romcheck.a65)). It fits in one 256-byte buffer, runs at any page, takes about 115 cycles per byte, and checks a 1541's 16 KB in about 2 seconds. **[Real]**

Which part to check:

| Family | Buffer for the program | ROM checked |
|---|---|---|
| 1541, 2031 | $0300 | $C000 to $FFFF, in two parts of 8 KB |
| 1571, 1581 | $0300 | $8000 to $FFFF, in one part |
| 2040, 3040 | $1100 | $E000 to $FFFF, in two parts of 4 KB |
| 4040 | $1100 | $D000 to $FFFF, in three parts |
| 8050, 8250, SFD-1001, D9060 | $1100 | $C000 to $FFFF, in two parts |

Checking in parts and joining the checksums (CRC-32 can be joined without the data: run the first one through as many zero bytes as the second part has, then XOR) also names each chip when only one is known. The checksums of the known chips are in [Appendix B](appendices.md#b-rom-checksums). They come from the MAME project.

**The second processor.** The disk controller of the 8250 and SFD-1001 has its own ROM. The same program can run there as a job. The two processors share 4 KB of memory: the DOS sees it at $1000 to $4FFF (in four pieces of 1 KB at $1000, $2000, $3000 and $4000), the controller at $0400 to $13FF. Put the program into buffer 0 at $1100 (the controller sees it at $0500), set job $D0 ("run the program in this buffer") at $1003, and poll $1003 until it is below $80. **[Real, Source]** The program must end the way Commodore's own format routine does: with its result code in A, through the controller's "done" vector at $FC02 (`jmp ($fc02)`). The controller then puts that code into the job queue. ZoomBlaster's checksum program returns 2, which means "finished" rather than "good sector". Job $D0 does not start the motor.

The controller ROM tells one drive from two **[Real]**:

| Controller ROM | Drives |
|---|---|
| 251257-02A | 1 (SFD-1001). The chip holds the same 1 KB twice; a real SFD-1001 shows something else for the first half, so only the upper 1 KB counts |
| 901884-01 (Tandon or Matsushita), 901885-04 (Micropolis), 901869-01 (MPI) | 2 (8250) |
| DOS 2.7B, 2 KB | 2 (8250LP) |

**If the controller does not come back** from such a program within 3 seconds, only a reset helps. Do it, and do not try again in that session. **[Code]**

## 8. Disk layouts

All numbers are bytes within a sector, counted from 0.

### Where things are

| Disk | Header (name, ID) | BAM | Directory starts | Name at | ID at |
|---|---|---|---|---|---|
| 1541, 2031, 4040, MSD (`.d64`) | 18/0 | 18/0 | 18/1 | $90 | $A2 |
| 1571, both sides (`.d71`) | 18/0 | 18/0 (side 1) and 53/0 (side 2) | 18/1 | $90 | $A2 |
| 1581 (`.d81`) | 40/0 | 40/1 and 40/2 | 40/3 | $04 | $16 |
| 8050, 8250, SFD-1001 (`.d80`, `.d82`) | 39/0 | on track 38 | 39/1 | $06 | $18 |

The directory is a chain of sectors: bytes 0 and 1 of each point to the next one (track 0 ends the chain). ZoomBlaster reads the header and directory positions from this table **[Code, Real]**; the BAM positions for the 1571's second side, the 1581 and the 8050 family are from Commodore's documentation and are not used by ZoomBlaster.

### The 1541 BAM (track 18 sector 0)

| Bytes | Meaning |
|---|---|
| 0, 1 | track and sector of the first directory sector: 18, 1 |
| 2 | format: `A` ($41) |
| 3 | 0 |
| 4 + 4·(t−1) | for track *t* (1 to 35): the number of free sectors, then 3 bytes of bits, one per sector; bit set = free. Sector *s* is bit (*s* mod 8) of byte 1 + *s*/8 |
| $90 to $9F | the disk's name, filled up with $A0 |
| $A0, $A1 | $A0 |
| $A2, $A3 | the disk ID |
| $A4 | $A0 |
| $A5, $A6 | `2A`: DOS version and format |

ZoomBlaster's MSD file writer reads and writes exactly this, and the drive accepts it **[Real]**. The MSD uses the same layout.

### A directory sector

Eight entries of 32 bytes. Bytes 0 and 1 of the *sector* (which are also bytes 0 and 1 of the first entry) are the link to the next directory sector; for the last one, 0 and $FF.

| Bytes of an entry | Meaning |
|---|---|
| 2 | type: 0 deleted/free, $80 + 1 SEQ, + 2 PRG, + 3 USR, + 4 REL. Bit 7 set = closed properly, bit 6 = locked |
| 3, 4 | first track and sector of the file |
| 5 to 20 | the name, 16 bytes, filled up with $A0 |
| 21, 22 | REL files: first side sector (or the super side sector) |
| 23 | REL files: record length |
| 24 to 29 | unused by the DOS (GEOS keeps its own data here) |
| 30, 31 | the file's length in blocks, low byte first |

A free entry has type 0. **GEOS files** have more parts than the one the directory points to: in ZoomBlaster's reading, an entry with a non-zero byte 21 and byte 24, and byte 23 = 1 or the type USR, is a GEOS file **[Code]**. Copy GEOS disks whole.

### A file's sectors

Bytes 0 and 1 of each sector are the next track and sector. In the last sector, byte 0 is 0 and byte 1 is the position of the last byte in use, so the sector holds (byte 1) − 1 bytes of the file. **An empty file** is one sector with byte 1 = 1; some DOS versions write one byte into it instead. **[Real]**

### How the 1541 DOS picks sectors

To make a file the same way the DOS would, which keeps the disk tidy for other tools **[Code, Real on the MSD]**:

1. The first block goes on the track nearest the directory track (18) that has free sectors: 17, then 19, 16, 20, 15 and so on.
2. Each next block: on the same track, the first free sector from (last sector + 10) on, going round the track. 10 is the 1541's interleave for files.
3. When the track is full, go on to the next track *away* from the directory, on the same side; when that side is full, go to the other side, nearest to the directory first.
4. A new directory sector goes on track 18, 3 sectors after the last one.

### REL files

A REL file has data sectors (as any file) and an index of *side sectors* **[Source, Real]**:

| Bytes of a side sector | Meaning |
|---|---|
| 0, 1 | the next side sector; in the last one, 0 and the position of the last byte in use |
| 2 | the number of this side sector in its group, 0 to 5 |
| 3 | the record length |
| 4 to 15 | the track and sector of all 6 side sectors of the group |
| 16 to 255 | the track and sector of up to 120 data sectors |

A *super side sector* (DOS 2.7 and the 1581, for files of more than 720 data sectors) has the first side sector in bytes 0 and 1, $FE in byte 2, and in bytes 3 onwards the first side sector of each group of 6. The directory entry then points to the super side sector. DOS 2.7 has a switch for it at $43A4: 0 means on. It is on in an 8250 and SFD-1001, and off in an 8050 unless somebody changed it. The 1581 always uses it. **[Real, Source]**

The last data block is always filled up with empty records: $FF in the first byte of each record, 0 in the rest. **[Real]**

## 9. The DOS from the inside

This chapter is about using the drive's own machinery from a program in the drive. All addresses are for the ROM versions named; a program must check that the ROM is the expected one before it jumps into it (see [chapter 10](part4-fast.md#check-the-rom-before-you-use-it)).

### Drives with two processors: 4040, 8050, 8250, SFD-1001

The DOS processor talks to the bus; the controller processor works the disk. They share the 4 KB of memory described in [chapter 7](#step-5-the-exact-rom-by-checksum). **[Source, Real]**

| What | Where (DOS's view) |
|---|---|
| Job code for buffer *n* | $1003 + *n* |
| Header for buffer *n*: ID, ID, track, sector (8 bytes per buffer) | $1021 + 8·*n* |
| Buffer pages | buffers 0 to 2: $11 to $13; then $20 to $23, $30 to $33, $40 |
| Disk ID of drive *d* | $4342 + 2·*d* (8050, 8250, SFD-1001); $4340 + 2·*d* (4040 DOS 2.0) |

Job codes: $80 read, $90 write, plus the drive number (0 or 1) in bit 0. The controller replaces the code with the result: 1 means fine, the others are in [Appendix C](appendices.md#c-error-numbers). $D0 runs the code in the buffer; $B1 is a seek for drive 1.

**How the controller chooses a job** (from Commodore's source of the controller, routines QUE and FSNUM) **[Source, Real]**: of all the jobs for the track under the head, it reads the next header that passes and takes the job whose sector comes round first. Only when no job is left on this track does it step to another one. So a program can put up to nine read jobs in the queue at once, for the sectors of one or two tracks, and the controller reads them in the order they come round. That is the heart of the fast IEEE-488 programs ([chapter 11](part4-fast.md#11-reading)).

A read job also checks the disk ID in its header against the one in the job; so a program must copy the drive's current disk ID (from $4342 or $4340) into each job header.

### Drives with one processor: 1541, 2031

The disk controller runs in the DOS processor's timer interrupt **[Source, Sim, Real on the 2031]**:

| What | Where |
|---|---|
| Job code for buffer *n* | $00 + *n* |
| Track and sector for buffer *n* | $06 + 2·*n*, $07 + 2·*n* |
| Buffer *n* | $0300 + $100·*n* |
| Disk port (1541, 2031) | $1C00 |
| Write protect | $1C00 bit 4: 0 = protected (1541 and 1571; light falls through the notch) |

Job codes: $80 read, $90 write, $E0 "execute" (run the code in that buffer once the head is on the track), plus the drive number. The answer replaces the code.

**How it chooses**: at each interrupt it reads the next header that passes, and takes a read job only if its sector is a few sectors further on; otherwise it waits for the next interrupt. So with one job at a time, the right choice is the first sector not yet read that is at least a few sectors after the last one, and a program that asks for sectors in that order gets one per pass of the window. **[Code, Sim with the real 2031 ROM]**

The 2031's DOS keeps the BAM in buffer 4. A program that uses that buffer must have the DOS read the BAM again afterwards (`I0`). **[Sim]**

**Routines a 2031 writing program can call** (ROMs 901484-03 and -05) **[Sim with the real ROM, Real]**: the checksum of a buffer at $F637, conversion to GCR at $F7DD, finding the sector's header at $F55E, and ending a job with the answer in A at $F9B7. Their variables: the current job at $3F, the buffer pointer at $30, the header pointer at $32, the checksum at $3A, and the "buffer holds GCR" flag at $50. Calling them from an execute job ($E0) writes a sector exactly as the DOS would, without its read-back on the next turn.

### The MSD SD-1 and SD-2

One processor, a Rockwell 6511Q. It is a 6502 with four extra instructions for single bits: `rmb`, `smb`, `bbr` and `bbs`. **[Real]** In a cross assembler such as ca65, `.setcpu "65C02"` enables them; use no other 65C02 instructions.

Its DOS 2.3 runs the disk jobs in its timer interrupt, synchronously: a job seeks, waits for its header, and reads or writes, with the interrupt held up the whole time. **[Real]**

| What | Where |
|---|---|
| Job code for buffer *n* (0 to 11) | $4C00 + *n* |
| Track for buffer *n* | $4C0C + *n* |
| Sector for buffer *n* | $4C18 + *n* |
| Buffer *n* | $4000 + $100·*n* |
| Disk ID of drive *d* | $4C24 + *d* and $4C26 + *d* |
| Second drive present | $00B7 non-zero |
| Buffers used by each channel | $96 and $9F (two per channel, $FF = none) |

Job codes: $80 read, $90 write, plus the drive number. A program can use buffer 7 ($4700) when no channel uses it; check $96 and $9F first.

**The DOS's write routines, which a program can call** (MSD DOS 2.3) **[Real]**:

| Address | What it does |
|---|---|
| $F733 | start the motor |
| $F693 | move the head to the track in A |
| $FE1A | give port B to the disk |
| $FE11 | give port B to the bus |
| $F321 | read any header that passes: carry set if none, A says why |
| $F7EF | write protect: Z set = protected |
| $F52A | the checksum of the buffer |
| $FB28 | convert the buffer to GCR (skips if $4EB1 is not 0) |
| $F4DC | find the sector's header and write behind it: A = 0 if fine |
| $F533 | convert the buffer back from GCR; clears $4EB1 |
| $F383 | the DOS's own check of the disk ID in the header |

And their variables: the current drive at $B0; the job's slot, drive, code, track and sector at $4EA9, $4EA8, $4EAB, $4EA5 and $4EA6; the data's checksum at $4EA3; the try counters at $4EB3 and $4CEF; the buffer pointer at $42/$43; the GCR overflow pointer at $75/$76 (it points to $4F00); the "buffer holds GCR" flag at $4EB1; the header's ID just read at $4C28 and $4C29. The DOS sets its timer byte at $1A back to $27 after its jobs, and so must a program that does a job's work itself.

With these, a program writes a sector exactly as the DOS's write job does, up to (but without) its read-back on the next turn ([fastmsdiw.a65](../listings/fastmsdiw.a65)). Before it returns to the DOS it must leave buffer 7 as the DOS's own jobs leave it: if $4EB1 is not 0, point $42/$43 at the buffer and call $F533. **[Real]** Forgetting that once left the drive busy and the last sector broken.

**The MSD's listening routines**, which a program can use to hand bytes to an open file (as the DOS does when it listens) **[Real]**: find the channel at $D1C1, put the byte in at $D075; the DOS's own listening loop calls them at $F0A8.

### The 1571 and 1581

Their fast programs (from OpenCBM) call routines in the ROM; ZoomBlaster checks the bytes at those addresses first, and has found them in the same places in these ROMs **[Real]**:

- 1571 (310654-03, 310654-05, and 318047-01 for writing files): read a sector at $960D, find a sector at $970F, write a sector at $9775, end a job at $99B5, start a job at $D57D, try beside the track at $D600, try again at $D6A6; for writing files also end a command at $C194, wait for a job at $D599, close the file at $DB23, which buffer at $DF93, report an error at $E60A, find a free sector at $F11E.
- 1581 (318045-02 and JiffyDOS 6.01): close the file at $99BF, which buffer at $9F11, find a free sector at $B668. ZoomBlaster's own 1581 sector program uses only the documented jump table at $FF00.

The 1571 must be in its own mode for both sides: send `U0>M1` first. Its fast programs need that mode for any disk.

**The 1581 keeps a whole track in memory** (one side's 20 sectors at a time), so most sectors need no disk at all. But its DOS refuses all 20 if one of them is damaged. A program that reads a wanted sector straight from the disk in that case loses only the damaged sectors. **[Real]**
