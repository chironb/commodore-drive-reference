# Listings

The drive programs that [the reference](../README.md) talks about, exactly as they are in [ZoomBlaster](https://github.com/chironb/ZoomBlaster). [Chapter 15](../docs/part4-fast.md#15-the-program-listings) says what each one does and for which drive.

Each file starts with a comment that explains how it is used: where it goes in the drive's memory, how it is started, which bytes the PC sets first, and what it sends and expects.

## Building

They assemble with ca65 and ld65 from [cc65](https://cc65.github.io/):

    ca65 --feature labels_without_colons --feature pc_assignment --feature loose_char_term -o fastieee.o fastieee.a65
    ld65 --target none -o fastieee.bin fastieee.o

The MSD programs that work on IEEE-488 include `msdbus.inc`, which must be in the same folder. `romcheck.a65` can be built for any page with `-D PAGE=$0300` (or another page); ZoomBlaster builds it twice and patches the page bytes, so one copy runs anywhere.

All 26 programs assemble as they are here, and the result is byte for byte what ZoomBlaster sends to the drives.

## Licenses

Each file keeps its own license note at the top:

- `s1.a65`, `s1w.a65`, `s1-1581.a65`, `s1w-1581.a65` (Michael Klein) and `turboread1541.a65`, `turbowrite1541.a65`, `turboread1571.a65`, `turbowrite1571.a65`, `filewrite1541.a65`, `filewrite1571.a65`, `filewrite1581.a65` (Joe Forster/STA) come from [OpenCBM](https://github.com/OpenCBM/OpenCBM), under its BSD-style license. Changes made for ZoomBlaster are marked in the files.
- All others were written for ZoomBlaster, under the GNU General Public License, version 2 or later.

Keep these notes if you use the code.
