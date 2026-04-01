# Rockchip Ubuntu Compilation Environment Docker Configuration Guide

# I. Prerequisites for Environment Setup

Before setting up the Rockchip compilation environment, ensure the host machine meets the following basic conditions to guarantee compatibility and stability for Docker image building and container operation.

## 1. Host Machine System Requirements

- **System Type**: Debian or Ubuntu operating system (recommended Ubuntu 20.04/22.04 versions)

- **Architecture Requirements**: x86_64 (64-bit) architecture

- **Verification Command**:
```bash
# View system version information
cat /etc/os-release
```
# View system architecture (must return x86_64)
```bash
uname -m
```

## 2. Docker Engine Installation

- **Core Requirements**: The host machine has the Docker engine installed, and the service is in a normal running state

- **Installation Steps (General for Debian/Ubuntu)**:
```bash
# 1. Update system package index

sudo apt-get update

# 2. Install dependency packages
sudo apt-get install -y ca-certificates curl gnupg lsb-release

# 3. Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 4. Set up the Docker stable repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Install Docker engine components
sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# 6. Start Docker service and set it to start on boot
sudo systemctl start docker && sudo systemctl enable docker
```

- **Installation Verification**:
```bash
# Check Docker version
docker --version

# Check the running status of the Docker service (must show active (running))
sudo systemctl status docker
```
## 3. Loop device partition support configuration

- **Configuration Objective**: Enable the partition scanning feature for Loop devices to ensure automatic identification and creation of image file partition nodes (`max_part` parameter must be greater than 0)

- **Complete Configuration Process**:

- **Complete Configuration Process**:
- 1. Check the current configuration value: `cat /sys/module/loop/parameters/max_part`

- If the return value is 0, execute the following command to modify the GRUB configuration:
    ```bash
    # Edit the GRUB configuration file
    sudo nano /etc/default/grub
    
    # Append loop.max_part=8 to GRUB_CMDLINE_LINUX line (keep existing parameters)
    GRUB_CMDLINE_LINUX="quiet splash loop.max_part=8"
    
    # Save and update GRUB configuration (for UEFI systems use sudo update-grub2)
    sudo update-grub
    
    # Restart the system to apply the configuration
    sudo reboot
    ```

- 2. Verify the configuration after restart:
`cat /sys/module/loop/parameters/max_part  # Result should be greater than 0`

- 3. Verify the configuration after restart: `cat /sys/module/loop/parameters/max_part  # Result should be greater than 0`

# II. Docker Image Building

## 1. Write the Dockerfile

Create a `Dockerfile` in the host machine's working directory and write the following content (pre-installed Rockchip compilation toolchain):

```dockerfile

# Base image: Ubuntu 22.04
FROM ubuntu:22.04

# Environment variable configuration (disable interactive installation)
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Asia/Shanghai

# Install basic system tools
RUN apt-get update && \
apt-get install -y --no-install-recommends \
tzdata sudo vim wget curl ca-certificates gnupg lsb-release software-properties-common

# Install compilation and cross-compilation dependency tools
RUN apt-get install -y --no-install-recommends \
# Basic compilation tools
build-essential gcc-aarch64-linux-gnu bison flex libssl-dev bc \
# Image Packaging and Device Management Tool
rsync kmod cpio xz-utils fakeroot parted udev dosfstools uuid-runtime \
    # Version control and device tree compilation tools
    git-lfs device-tree-compiler \
    # Python environment and dependencies
python2 python3 python-is-python3 python3-pyelftools python3-setuptools
python3-distutils python3-pkg-resources swig libfdt-dev libpython3-dev
Virtualization and Simulation Tools
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support debootstrap
# Other auxiliary tools
    dctrl-tools libelf-dev dwarves gawk gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

# Clean installation cache to reduce image size
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Set container working directory
WORKDIR /workspace

# Default command when container starts (enter bash terminal)
CMD ["/bin/bash"]
```

## 2. Execute mirror build

Run the following command in the directory where the `Dockerfile` is located to build an image named `rockchip-ubuntu-env`:

```bash

docker build -t rockchip-ubuntu-env .
```

- **Parameter Description**:
        `-t rockchip-ubuntu-env`: Specify the image name, can be customized according to needs

- `.`: Indicates that the Dockerfile is located in the current directory

**Build Instructions**: The first build requires downloading the base image and dependencies, which takes a long time (depends on network speed); if you need to rebuild, you can add the `--no-cache` parameter to ignore the cache.

# III. Container Operation and Usage

## 1. Container startup command

Start the container using the following command and mount the necessary host resources to ensure normal compilation and device access:

```bash

docker run --privileged -it --rm \
  -v $(pwd):/workspace \
-v /lib/modules:/lib/modules \
  -v /dev:/dev \
  rockchip-ubuntu-env
```

- **Explanation of Key Parameters**:
        `--privileged`: Grants the container privileged mode, allowing access to host hardware devices

- `-it`: Runs in interactive terminal mode, supporting command-line operations

- `--rm`: Automatically deletes the container after it exits, preventing residual temporary files (this parameter can be removed if the container is to be retained)

- `-v $(pwd):/workspace`: Mount the current host directory to container `/workspace`, achieving two-way file synchronization

- `-v /lib/modules:/lib/modules`: Share the host kernel modules to ensure driver compatibility

- `-v /dev:/dev`: Mount the host device directory, supporting access to physical devices such as development boards and USB drives

## 2. Container environment verification

After entering the container, verify whether the core tools are installed properly using the following command:

```bash

# Verify cross-compiler version
aarch64-linux-gnu-gcc --version

# Verify Python environment
python --version
# Verify device tree compiler
dtc --version
# Verify QEMU Emulation Tool
qemu-system-arm --version
```

## 3. Common Operation Guide

- **File Synchronization**: The host machine's `/workspace` directory is synchronized with the container in real-time, allowing you to edit code on the host machine and perform compilation operations inside the container

- **Permission Management**: File permissions inside the container are consistent with those on the host machine. It is recommended to use a user with the same UID as the host machine to avoid permission issues

- **Container Exit**: You can exit the container by executing the `exit` command. If the `--rm` parameter is enabled, the container will be automatically deleted, and the compiled products will be stored in the host-mounted directory

- **Image Update**: When you need to update the toolchain version, simply re-execute the `docker build` command to generate a new image

# IV. Precautions

- The source code and image size are large, ensure the host machine has sufficient disk space >= 50GB

- The `--privileged` mode is used to support hardware device access

- After upgrading the host machine's kernel, it is recommended to restart the container to synchronize the kernel modules in the `/lib/modules` directory

- If you need to access the network via a proxy when starting a container, you can add environment variables: `--env http_proxy=http://proxy_address:port --env https_proxy=http://proxy_address:port`

- If missing dependencies occur during the compilation process, you can add the corresponding dependency packages in the Dockerfile and rebuild the image

By following these steps, you can quickly set up a standardized Rockchip compilation environment, effectively avoid dependency conflicts caused by differences in the host system, and improve development efficiency and environment consistency.
