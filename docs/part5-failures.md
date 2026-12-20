# Part 5: When things go wrong

- [16. Failures and recovery](#16-failures-and-recovery)
- [17. OpenCBM's known bugs and how they were solved](#17-opencbms-known-bugs-and-how-they-were-solved)

## 16. Failures and recovery

Old drives, old disks and USB all fail now and then. A tool that copes well feels reliable even with flaky hardware. These are the rules that worked **[Code, Real]**.

### Every wait has an end

Never wait for a drive, an adapter or a wire without a time limit, and let every wait notice Ctrl+C. OpenCBM's issue #73 (copying hangs for ever at a sector without a header) is exactly this. The limits that worked are in [chapter 6](part2-buses.md#how-long-to-wait). On Windows, measure time with a high-resolution clock: `GetTickCount` only moves every 16 ms, which is too coarse for the 15 ms pauses of [chapter 5](part2-buses.md#things-that-real-drives-do).

### Kinds of trouble

| What happened | What it looks like | What to do |
|---|---|---|
| **A jam**: the drive or the adapter stopped in the middle of something | a timeout, a USB stall, a short read, a wire that never moves | reset (below), wait for the drive, get ready again, carry on at the same sector |
| **A bad sector** | the drive answers with an error number of 20 or more | record it in the error map, fill the sector with zeros, go on; try again later |
| **No disk, or an unformatted one** | error 21 or 74 when initializing | stop, and say so plainly |
| **Write protect** | error 26 (or job code 8) | stop writing at once; nothing more will work |
| **The adapter is gone** | USB says the device disappeared | stop; nothing else can help |
| **Ctrl+C** | | finish the current step if stopping in the middle would leave a mess (a half-written BAM or directory), then stop cleanly |

### Getting unstuck without unplugging

The ZoomFloppy answers its USB *control* requests even while a bulk command hangs. Its "hello" request (INIT), on seeing an unfinished command, resets the drives and drops what it was doing. After it, clear the USB stall and ask something harmless (such as "was the last byte EOI?") to prove it works again. Try up to three times. **[Firmware, Real]** Details in [Appendix E](appendices.md#e-the-zoomfloppy-usb-protocol).

A program that was killed may have left the adapter stuck. The hello reports that in its state byte (bit 0, "interrupted"), so the next program can clean up first. **[Firmware, Real]** With this, unplugging the ZoomFloppy is never needed.

After a reset, wait until the drive answers again (it takes a moment to start; up to 15 seconds is generous), and set it up again: `I0`, the 1571's mode, the fast program.

### How often to try

- Each sector: at most **2 jams**; after that, mark it unreadable and go on.
- In a row: after **4 jams** without one good sector in between, the drive is not getting better. With a fast program, switch to standard speed and reset once more; if that also jams, give up.
- A drive that does not come back after a reset **twice**: give up.
- Bad sectors: after the whole disk, **2 more tries** for the bad ones at standard speed, where the drive's own DOS does its own retries.

### The foreign-ID trap

The DOS looks at whichever sector header passes first. If that one has a disk ID other than the disk's (a "foreign" ID, error 29), it blames the sector it was asked for, healthy or not. Asking again at another moment tells the two apart: a healthy sector then reads fine. ZoomBlaster tries up to three more times, 35, 70 and 105 ms later. **[Code, Real]**

### Dead tracks

"No sync" means nothing at all on the track. Each such sector costs many seconds. After three and not one good sector on that track, mark the rest the same without asking ([chapter 11](part4-fast.md#the-ieee-488-drives-with-two-processors-4040-8050-8250-sfd-1001)). **[Real]**

### Keep what you have

When reading a disk fails half way, save what was read (for example as `name.d64.partial`), with an error map that marks the unread sectors. Bad sectors are always zeros in the image, never left-over data from another sector (OpenCBM's issue #49). Save a log of every bus transfer by itself when something went wrong; it is what makes problems on someone else's hardware solvable. **[Code]**

### Writing: only reading back counts

Whatever the drive said while writing, compare every sector afterwards. Write the ones that differ again, at standard speed with the DOS's own check, and compare them again. Report which sectors still differ. **[Code, Real]**

### Error map codes

Each sector of an image can have one byte in an error map after the data. The values are the usual ones of emulators:

| DOS error | Map value | Meaning |
|---|---|---|
| 0 | 1 | fine |
| 20 | 2 | sector header not found |
| 21 | 3 | no sync: no disk, or this track is not formatted |
| 22 | 4 | data block missing |
| 23 | 5 | data damaged (checksum) |
| 24 | 6 | data damaged (decoding) |
| 25 | 7 | write did not verify |
| 26 | 8 | write protected |
| 27 | 9 | sector header damaged (checksum) |
| 28 | 10 | data block too long |
| 29 | 11 | sector belongs to another disk (ID mismatch) |
| 74 | 15 | drive not ready |

The fast programs report the disk controller's own codes, which are the same map values: 1 is fine, 2 no header, 3 no sync, and so on. **[Real]**

## 17. OpenCBM's known bugs and how they were solved

[OpenCBM](https://github.com/OpenCBM/OpenCBM) keeps a list of problems. These were all still open in December 2026. For each, what goes wrong and what fixes it, so a fix can be made in OpenCBM or in any other tool. **[Code; Real where noted]**

| Issue | What goes wrong | The fix |
|---|---|---|
| [#131](https://github.com/OpenCBM/OpenCBM/issues/131) | An 8050 (with DOS 2.7) is called an 8250. | Ask the drive how many sides it uses: the jumper copies at $10AC and $10EA ([chapter 7](part3-drives.md#step-4-the-details-of-each-family)). **[Real]** |
| [#42](https://github.com/OpenCBM/OpenCBM/issues/42) | A 1541 with an unusual ROM is not recognized. | When the signature is unknown, read the greeting text ([chapter 7](part3-drives.md#step-3-the-greeting-text)). |
| — | An SFD-1001 is called an 8250, or not recognized. | Its $FF40 holds only filler ($AAAA); use $FFFE ([chapter 7](part3-drives.md#step-2-aaaa-is-only-filler)). **[Real]** |
| [#73](https://github.com/OpenCBM/OpenCBM/issues/73) | Copying hangs for ever at a sector without a header. | A time limit on every wait; mark the sector bad ([chapter 16](#every-wait-has-an-end)). |
| [#49](https://github.com/OpenCBM/OpenCBM/issues/49) | Image files have wrong data after an error. | Fill bad sectors with zeros, always. |
| [#46](https://github.com/OpenCBM/OpenCBM/issues/46), [#116](https://github.com/OpenCBM/OpenCBM/issues/116) | Error maps leave out errors or hold wrong codes. | Give every sector its own code from the table in [chapter 16](#error-map-codes). |
| [#48](https://github.com/OpenCBM/OpenCBM/issues/48) | Files of 1 or 2 bytes get extra bytes. | Take the length from byte 1 of the last sector: (byte 1) − 1 bytes ([chapter 8](part3-drives.md#a-files-sectors)). |
| [#104](https://github.com/OpenCBM/OpenCBM/issues/104) | Empty files cannot be copied. | Handle a file of zero bytes on its own: the DOS makes one sector with byte 1 = 1 (some versions write one byte). |
| [#107](https://github.com/OpenCBM/OpenCBM/issues/107) | SEQ files cannot be read from an 8050. | Read every file type the same way, by following its sectors, not through the DOS's file types. |
| [#93](https://github.com/OpenCBM/OpenCBM/issues/93) | Some files in the directory cannot be read. | Find files by their place in the directory (track, sector, entry), not by their name, which may hold characters the DOS treats as wildcards. |
| [#64](https://github.com/OpenCBM/OpenCBM/issues/64) | No `*` and `?` in names of files on the disk. | Match names on the PC side, against the directory that was read. |
| [#130](https://github.com/OpenCBM/OpenCBM/issues/130) | No way to choose drive 1 of a dual drive for a whole disk. | Put the drive number into every command (`U1`, `I1`) and job code (bit 0). |
| [#89](https://github.com/OpenCBM/OpenCBM/issues/89) | Fast copying of whole 1581 disks does not work. | A sector program for the 1581 that uses only the documented jump table, with the bytes at $0300 (where a 1581 has memory) instead of $3000 ([fast1581.a65](../listings/fast1581.a65)). **[Real]** |
| — | The 1571's turbo writer does not switch to 2 MHz. | `ora $20` should be `ora #$20` in turbowrite1571. **[Real]** |
| — | A 1581 disk with one damaged sector loses the whole side of that track. | Read a sector refused by the track cache straight from the disk ([chapter 9](part3-drives.md#the-1571-and-1581)). **[Real]** |
| — | A 4040 writes the old BAM over a newly written image. | `I0` before closing the direct-access channel ([chapter 6](part2-buses.md#the-2040-3040-and-4040-write-their-bam-on-every-close)). **[Real]** |
| — | A stuck ZoomFloppy needs unplugging. | The hello request frees it ([chapter 16](#getting-unstuck-without-unplugging)). **[Real]** |
| — | IEEE-488 drives lose bytes such as $3F right after being addressed. | Pause 15 ms first ([chapter 5](part2-buses.md#things-that-real-drives-do)). **[Real]** |
