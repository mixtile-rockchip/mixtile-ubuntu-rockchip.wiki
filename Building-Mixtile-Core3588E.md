### Steps

1. To checkout the source and build:

```
git clone https://github.com/mixtile-rockchip/ubuntu-rockchip.git
cd ubuntu-rockchip
```

2. All Build

```
sudo ./build.sh -b mixtile-core3588e -s noble -f desktop
```

3. If you only want to compile kernel and uboot, you can use the following command

Only build kernel

```
sudo ./build.sh -b mixtile-core3588e -s noble -f desktop -ko
```

Only build uboot

```
sudo ./build.sh -b mixtile-core3588e -s noble -f desktop -uo
```

Other build options

```
Usage: ./build.sh --board=[mixtile-core3588e] --suite=[jammy|noble] --flavor=[server|desktop]

Required arguments:
  -b, --board=BOARD      target board
  -s, --suite=SUITE      ubuntu suite
  -f, --flavor=FLAVOR    ubuntu flavor

Optional arguments:
  -h,  --help            show this help message and exit
  -c,  --clean           clean the build directory
  -ko, --kernel-only     only compile the kernel
  -uo, --uboot-only      only compile uboot
  -ro, --rootfs-only     only build rootfs
  -l,  --launchpad       use kernel and uboot from launchpad repo
  -v,  --verbose         increase the verbosity of the bash script
```

4.The generated image file is in the images folder, including xz compressed packages of the desktop version.

```shell
images/
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-rockchip-format.img.xz
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-rockchip-format.img.xz.sha256
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img.xz
└── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img.xz.sha256
```

ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img.xz: the compressed disk image file (`img.xz`) for Ubuntu 24.04 preinstalled desktop for the Mixtile Core3588E board.

ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-rockchip-format.img.xz: the compressed disk image file (`img.xz`) for Ubuntu 24.04 preinstalled desktop specifically tailored for the Mixtile Core3588E board with Rockchip format.

## Installation

For flashing released images, use the central [Flashing Images](https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip/wiki/Flashing-Images) wiki page.

If Core3588E needs a board-specific cable, port, or boot-mode sequence in your setup, follow the hardware instructions for your device and then return to the standard flashing workflow above.
