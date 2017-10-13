### Requirements
- The [CopperheadOS build dependencies](https://copperhead.co/android/docs/building#build-dependencies).

### Building
Building this application with CopperheadOS will be very similar to a standard build, the main difference being that you will use a local version of the platform manifest to synchronize the source tree, rather than [the official one](https://github.com/CopperheadOS/platform_manifest).

1. Clone the official CopperheadOS manifest:
```
git clone https://github.com/CopperheadOS/platform_manifest.git
```

2. Check out the tag or branch that you are interested in using:
```
cd platform_manifest
git checkout oreo-r3-release
vim default.xml
```

3. Add a remote entry for my Github account, or fork this application and use your own:
```
<remote  name="stevesoltys-github"
    fetch="https://github.com/stevesoltys/"
    revision="refs/heads/master" />
```

4. Find the current backup application entry and switch to the new remote:
```
<project path="packages/apps/Backup" name="platform_packages_apps_Backup" remote="stevesoltys-github" />
```

5. Commit the changes:
```
git add default.xml
git commit -m "Switch backup application to external remote"
cd ..
```

6. Create the CopperheadOS directory and synchronize the source tree using the local manifest:
```
mkdir copperheados
mv platform_manifest copperheados
cd copperheados
repo init -u platform_manifest -b oreo-r3-release
repo sync -j32
```

7. Once the source tree is finished synchronizing, add the `Backup` entry to `PRODUCT_PACKAGES`:
```
vim build/target/product/core.mk
```
```
...
PRODUCT_PACKAGES += \
    Backup \
    BasicDreams \
...
```

8. Continue the build as per usual, starting from [here](https://copperhead.co/android/docs/building#setting-up-the-build-environment). When the build is completed, [install CopperheadOS](https://copperhead.co/android/docs/install). This application will now be included in the operating system!