### Requirements
- Only Android 11 is currently supported in the development branches
- For Android 10 or 9, use the `android10` or `android9` branches.
- [AOSP build dependencies](https://source.android.com/setup/build/requirements)

### Building
Building AOSP with this application will be similar to a standard build, except you will use a local manifest to synchronize the source tree, rather than [the official one](https://android.googlesource.com/platform/manifest).

1. Clone the official AOSP manifest:
```
# git clone https://android.googlesource.com/platform/manifest.git
```

2. Check out the tag or branch that you are interested in using:
```
# cd platform_manifest
# git checkout master
# vim default.xml
```

3. Add a remote entry for my Github account, or fork [the prebuilt repository](https://github.com/stevesoltys/seedvault-prebuilt) and use your own:
```
<remote name="stevesoltys-github"
    fetch="https://github.com/stevesoltys/"
    revision="refs/heads/master" />
```

4. Add a new project entry for the backup application:
```
<project path="packages/apps/Seedvault" name="seedvault-prebuilt" remote="stevesoltys-github" />
```

5. Commit the changes:
```
# git add default.xml
# git commit -m "Add backup application"
# cd ..
```

6. Create the AOSP directory and synchronize the source tree using the local manifest:
```
# mkdir aosp
# mv platform_manifest aosp
# cd aosp
# repo init -u platform_manifest -b master
# repo sync -j32
```

7. Once the source tree is finished synchronizing, add the `Seedvault` entry to `PRODUCT_PACKAGES`:
```
# vim build/target/product/core.mk
```
```
...
PRODUCT_PACKAGES += \
    Seedvault \
    BasicDreams \
...
```

8. Add or replace the transport in `overlay/common/frameworks/base/packages/SettingsProvider/res/values/default.xml`:

```xml
<bool name="def_backup_enabled">true</bool>
<string name="def_backup_transport" translatable="false">com.stevesoltys.seedvault.transport.ConfigurableBackupTransport</string>
```

9. Bump the settings version and set the backup transport programmatically, as done here: https://gitlab.com/calyxos/platform_frameworks_base/commit/9738a0c752dd75b1c6146882e2ca53a2232e7148

    Make sure the settings `currentVersion` variable is incremented correctly for your personal source tree - don't blindly copy the above.

9. Continue the build as per usual, starting from [Preparing to Build](https://source.android.com/setup/build/building).

#  Notes
If you'd like, you can ignore steps 8 and 9, but after installation you will need to manually set the transport through ADB on each device that you install the AOSP build on:

```
# adb shell bmgr enable true
# adb shell bmgr transport com.stevesoltys.seedvault.transport.ConfigurableBackupTransport
```