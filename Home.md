# How to use a QTRB Release package (precomplied binaries)? 

This is the easier way to use QTRB. You will download an existing package.

## Requirements
 * 64-bit Linux host computer with 12 GB disk space available
 * Raspberry Pi 3
 * 8 GB sdcard

## Download 
1. Download the qtrb release files from the Release page (e.g: v0.1):
  * qtrb_host_v0.1.zip (22 MB): x64 Qt tools  (moc, rcc, qmake, ...) for rpi3
  * qtrb_sysroot_v0.1.zip (1.8 GB): rpi3 OS and cross-compilation sysroot
  * qtrb_device_v0.1.zip (82 MB): Qt include and ARM libs (libQt5Core.so, libQt5Gui.so, ...) for rpi3 (optional)

2. Prepare your host computer:
```bash
sudo mkdir /opt/qtrb
sudo chown -R $USER:$USER /opt/qtrb
```

3. Unzip sysroot (7.2GB) on your host (desktop computer) to /opt/qtrb:
```bash
unzip qtrb_sysroot_v0.1.zip -d /
unzip qtrb_host_v0.1.zip -d /
unzip qtrb_device_v0.1.zip -d /
```

4. Download rpi toolchain (1.2 GB):
```bash
git clone --depth=1 -b master https://github.com/raspberrypi/tools /opt/qtrb/toolchain
```

5. Copy sysroot to the sdcard. WARNING: check the output file! (e.g: /dev/sdf)
```
sudo dd bs=4M if=/opt/qtrb/qtrb_v0.1.img of=/dev/sdX conv=fsync status=progress
```

## Mount sysroot
```bash
SYSROOT=/opt/qtrb/sysroot
SYSROOT_IMG_FILENAME=/opt/qtrb/qtrb_v0.1.img
mkdir -p $SYSROOT
sudo losetup -P /dev/loop0 $SYSROOT_IMG_FILENAME
sudo mount /dev/loop0p2 $SYSROOT
```

## Build your Qt Rpi application from your desktop
TODO

## Copy your Qt Rpi application to your Raspberry Pi
TODO

## Unmount sysroot
```bash
sudo umount $SYSROOT
sudo losetup -d /dev/loop0
```