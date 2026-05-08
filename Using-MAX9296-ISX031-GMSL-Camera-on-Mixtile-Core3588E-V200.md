# Using a MAX9296 ISX031 GMSL Camera on Mixtile Core3588E V200

This guide describes how to use a **MAX9296 + ISX031 GMSL camera** on **Mixtile Core3588E V200**. Core3588E is based on the Rockchip **RK3588** SoC. The firmware used in this guide is based on Ubuntu 24.04 desktop.

References:

- Waveshare MAX9296-GMSL-Camera-Board Wiki: https://www.waveshare.com/wiki/MAX9296-GMSL-Camera-Board
- Mixtile Core3588E raw image flashing guide: https://www.mixtile.com/docs/upgrade-core-3588e-firmware-using-raw-image/
- Driver commit: https://github.com/mixtile-rockchip/linux/commit/c4ca075bcc537ca46e00759a8bf737a32d50aa99

## 1. Hardware

Required hardware:

- Mixtile Core3588E V200
- MAX9296 GMSL Camera Board
- ISX031 GMSL camera
- Display monitor
- Keyboard and mouse
- USB flashing cable
- Power supply

The MAX9296-GMSL-Camera-Board is a GMSL camera adapter board using a MAX9296A deserializer. It supports GMSL cameras such as ISX031. The ISX031 camera is connected through the MAX9296 board and outputs video to the CSI interface of Core3588E.

## 1.1 MAX9296-GMSL-Camera-Board Connection

Refer to the Waveshare MAX9296-GMSL-Camera-Board hardware connection guide:

1. Use the supplied 22-pin CSI FPC cable to connect the CSI output of the MAX9296-GMSL-Camera-Board to the CAM0 or CAM1 connector on Mixtile Core3588E V200.
2. The firmware uses CAM0 by default. If the board is connected to CAM1, update the overlay in `/boot/extlinux/extlinux.conf` as described later in this guide.
3. Connect the ISX031 GMSL camera to the GMSL input connector on the MAX9296-GMSL-Camera-Board.
4. Connect external DC power to the MAX9296-GMSL-Camera-Board. According to the Waveshare documentation, the board supports a 12V to 20V DC input. A typical setup uses a Y-type power cable to power both the host board and the GMSL adapter board, but separate power supplies can also be used.
5. For high-resolution cameras or high CSI data rates, use a short 22-pin FPC cable. Long cables or impedance mismatch may cause CSI CRC, ECC, or frame start/frame end errors.

Power on Core3588E after the hardware connection is complete.

## 2. Firmware

Firmware download URL:

```text
https://downloads.mixtile.com/core3588e/image/core3588e-v200-gmls2-max9296-isx031/ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img.xz
```

Decompress the image after downloading:

```bash
xz -dk ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img.xz
```

The decompressed raw image file is:

```bash
ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img
```

This is a **raw image**. It cannot be installed by copying files directly. The Core3588E must enter **Loader mode**, and the image must be flashed using the Rockchip upgrade tool.

## 3. Flash the Raw Firmware Image

The `ubuntu-24.04-preinstalled-desktop-arm64-mixtile-core3588e.img` firmware is a raw image. Core3588E must enter Loader mode and the image must be flashed with the Rockchip upgrade tool.

For the flashing procedure, refer to the official Mixtile documentation:

```text
https://www.mixtile.com/docs/upgrade-core-3588e-firmware-using-raw-image/
```

## 4. Default Camera Interface

The firmware uses the **CAM0** interface by default. The corresponding overlay is:

```text
mixtile-core3588e-v200-cam0-isx031.dtbo
```

The boot configuration file is:

```bash
/boot/extlinux/extlinux.conf
```

The default `label l0` section should contain an entry similar to:

```text
fdtoverlays /lib/firmware/6.1.0-1027-rockchip/device-tree/rockchip/overlay/mixtile-core3588e-v200-cam0-isx031.dtbo
```

## 5. Switch to CAM1

To use the **CAM1** interface, edit `/boot/extlinux/extlinux.conf`.

Open the file:

```bash
sudo vi /boot/extlinux/extlinux.conf
```

In the `label l0` section, replace:

```text
mixtile-core3588e-v200-cam0-isx031.dtbo
```

with:

```text
mixtile-core3588e-v200-cam1-isx031.dtbo
```

Save the file.

Important: After changing the camera overlay, power cycle both the camera and the board.

## 6. Camera Preview Test

Connect a display monitor, boot into the Ubuntu desktop, and open Terminal.

Run the following command to preview the camera stream:

```bash
gst-launch-1.0 -v \
  v4l2src device=/dev/video0 io-mode=mmap ! \
  "video/x-raw,format=UYVY,width=1920,height=1536,framerate=5/1" ! \
  videoconvert ! \
  glimagesink sync=false
```

## 7. Check the Camera Device

If `v4l2-ctl` is not installed, install `v4l-utils` first:

```bash
sudo apt install v4l-utils
```

List V4L2 devices:

```bash
ls -l /dev/video*
```

Check supported formats on `/dev/video0`:

```bash
v4l2-ctl -d /dev/video0 --all
v4l2-ctl -d /dev/video0 --list-formats-ext
```

Capture one raw frame:

```bash
v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=1920,height=1536,pixelformat=UYVY \
  --stream-mmap=4 \
  --stream-count=1 \
  --stream-to=/root/cam.raw
```

Convert the raw frame to JPG:

```bash
ffmpeg -f rawvideo \
  -pixel_format uyvy422 \
  -video_size 1920x1536 \
  -i /root/cam.raw \
  -frames:v 1 /root/cam.jpg
```

## 8. Driver Information

MAX9296 ISX031 support has been added to the Mixtile Rockchip Linux `noble` branch.

Related commit:

```text
c4ca075bcc537ca46e00759a8bf737a32d50aa99
```

The commit includes:

- CAM0 overlay: `mixtile-core3588e-v200-cam0-isx031.dts`
- CAM1 overlay: `mixtile-core3588e-v200-cam1-isx031.dts`
- MAX9296 fixed YUV driver: `drivers/media/i2c/max9296_fixed_yuv.c`
- Rockchip overlay Makefile updates
- media i2c Kconfig and Makefile updates
- Ubuntu kernel config update

Source reference:

```text
https://github.com/mixtile-rockchip/linux/commit/c4ca075bcc537ca46e00759a8bf737a32d50aa99
```

## 9. FAQ

### 10.1 No Camera Preview

Check whether the camera device exists:

```bash
ls -l /dev/video0
```

Check supported formats:

```bash
v4l2-ctl -d /dev/video0 --list-formats-ext
```

Check whether the correct overlay is loaded in extlinux:

```bash
cat /boot/extlinux/extlinux.conf
```

### 10.2 CAM0/CAM1 Change Does Not Take Effect

After editing `/boot/extlinux/extlinux.conf`, power cycle both the camera and the board.

### 10.3 CSI Errors in dmesg

Check kernel logs:

```bash
dmesg | grep -Ei "csi|cif|mipi|max9296|isx031"
```

If the preview works correctly, occasional CSI warnings can usually be ignored during early validation. If the image is corrupted or no image is displayed, check:

- Whether the CAM0/CAM1 overlay matches the actual connector
- Whether the GMSL camera cable is firmly connected
- Whether the MAX9296 board power supply is stable
- FPC/CSI cable orientation and length
- Whether both the camera and the board were power cycled after changing the overlay
