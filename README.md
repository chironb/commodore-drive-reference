# Commodore Disk Drives over IEC and IEEE-488: A Practical Reference

How Commodore disk drives really behave when a computer or an adapter talks to them, and how to make them fast. Everything here was learned while building [ZoomBlaster](https://github.com/chironb/ZoomBlaster), and was checked against real drives wherever possible: the 1541-II, 1571, 1581, MSD SD-2, 2031, 4040, 8050 and SFD-1001.

It is meant as a reference for anybody who wants to do the same things in their own way:

- people who work on [OpenCBM](https://github.com/OpenCBM/OpenCBM) or other tools for the [ZoomFloppy](https://store.go4retro.com/zoomfloppy/) and similar adapters,
- people who build a new adapter, for example with a Raspberry Pi Pico,
- people who write programs on a Commodore 64, C128 or PET that talk to drives,
- coding agents given one of these jobs.

It does not contain Commodore's ROM code. Routines are named by their address and what they do.

## Contents

**[Part 1: The basics](docs/part1-basics.md)**

1. [About this document](docs/part1-basics.md#1-about-this-document): who it is for, and how sure each statement is
2. [Words used](docs/part1-basics.md#2-words-used)
3. [The drive families at a glance](docs/part1-basics.md#3-the-drive-families-at-a-glance)

**[Part 2: The buses](docs/part2-buses.md)**

4. [IEC serial, as drives really behave](docs/part2-buses.md#4-iec-serial-as-drives-really-behave)
5. [IEEE-488, as drives really behave](docs/part2-buses.md#5-ieee-488-as-drives-really-behave): including the quirks of real drives and of the ZoomFloppy
6. [Talking to the DOS](docs/part2-buses.md#6-talking-to-the-dos): commands, memory access and its traps, how long to wait

**[Part 3: The drives one by one](docs/part3-drives.md)**

7. [Telling drives apart](docs/part3-drives.md#7-telling-drives-apart): signatures, greetings, sides, ROM checksums inside the drive
8. [Disk layouts](docs/part3-drives.md#8-disk-layouts): BAM, directory, files, REL files
9. [The DOS from the inside](docs/part3-drives.md#9-the-dos-from-the-inside): job queues and the routines a program can call

**[Part 4: Doing it fast](docs/part4-fast.md)**

10. [How the fast programs work in general](docs/part4-fast.md#10-how-the-fast-programs-work-in-general)
11. [Reading](docs/part4-fast.md#11-reading)
12. [Writing](docs/part4-fast.md#12-writing)
13. [Files without the DOS](docs/part4-fast.md#13-files-without-the-dos)
14. [REL files](docs/part4-fast.md#14-rel-files)
15. [The program listings](docs/part4-fast.md#15-the-program-listings)

**[Part 5: When things go wrong](docs/part5-failures.md)**

16. [Failures and recovery](docs/part5-failures.md#16-failures-and-recovery)
17. [OpenCBM's known bugs and how they were solved](docs/part5-failures.md#17-opencbms-known-bugs-and-how-they-were-solved)

**[Part 6: Building on this](docs/part6-building.md)**

18. [What an adapter must do](docs/part6-building.md#18-what-an-adapter-must-do)
19. [Notes for programs on the Commodore itself](docs/part6-building.md#19-notes-for-programs-on-the-commodore-itself)
20. [Testing](docs/part6-building.md#20-testing)

**[Appendices](docs/appendices.md)**

- [A. Measured timings](docs/appendices.md#a-measured-timings)
- [B. ROM checksums](docs/appendices.md#b-rom-checksums)
- [C. Error numbers](docs/appendices.md#c-error-numbers)
- [D. Image and file formats](docs/appendices.md#d-image-and-file-formats)
- [E. The ZoomFloppy USB protocol](docs/appendices.md#e-the-zoomfloppy-usb-protocol)
- [F. Credits and sources](docs/appendices.md#f-credits-and-sources)

**[Listings](listings)**: the drive programs, ready to assemble.

## Where to start

- **To make a tool faster**: [chapter 10](docs/part4-fast.md#10-how-the-fast-programs-work-in-general), then [11](docs/part4-fast.md#11-reading) and [12](docs/part4-fast.md#12-writing).
- **To build an adapter**: [chapter 5](docs/part2-buses.md#5-ieee-488-as-drives-really-behave), then [18](docs/part6-building.md#18-what-an-adapter-must-do) and [Appendix E](docs/appendices.md#e-the-zoomfloppy-usb-protocol).
- **To fix something in OpenCBM**: [chapter 17](docs/part5-failures.md#17-opencbms-known-bugs-and-how-they-were-solved).
- **To write a program for the C64 or PET**: [chapters 6 to 8](docs/part2-buses.md#6-talking-to-the-dos), then [19](docs/part6-building.md#19-notes-for-programs-on-the-commodore-itself).

## Corrections

Drives differ, and some of this was seen on one drive only. If something here does not match what your drive does, please open an issue with the drive's model, its ROM checksum (ZoomBlaster's `zbdrive info` shows it) and what you saw.

## License

The text of this reference is under the [MIT License](LICENSE). The programs in [listings](listings) keep their own licenses, as noted at the top of each file: GPL version 2 or later for ZoomBlaster's own, and OpenCBM's BSD-style license for those that come from OpenCBM.

By Chiron Bramberger, [Chiron-Studios](https://www.chiron-studios.com/). See [Credits and sources](docs/appendices.md#f-credits-and-sources) for the work it builds on.

<table>
<tr>
<td width="240" valign="top"><a href="https://github.com/chironb/Machine-Generated-Disclosure-Logos"><img src="https://raw.githubusercontent.com/chironb/Machine-Generated-Disclosure-Logos/main/Machine_Logos_Level4_Machine_Assembled_150DPI.png" width="220" alt="HUMAN CRAFTED logo"></a></td>
<td valign="top">

**MACHINE ASSEMBLED**

Created with skilled human oversight and machine tools in which the majority of the final work is generated.

This project is based on a lot of test programs and research I've been doing on the next version of [ChiCLI](https://github.com/chironb/ChiCLI) as well as [Disk Blaster](https://github.com/chironb/ChironsDiskBlaster) as well as the building of a prototype of an IEC to IEEE-488 adapter by Jochen Adler, and all the research and development I did with Disk Blaster using OpenCBM, as well as the AI driven project [ZoomBlaster](https://github.com/chironb/ZoomBlaster) for the purposes of future development. 

I have also have repos of documentation that will hopefully be helpful to the OpenCBM team, or anyone else doing work with Commodore drives, in any future development: This reference --> [Commodore Drive Reference](https://github.com/chironb/commodore-drive-reference) and a [JiffyDOS Protocol Reference](https://github.com/chironb/commodore-drive-reference) such that many of the hard-earned lessons I've uncovered in ChiCLI, DiskBlaster, and in this project, can benefit future projects in the Commodore community! 

Additionally there is a [CC65 Guide](https://github.com/chironb/cc65-guide) that is based on previous work and a test suite to help 6502-based vintage computing developers in their future work. The guide is intended for both a human programmer as well as an input to an AI development tool. I hope this is helpful as well!

*[What does this logo mean?](https://github.com/chironb/Machine-Generated-Disclosure-Logos)*

</td>
</tr>
</table>
