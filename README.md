# system-upgrade
Upgrading package base FreeBSD system.


## system-upgrade

This script upgrades a FreeBSD system (15.0-RELEASE or later)
with package base in stallation. Run it as root with a release
argument, such as "15.0-RELEASE" or "15.1". FreeBSD versions
earlier than 15 aren't supported.

If Boot Environments (bectl) are available, it creates a snapshot
named <version>_<timestamp> in the same way as freebsd-update does.

It upgrades the pkg itself from the FreeBSD-ports repository
with non-interactive confirmation (-y).

Next, it upgrades FreeBSD-base while overriding ABI and OSVERSION
to match the target release. It then upgrades kernel module packages
from the FreeBSD-ports-kmods repository.

Finally, it searches /etc and /usr/local/etc and lists any
.pkgnew conflict files to review.

## loader-upgrade

This script updates the FreeBSD EFI loader files on the EFI
System Partition (ESP). Run it as root with no arguments.

It verifies that /boot/loader.efi exists and is executable.
It detects the machine architecture (amd64 -> x64, arm64 -> aa64)
and rejects unsupported architectures.

It locates the mounted ESP using efibootmgr -E -p and exits
if none is found. If /boot/loader.efi already matches
/efi/freebsd/loader.efi on the ESP, it exits early.
Otherwise, it backs up existing .efi files with a .bak suffix
before copying the new loader.

It updates /efi/boot/boot<arch>.efi when it matches the previous
FreeBSD loader, then updates /efi/freebsd/loader.efi.

Finally, it prints "Done" once the EFI loader files are updated.
