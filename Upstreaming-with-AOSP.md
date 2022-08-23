This page documents instructions required to upstream Seedvault to support a new Android release. Certain caveats are also mentioned, which a developer might encounter hampering the development.

## Upstreaming dependencies

Seedvault aims to support building via both AOSP and Gradle build systems for maximum compatibility with OS based on AOSP and ease of development via Android Studio. Due to AOSP often using older libraries, there is a high chance of mismatch between both build systems resulting in unidentifiable bugs only affecting a specific build system. To mitigate this issue, Seedvault syncs the same dependencies version used by the AOSP.

All significant dependencies that should be kept in sync between AOSP and Gradle can be found in the [dependencies.gradle](https://github.com/seedvault-app/seedvault/blob/android13/gradle/dependencies.gradle) file. All dependencies have a comment directing to the dependency's origin in AOSP, where they can be found for the specific release. To upstream these dependencies, navigate to the same file path for the new Android release, upgrade the version, and comment as required.

> Ensure that the version used in AOSP is also available for Gradle and supports the new Android release. Quite often, AOSP can be using a release that was not publicly released. In such cases, prefer using an older version available for Gradle.

## Regenerating APIs JAR from AOSP

Other than public APIs, Seedvault also uses specific private or system-only APIs that are required to work correctly. These APIs are unavailable in the SDK and must be generated manually from AOSP. To do this, [sync the new Android release tag (AOSP)](https://source.android.com/docs/setup/build/downloading) and [create a build](https://source.android.com/docs/setup/build/building) (user preferred) that would pack all the classes into specific `.jar` files.

At the time of writing this documentation, the [app](https://github.com/seedvault-app/seedvault/tree/android13/app) and [contactsbackup](https://github.com/seedvault-app/seedvault/tree/android13/contactsbackup) module hosts these `.jar` file which should be updated with the new Android release.

- libs: [app/libs/android.jar](https://github.com/seedvault-app/seedvault/blob/android13/app/libs/android.jar) | AOSP: `out/target/common/obj/JAVA_LIBRARIES/framework-minus-apex_intermediates/classes.jar`
- libs: [app/libs/libcore.jar](https://github.com/seedvault-app/seedvault/blob/android13/app/libs/libcore.jar) | AOSP: `out/target/common/obj/JAVA_LIBRARIES/core-libart.com.android.art_intermediates/classes.jar`
- libs: [contactsbackup/libs/com.android.vcard.jar](https://github.com/seedvault-app/seecontactsbackup/libs/dvault/blob/android13/contactsbackup/libs/com.android.vcard.jar) | AOSP: `out/target/common/obj/JAVA_LIBRARIES/com.android.vcard_intermediates/classes.jar`

> The path mentioned in AOSP is for `user` builds and may be different in the case of other build types.

## Helpful Links

- [gradle: Bump kotlin and dependencies version for Android 13](https://github.com/seedvault-app/seedvault/commit/c48aa73ad024ccbda8e53ccaa4515239d5199935)
- [Upgrade more dependencies for Android 13](https://github.com/seedvault-app/seedvault/commit/6ea33632cd2b76aef857962dc1ec55a98ae54d22)