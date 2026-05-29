### Steps

1. Install the required packages:

```bash
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
     qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
     debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
     udev dosfstools uuid-runtime git-lfs device-tree-compiler python2 python3 \
     python-is-python3 fdisk bc debhelper python3-pyelftools python3-setuptools \
     python3-distutils python3-pkg-resources swig libfdt-dev libpython3-dev
```

2. Check out the source and enter the project directory:

```bash
git clone https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip.git
cd mixtile-ubuntu-rockchip
```

3. Build the full image.

```bash
sudo ./build.sh -b mixtile-core3588e-lp5-v2-nano -s noble -f desktop
```

Replace `mixtile-blade3` with the target board as needed.
4. Only build the kernel:

```bash
sudo ./build.sh -b mixtile-core3588e-lp5-v2-nano -s noble -f desktop -ko
```

5. Only build U-Boot:

```bash
sudo ./build.sh -b mixtile-core3588e-lp5-v2-nano -s noble -f desktop -uo
```

6. Other build options:

```text
   Usage: ./build.sh --board=[mixtile-blade3|mixtile-core3588e-lp4|mixtile-core3588e-lp5-v2-nano|mixtile-edge2] --suite=[jammy|noble] --flavor=[server|desktop]

   Required arguments:
     -b, --board=BOARD      target board
     -s, --suite=SUITE      ubuntu suite
     -f, --flavor=FLAVOR    ubuntu flavor

   Optional arguments:
     -h, --help             show this help message and exit
     -c, --clean            clean the build directory
     -ko, --kernel-only     only compile the kernel
     -uo, --uboot-only      only compile uboot
     -ro, --rootfs-only     only build rootfs
     -l, --launchpad        use kernel and uboot from launchpad repo
     -v, --verbose          increase the verbosity of the bash script
```
7.The generated image file is in the images folder, including xz compressed packages of the desktop version.

```shell
images/
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-lp5-v2-nano-rockchip-format.img.xz
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-lp5-v2-nano-rockchip-format.img.xz.sha256
├── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-lp5-v2-nano.img.xz
└── ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-lp5-v2-nano.img.xz.sha256
```

ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-lp5-v2-nano.img.xz: the compressed disk image file (`img.xz`) for Ubuntu 24.04 preinstalled desktop for the Mixtile Core3588E board.

ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e-rockchip-format.img.xz: the compressed disk image file (`img.xz`) for Ubuntu 24.04 preinstalled desktop specifically tailored for the Mixtile Core3588E board with Rockchip format.

## Installation

For flashing released images, use the central [Flashing Images](https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip/wiki/Flashing-Images) wiki page.

For Core3588E, short `FCREC` and `GND`, then power on the board to enter MaskROM mode before flashing.


## Camera

For MAX9296 ISX031 GMSL camera usage on Core3588E V200, see [Using MAX9296 ISX031 GMSL Camera on Mixtile Core3588E V200](https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip/wiki/Using-MAX9296-ISX031-GMSL-Camera-on-Mixtile-Core3588E-V200).
