## Introduction

`uki-tools` provides a set of scripts for generating and managing [Unified Kernel Images](https://uapi-group.org/specifications/specs/unified_kernel_image/) on Ubuntu.

## `generate-uki.sh`

`generate-uki.sh` can generate a UKI and sign it. By default, it uses artifacts found in `/boot` (`vmlinux` and `initrd`) and the EFI stub provided by `systemd-boot-efi` to put together a unified image. If a key and a certificate are found in `/etc/sbkeys`, they are used to signed the EFI file.

## `kernel-post{inst,rm}.sh`

Those hooks can be placed in `/etc/kernel/post{inst,rm}.d/` and will be executed when a new kernel is installed or removed.