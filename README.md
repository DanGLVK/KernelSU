# KernelSU — personal fork (SM-M515F)

> **This is a personal, single-device fork. It is not recommended for
> third-party use, is not a general-purpose KernelSU distribution, and
> comes with no support of any kind.**

## What this is

A private maintenance fork of [KernelSU](https://github.com/tiann/KernelSU),
tracking the (archived) [backslashxx/KernelSU](https://github.com/backslashxx/KernelSU)
downstream features, built **in-tree** for exactly one target:

- Samsung Galaxy M51 (`SM-M515F`), SoC SDM7150/SM7150
- linux **4.14**, `CONFIG_KSU=y` built into the kernel image (no module)
- SUSFS-integrated (`fs/susfs.c` in the companion kernel tree)

## Why it exists

`backslashxx/KernelSU` (the fork this lineage descends from) is archived.
This repository carries its downstream features forward for one device,
plus device-specific work that upstream would not take:

- SUSFS glue in the driver (`selinux/`, supercall dispatch)
- SELinux-hide reworked for detection resistance on 4.14 (native parser
  integration instead of runtime hooks)
- custom manager signing (see `kernel/manager/apk_sign.c`), NDK pin,
  unity-build compatibility for 4.14

The kernel-side integration lives in a separate private kernel tree
(`drivers/kernelsu` + manual hooks in `fs/`, `kernel/`, `security/`);
`WORKFLOW.md` at the repository root documents the sync/build ritual.

## What this is not

- Not a release channel — builds are personal, signed with a private key,
  and verified against a private kernel tree.
- Not tested on, or intended for, any other device, kernel version,
  or configuration.
- Not accepting issues or pull requests.

If you are looking for KernelSU itself, use
[tiann/KernelSU](https://github.com/tiann/KernelSU). If you want the
downstream features this fork descends from, see the archived
[backslashxx/KernelSU](https://github.com/backslashxx/KernelSU).

## License

GPL-2.0, inherited from upstream (see `LICENSE`).
