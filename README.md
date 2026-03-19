# TurnOS
A fast and simple Linux distribution based on Debian, designed for gamers & old PCs.
> [!WARNING]
> **Experimental**: This project is currently in the early development, Not recommended for production use yet.

## 🚀 Key features
- **Xanmod Kernel**: Built with Xanmod Kernel to ensure high-performance response times even on older hardware.
- **Simple**: Stripped of bloatware. Only essential tools are included to keep the system fast and the ISO size minimal.
- **Easy to use**: Better UX(user experience) than Debian. Includes optimization for Linux beginners.

## ⚒️  Tech Stack
- **Base**: Debian 13
- **Kernel**: Xanmod(LTS, x86_64-v1)
- **Init**: systemd
- **Installer**: Calamares
- **App development language**: Python

## How to build?
Currently, the build process requires an Arch Linux(or fork) or Debian(or fork) host.

1. Clone the repository:
   ```bash
   git clone https://github.com/turnapps/TurnOS.git```
2. Install required packages for build:
   ```bash
   sudo pacman -S --needed debootstrap dpkg xorriso mtools libisoburn squashfs-tools debian-archive-keyring grub
   or
   sudo apt install debootstrap dpkg-dev fakeroot xorriso mtools squashfs-tools isolinux syslinux-common grub-pc-bin grub-efi-amd64-bin mtools
   ```
