### Installing standalone builds

If you are interested in using this application on your existing AOSP installation, it is possible if you have root access to your device.

**Please note that only Android 8.0 and above are supported.**


### Installing

To do this, you'll need to install `app-release-unsigned.apk` from the [latest release](https://github.com/stevesoltys/backup/releases) and install it in `/system/priv-app`. After installing, you'll need to whitelist the application permissions / services.

1. Download the release binaries:
```
# wget https://github.com/stevesoltys/backup/releases/download/0.1.0/app-release-unsigned.apk
# wget https://github.com/stevesoltys/backup/releases/download/0.1.0/permissions_com.stevesoltys.backup.xml
# wget https://github.com/stevesoltys/backup/releases/download/0.1.0/whitelist_com.stevesoltys.backup.xml
```

2. Copy the release binaries to your Android device:
```
# adb push app-release-unsigned.apk /sdcard/
# adb push permissions_com.stevesoltys.backup.xml /sdcard/
# adb push whitelist_com.stevesoltys.backup.xml /sdcard/
```

3. Install the release binaries to your Android device:
```
# adb shell
# su
# mv /sdcard/app-release-unsigned.apk /system/priv-app/Backup.apk
# mv /sdcard/whitelist_com.stevesoltys.backup.xml /system/etc/sysconfig
# mv /sdcard/permissions_com.stevesoltys.backup.xml /system/etc/permissions
```

4. Reboot the device. The application should be installed!