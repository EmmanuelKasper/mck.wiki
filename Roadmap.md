ST Mint known bugs and limitations
==================================
- when booting with in Color Mode, as the graphical front end is configured for Mono, you will enter a boot loop when starting Xaaes, without ever entering the desktop
- On Hatari and Mist, if using a MegaSTE model,  the boot hangs at "Installing BIOS keyboard type". This can be worked around by renaming MEGASTE\SCC.XDD (for example to SCC.XDX)


Mint Construction Kit (MCK) Roadmap
===================================

This project has NO MAINTENANCE INTENDED as most project goals have been reached with ST Mint 1.4

Target 1.4
----------
Foundation:
- <del>copy to card image with mtools</del>
- <del>replace 128MB disk image with 512MB version, 4 partitions of 127MB</del>

Features:
- <del>rebase on latest freemint snapshot</del>
- <del>use GEMDOS FAT driver instead of freemint VFAT driver (reported on https://github.com/freemint/freemint/issues/155) </del>
- <del>upgrade script to upgrade an existing st mint installation</del>
- <del>add shell script to play music files via /dev/audio</del>
- <del>add music demo file
- <del>add background image to mono desktop</del>

Target 1.5
----------
- <del> increase kernel slices following https://www.atari-forum.com/viewtopic.php?t=40663 </del>
- <del> use xaaesst kernel module to remove unused memory mode, which also disables background image </del>
- <del> don't be Posix pedantic, do not require mksh and bsd make to build </del>
- <del> update to 22/08/2024 FreeMiNT snapshot </del>
- <del> update build environement to Debian 12, also possible via a vagrant image </del>
- 80 KB ram saved with EmuTOS in comparaison to previous releases

Target 1.6
----------
- investigate EmuTOS boot loader
- add `nweb` web server
- replace GNU coreutils with minix utils ?
- create builds with github actions 
- use EmuTos icons with Teradesk

Build Environment:
 - serial console with hatari
 - serial console with real STE


Pie in the sky
--------------
Graphical Mode:
 - try out oaesis
 - try out myAes

Community
---------
- Freemint: report missing ethernec driver from tree
- Hatari: propose pull request for documentation on how to access AHDI partitions disk image (using Mtree or udiskmount)