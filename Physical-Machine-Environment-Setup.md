# Physical Machine Environment Setup
### System Requirements

operating system:
- Debian 12 (Bookworm) / Ubuntu 22.04 (Jammy) or later

Hardware recommendations:
- CPU: 4 cores or more (8 cores recommended to speed up the compilation process)
- Memory: 8GB or more (16GB+ recommended for large projects)
- Storage: At least 50GB of free space (for dependencies, source code, and compilation artifacts)

### Install dependencies
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
bash
udev dosfstools uuid-runtime git-lfs device-tree-compiler python2 python3 \
python-is-python3 fdisk bc debhelper python3-pyelftools python3-setuptools \
python3-distutils python3-pkg-resources swig libfdt-dev libpython3-dev
```