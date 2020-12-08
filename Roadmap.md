Mint Construction Kit (MCK) Roadmap
===================================

Target 1.4
----------
Foundation:
- <del>copy to card image with mtools</del>
- <del>replace 128MB disk image with 512MB version, 4 partitions of 127MB</del>

Features:
- <del>upgrade script to upgrade an existing st mint installation</del>
- add background image to mono desktop
- add music demo with audio driver command

Target 1.5
----------
- add `nweb` web server
- replace GNU coreutils with minix utils ?

Graphical Mode:
 - try out oaesis
 - try out myAes

Build Environment:
 - serial console with hatari
 - serial console with real STE

Community:
- Debian/m68k: report problems about mkfs.vfat -A refusing to create a partion (#hidden does not fit in 16 bits)
- Emutos: Create RFE for standalone Hard Disk driver or hard disk bootable image, so that we can use the EmuTOS driver with FreeMint.
- FreeMint/EmuTOS: report findings about logical sector size > 4096 when the partition is larger than 128MB
- Freemint: report missing ethernec driver from tree
- Freemint: propose disk image distribution
- Hatari: improve mount hard disk partition image documentation
- ask PP about source code of the STEBPL
- ask Claus Brod about CHBD source code