### 20_mount_sysroot.sh displays a "Illegal instruction" error
Check the [issue #1](https://github.com/GuillaumeLazar/qtrb/issues/1)
```bash
sudo sed -i '/./s/^/#/g' $SYSROOT/etc/ld.so.preload
```
### cannot find crt1.o: No such file or directory / cannot find -lGLESv2 during the compilation
Your sysroot is not well mounted on your desktop!
