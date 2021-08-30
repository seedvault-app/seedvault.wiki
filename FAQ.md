# Why do some apps not allow to get backed up?

Android gives apps the option to [opt-out of](https://developer.android.com/guide/topics/data/autobackup#EnablingAutoBackup) [the system backup](https://developer.android.com/guide/topics/manifest/application-element#allowbackup). Many privacy respecting apps used this option to prevent user data ending up on Google servers. Unfortunately, this also affects encrypted backups done via Seedvault as the opt-out is enforced by the system.

It is not yet widely known that backups can now be **encrypted** with a device key and even [Google claims that it can not access backup data](https://security.googleblog.com/2018/10/google-and-android-have-your-back-by.html) [[audit](https://www.nccgroup.com/us/our-research/android-cloud-backuprestore/?research=Public+Reports)]. Instead of opting out completely, app developers can say that their app [should only get backed up, if the backup is encrypted](https://developer.android.com/guide/topics/data/autobackup#define-device-conditions).

So if you are annoyed that your favorite app is not included in backups, you can contact the app's developers and make them aware of this option. For example, [this is](https://github.com/grote/Transportr/commit/4dc38f429f75909a088d8bd8a5b3b5ddd8030f71) how the Transportr app enabled only encrypted backups.

However, keep in mind that some security critical apps such as [Signal](https://signal.org/) or [Briar](https://briarproject.org/) might still have good reasons to opt-out of backup completely.

# Why do apps not get backed up when not recently used?

An app that carries [`FLAG_STOPPED`](https://developer.android.com/reference/android/content/pm/ApplicationInfo#FLAG_STOPPED) will be [excluded from backups by the system](http://aosp.opersys.com/xref/android-11.0.0_r3/xref/frameworks/base/services/backup/java/com/android/server/backup/utils/AppBackupUtils.java#111).

This can happen if an app
* has been force-stopped (e.g. by the user in settings or a task killer)
* has been cleared
* has just been installed (and was not yet used)

A user can notice this by looking at the timestamp of the apps in the "App backup status" page. However, if an app gets used, it will not be stopped and thus get backed up.


# Where is my backup stored?

It is saved in the `.SeedVaultAndroidBackup` directory in your chosen backup location. On non-Windows systems this is a hidden folder due to the `.` prefix. As syncing hidden files is disabled in the Nextcloud desktop clients by default, the backup data does not end up on your connected desktop clients. If you have the synchronization of hidden files enabled and use Nextcloud, it is recommend to put `.SeedVaultAndroidBackup` on your exclude list.
