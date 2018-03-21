This is the hardest way to use QTRB. You should maybe use the precompiled binaries from the Release page.

You will download Qt sources, configure and build it yourself. So you can tweak it like you want using the QTRB helper scripts.

1. Download 2017-09-07-raspbian-stretch and copy it on a sdcard

2. Boot up the Raspberry pi with this sdcard
  * expand file system
  * enable SSH
  * do the apt-get update / rpi-update
  * shutdown the RPi and eject the sdcard

3. On your host, backup the sdcard to a sysroot .img file (e.g: qtrb_v0.1.img)

4. Fix the sysroot relative links:
```bash
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod u+x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot
```

5. Then you can use the scripts concerning mount / configure / build / etc