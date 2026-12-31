# Releases of SingularityOS

The present release is Beta 1 of version 1.0, build 1449, a test version. An installed system gets updates by itself: it looks once a day and asks before it installs (Control panel, Updates).
For the first start there is an image for a USB stick.

| File | What it is |
|---|---|
| `singularity.img.gz` | image for a USB stick (BIOS, or UEFI with Secure Boot off); writing it erases the whole stick |
| `wydanie.txt` | version, changes and SHA-256 sums of the parts of the update, signed (ECDSA P-256) |
| `jadro.bin` | the kernel |
| `system.gz` | the programs of the system |
| `licences.txt`, `licences-gecko.html` | licences of parts from other projects |
| `sources.tar.gz` | sources of the programs under the GPL in the system: GRUB, FreeDOS, UEFI:NTFS, uefi-md5sum; and those of 7-Zip (LGPL) with what is needed to link it again |
| `sources-gecko.tar.xz` | sources of the Gecko engine with our changes (MPL) |
| `sources-ffmpeg.tar.gz` | sources of FFmpeg (LGPL) |
| `gecko-relink.tar.xz` | what is needed to link Gecko with your own version of the LGPL libraries |
| `windows.zip` | package: programs of Windows, by Wine (LGPL) |
| `sources-wine.tar.xz`, `wine-relink.tar.xz` | sources of Wine, and what is needed to link it again |
| `systemless.zip`, `sources-systemless.tar.xz` | package: programs of Mac OS 9, and its sources (GPL) |
| `workshop.zip`, `sources-workshop.tar.xz` | package: Workshop, programs in C and Pascal, and the sources of its C compiler |
| `pascal.zip`, `sources-pascal.tar.xz` | package: the compiler Free Pascal for the Workshop, and its sources (GPL) |
| `emx.zip`, `sources-emx.tar.xz` | package: libraries of emx 0.9d for programs of OS/2, and their sources |
| `addons.zip`, `sources-addons.tar.xz` | package: the Beta 1 Additional Pack, ten programs and games to choose from, and their sources (GPL, LGPL, MIT) |
| `doom.zip`, `sources-doom.tar.xz` | package: Doom with the levels of Freedoom, and its sources (GPL) |
| `singularity-sdk-3.tar.gz` | SDK for programs of your own (MIT) |

In release 0.4-499 some of these files still have Polish names. A package can be opened in the file manager; the image for the stick has them in Ports. The system accepts only updates signed with its key.
It needs 256 MB of memory, and 512 MB for the browser with the new engine.
