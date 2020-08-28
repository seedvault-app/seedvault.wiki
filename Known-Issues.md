# Apps that are stopped do not get backed up

An app that carries [`FLAG_STOPPED`](https://developer.android.com/reference/android/content/pm/ApplicationInfo#FLAG_STOPPED) will be [excluded from backups by the system](http://aosp.opersys.com/xref/android-10.0.0_r41/xref/frameworks/base/services/backup/java/com/android/server/backup/utils/AppBackupUtils.java#111).

This can happen if an app
* has been force-stopped
* has been cleared.
* has just been installed.