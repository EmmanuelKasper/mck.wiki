Mint Construction Kit (MCK) Roadmap
===================================

Long term
---------

- use new builds coming from github actions
- use EmuTos icons with Teradesk

Target 1.4
----------
Foundation:
- <del>copy to card image with mtools</del>
- <del>replace 128MB disk image with 512MB version, 4 partitions of 127MB</del>

Features:
- <del>investigate toswin2 bug where `start shell` in greyed out in menu</del>
- <del>rebase on latest freemint snapshot</del>
- <del>report `-DOLDTOSFS		use GEMDOS FS instead of real FAT XFS (pending removal)` in FreeMint KERNELDEFS</del>
- <del>use GEMDOS FAT driver instead of freemint VFAT driver</del>
- <del>upgrade script to upgrade an existing st mint installation</del>
- <del>add shell script to play music files via /dev/audio</del>
- <del>add music demo file
- <del>add background image to mono desktop</del>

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
- FreeMint/EmuTOS: report findings about logical sector size > 4096 when the partition is larger than 128MB
- Freemint: report missing ethernec driver from tree
- Freemint: propose disk image distribution
- Hatari: improve mount hard disk partition image documentation
- ask Claus Brod about CHBD source code