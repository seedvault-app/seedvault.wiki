## This is likely outdated - GrapheneOS may soon include this application in its source tree.

### Requirements
- [GrapheneOS build dependencies](https://grapheneos.org/build#build-dependencies)

### Building
Building GrapheneOS with this application will be similar to a standard build, except you will use a local manifest to synchronize the source tree, rather than [the official one](https://github.com/GrapheneOS/platform_manifest).

1. Clone the official GrapheneOS manifest:
```
# git clone https://github.com/GrapheneOS/platform_manifest.git
```

2. Check out the tag or branch that you are interested in using:
```
# cd platform_manifest
# git checkout oreo-r3-release
# vim default.xml
```

3. Add a remote entry for my Github account, or fork this application and use your own:
```
<remote  name="stevesoltys-github"
    fetch="https://github.com/stevesoltys/"
    revision="refs/heads/master" />
```

4. Find the current backup application entry and switch to the new remote:
```
<project path="packages/apps/Seedvault" name="seedvault-prebuilt" remote="stevesoltys-github" />
```

5. Commit the changes:
```
# git add default.xml
# git commit -m "Switch backup application to external remote"
# cd ..
```

6. Create the GrapheneOS directory and synchronize the source tree using the local manifest:
```
# mkdir grapheneos
# mv platform_manifest grapheneos
# cd grapheneos
# repo init -u platform_manifest -b oreo-r3-release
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

8. Continue the build as per usual, starting from [browser and webview](https://grapheneos.org/build#browser-and-webview).