# Furina Kernel

**A custom Linux LTS kernel package for Arch Linux.**

Furina Kernel is a community-oriented Linux kernel project based on the upstream Linux LTS series and Arch Linux packaging infrastructure.

The goal is to provide a reproducible, maintainable kernel package with carefully selected patches while preserving broad x86_64 hardware compatibility.

## Project Goals

- Provide a publicly available kernel package for Arch Linux.
- Maintain compatibility with a broad range of x86_64 hardware.
- Build on a stable Linux LTS foundation.
- Include selected patches for specific kernel behavior and improvements.
- Keep the build process reproducible through PKGBUILD.

## Current Version

| Component | Version |
|---|---|
| Kernel | 6.18.71 |
| Package release | 2 |
| Architecture | x86_64 |
| Base | Linux LTS |
| Packaging | Arch Linux PKGBUILD |

## Included Patches

The current release includes the following patches:

- Unprivileged user namespace configuration.
- AMDGPU memory allocation changes in critical paths.
- AMDGPU allocation flag adjustment in critical paths.

Please refer to the patch files for their original authorship and technical details.

## Building

Furina Kernel uses the Arch Linux `makepkg` build system.

Clone the repository:

```bash
git clone https://github.com/XShahabDS/Furina-Kernel.git
cd Furina-Kernel
```

Build the packages:

```bash
makepkg -s
```

Install the generated packages using your preferred package installation method.

## Hardware Compatibility

The project targets general x86_64 systems.

The current release has been tested on:

- Intel Core i5-3230M
- Intel HD Graphics 4000
- NVIDIA GeForce 710M
- Atheros AR9462 wireless adapter

Testing on additional hardware is needed to establish broader compatibility.

## Project Status

**Initial public release preparation.**

Furina Kernel is under active development. Compatibility and stability reports from different hardware configurations are welcome.

## License

The Linux kernel contains components under different licenses. Packaging files and individual patches retain their respective licensing and copyright information.

See the repository's license files for details.

## Maintainer

**XShahabDS**

GitHub: https://github.com/XShahabDS