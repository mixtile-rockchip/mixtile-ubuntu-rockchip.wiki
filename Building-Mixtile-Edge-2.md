### Steps

1. To checkout the source and build:

```
git clone https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip.git
cd mixtile-ubuntu-rockchip
```

2. Full build

```
sudo ./build.sh -b mixtile-edge2 -s noble -f desktop
```

3. If you only want to compile kernel and uboot, you can use the following command.

Only build kernel

```
sudo ./build.sh -b mixtile-edge2 -s noble -f desktop -ko
```

Only build uboot

```
sudo ./build.sh -b mixtile-edge2 -s noble -f desktop -uo
```

Other build options

```
Usage: ./build.sh --board=[mixtile-edge2] --suite=[jammy|noble] --flavor=[server|desktop]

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

4. The generated image files are stored in the `images/` folder.

```shell
images/
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-edge2-rockchip-format.img.xz
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-edge2-rockchip-format.img.xz.sha256
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-edge2.img.xz
└── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-edge2.img.xz.sha256
```

`ubuntu-24.04-preinstalled-desktop-arm64-mixtile-edge2.img.xz` is the compressed Ubuntu desktop image for Mixtile Edge 2.

`ubuntu-24.04-preinstalled-desktop-arm64-mixtile-edge2-rockchip-format.img.xz` is the compressed Rockchip-format image for Mixtile Edge 2.

## Installation

For flashing released images, use the central [Flashing Images](https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip/wiki/Flashing-Images) wiki page.

For Edge 2, connect the OTG port to the host, then hold the `MASKROM` button while powering on the board to enter MaskROM mode before flashing.
