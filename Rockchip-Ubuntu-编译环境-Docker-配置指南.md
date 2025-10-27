# Rockchip Ubuntu 编译环境 Docker 配置指南

# 一、环境准备前提条件

在搭建Rockchip编译环境前，需确保宿主机满足以下基础条件，保障Docker镜像构建与容器运行的兼容性和稳定性。

## 1. 宿主机系统要求

- **系统类型**：Debian或Ubuntu操作系统（推荐Ubuntu 20.04/22.04版本）

- **架构要求**：x86_64（64位）架构

- **验证命令**：
```bash
# 查看系统版本信息
cat /etc/os-release
```
# 查看系统架构（需返回x86_64）
```bash
uname -m
```

## 2. Docker引擎安装

- **核心要求**：宿主机已安装Docker引擎，且服务处于正常运行状态

- **安装步骤（Debian/Ubuntu通用）**：
```bash
# 1. 更新系统包索引
sudo apt-get update

# 2. 安装依赖包
sudo apt-get install -y ca-certificates curl gnupg lsb-release

# 3. 添加Docker官方GPG密钥
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 4. 设置Docker稳定版仓库
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. 安装Docker引擎组件
sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# 6. 启动Docker服务并设置开机自启
sudo systemctl start docker && sudo systemctl enable docker
```

- **安装验证**：
```bash
# 查看Docker版本
docker --version
# 检查Docker服务运行状态（需显示active (running)）
sudo systemctl status docker
```
## 3. Loop设备分区支持配置

- **配置目的**：启用Loop设备的分区扫描功能，确保能自动识别和创建镜像文件分区节点（`max_part`参数需大于0）

- **完整配置流程**：

- **完整配置流程**：
- 1. 检查当前配置值：`cat /sys/module/loop/parameters/max_part`

- 若返回值为0，执行以下命令修改GRUB配置：
    ```bash
    # 编辑GRUB配置文件
    sudo nano /etc/default/grub
    
    # 在GRUB_CMDLINE_LINUX行追加loop.max_part=8（保留原有参数）
    GRUB_CMDLINE_LINUX="quiet splash loop.max_part=8"
    
    # 保存并更新GRUB配置（UEFI系统用sudo update-grub2）
    sudo update-grub
    
    # 重启系统使配置生效
    sudo reboot
    ```

- 2. 重启后验证配置：
            `cat /sys/module/loop/parameters/max_part  # 结果需大于0`

- 3. 重启后验证配置：`cat /sys/module/loop/parameters/max_part  # 结果需大于0`

# 二、Docker镜像构建

## 1. 编写Dockerfile

在宿主机工作目录创建`Dockerfile`文件，写入以下内容（预装Rockchip编译所需工具链）：

```dockerfile

# 基础镜像：Ubuntu 22.04
FROM ubuntu:22.04

# 环境变量配置（禁用交互式安装）
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Asia/Shanghai

# 安装基础系统工具
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    tzdata sudo vim wget curl ca-certificates gnupg lsb-release software-properties-common

# 安装编译及交叉编译依赖工具
RUN apt-get install -y --no-install-recommends \
    # 基础编译工具
    build-essential gcc-aarch64-linux-gnu bison flex libssl-dev bc \
    # 镜像打包与设备管理工具
    rsync kmod cpio xz-utils fakeroot parted udev dosfstools uuid-runtime \
    # 版本控制与设备树编译工具
    git-lfs device-tree-compiler \
    # Python环境及依赖
    python2 python3 python-is-python3 python3-pyelftools python3-setuptools \
    python3-distutils python3-pkg-resources swig libfdt-dev libpython3-dev \
    # 虚拟化与仿真工具
    qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support debootstrap \
    # 其他辅助工具
    dctrl-tools libelf-dev dwarves gawk gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

# 清理安装缓存，减小镜像体积
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# 设置容器工作目录
WORKDIR /workspace

# 容器启动默认命令（进入bash终端）
CMD ["/bin/bash"]
```

## 2. 执行镜像构建

在`Dockerfile`所在目录执行以下命令，构建名为`rockchip-ubuntu-env`的镜像：

```bash

docker build -t rockchip-ubuntu-env .
```

- **参数说明**：
        `-t rockchip-ubuntu-env`：指定镜像名称，可根据需求自定义

- `.`：表示Dockerfile所在路径为当前目录

**构建说明**：首次构建需下载基础镜像及依赖包，耗时较长（取决于网络速度）；如需重新构建，可添加`--no-cache`参数忽略缓存。

# 三、容器运行与使用

## 1. 启动容器命令

使用以下命令启动容器，并挂载宿主机必要资源，确保编译及设备访问正常：

```bash

docker run --privileged -it --rm \
  -v $(pwd):/workspace \
  -v /lib/modules:/lib/modules \
  -v /dev:/dev \
  rockchip-ubuntu-env
```

- **关键参数解释**：
        `--privileged`：赋予容器特权模式，允许访问宿主机硬件设备

- `-it`：以交互式终端模式运行，支持命令行操作

- `--rm`：容器退出后自动删除，避免残留临时文件（需保留容器可移除该参数）

- `-v $(pwd):/workspace`：挂载宿主机当前目录到容器`/workspace`，实现文件双向同步

- `-v /lib/modules:/lib/modules`：共享宿主机内核模块，保证驱动兼容性

- `-v /dev:/dev`：挂载宿主机设备目录，支持访问开发板、U盘等物理设备

## 2. 容器内环境验证

进入容器后，通过以下命令验证核心工具是否正常安装：

```bash

# 验证交叉编译器版本
aarch64-linux-gnu-gcc --version
# 验证Python环境
python --version
# 验证设备树编译器
dtc --version
# 验证QEMU仿真工具
qemu-system-arm --version
```

## 3. 常用操作指南

- **文件同步**：宿主机与容器`/workspace`目录实时同步，可在宿主机编辑代码，容器内执行编译操作

- **权限管理**：容器内文件权限与宿主机一致，建议使用与宿主机相同UID的用户进行操作，避免权限问题

- **容器退出**：执行`exit`命令即可退出容器，若启用`--rm`参数，容器会自动删除，编译产物保存在宿主机挂载目录

- **镜像更新**：当需要更新工具链版本时，重新执行`docker build`命令即可生成新镜像

# 四、注意事项

- 源代码和镜像体积较大，需确保宿主机有足够的磁盘空间 >= 50GB

- `--privileged`模式用于支持硬件设备访问

- 宿主机内核升级后，建议重新启动容器以同步`/lib/modules`目录的内核模块

- 如需通过代理访问网络，启动容器时可添加环境变量：`--env http_proxy=http://代理地址:端口 --env https_proxy=http://代理地址:端口`

- 编译过程中若出现依赖缺失，可在Dockerfile中添加对应依赖包后重新构建镜像

通过以上步骤，可快速搭建标准化的Rockchip编译环境，有效避免因宿主机系统差异导致的依赖冲突问题，提升开发效率与环境一致性。
