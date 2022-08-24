This page documents instructions required to upstream Seedvault to support a new Android release. Certain caveats are also mentioned, which a developer might encounter hampering the development.

## Upgrading build dependencies

Seedvault aims to support building via both AOSP and Gradle build systems for maximum compatibility with OS based on AOSP and ease of development via Android Studio. However, due to AOSP often using older libraries, there is a high chance of mismatch between both build systems resulting in unidentifiable bugs only affecting a specific build system. To mitigate this issue, Seedvault syncs the same dependencies version used by the AOSP.

All significant dependencies that should be kept in sync between AOSP and Gradle can be found in the [dependencies.gradle](https://github.com/seedvault-app/seedvault/blob/android13/gradle/dependencies.gradle) file. In addition, all dependencies have a comment directing to the dependency's origin in AOSP, where they can be found for the specific release. To upstream these dependencies, navigate to the same file path for the new Android release, upgrade the version, and comment as required.

> Ensure that the version used in AOSP is also available for Gradle and supports the new Android release. Quite often, AOSP can be using a release that was not publicly released. In such cases, prefer using an older version available for Gradle.

Specific dependencies are unavailable in AOSP and thus requires importing their respective release in Seedvault locally. At the time of writing this documentation, the libs that should be updated with a new Android release are:

|Blueprint|Library|Source|
|---|---|---|
|[libs/koin-android/Android.bp](https://github.com/seedvault-app/seedvault/blob/android13/libs/koin-android/Android.bp)|[libs/koin-android](https://github.com/seedvault-app/seedvault/tree/android13/)|[InsertKoinIO/koin](https://github.com/InsertKoinIO/koin)|
|[libs/Android.bp](https://github.com/seedvault-app/seedvault/blob/android13/libs/Android.bp)|[libs/kotlin-bip39-jvm-1.0.4.jar](https://github.com/seedvault-app/seedvault/blob/android13/libs/kotlin-bip39-jvm-1.0.4.jar)|[zcash/kotlin-bip39](https://github.com/zcash/kotlin-bip39)|
|[storage/lib/Android.bp](https://github.com/seedvault-app/seedvault/blob/android13/storage/lib/Android.bp#L40)|[storage/lib/libs/tink-android-1.7.0.jar](https://github.com/seedvault-app/seedvault/blob/android13/storage/lib/libs/tink-android-1.7.0.jar)|[google/tink](https://github.com/google/tink)|

## Upgrading test dependencies

Tests in Seedvault are only supported in the Gradle build system, allowing much greater flexibility to upstream and use the required dependencies. All modules have required unit and instrumentation tests covering most of the code. Locate and upgrade these dependencies in the individual module's `build.gradle` file.

> Some test dependencies such as `robolectric` might be behind on supporting the latest Android release or might cause tests to fail. Ensure all tests are still passing after upgrading these dependencies.

## Regenerating required JARs from AOSP

Other than public APIs, Seedvault also uses specific private or system-only APIs that are required to work correctly. Unfortunately, these APIs are unavailable in the SDK and must be generated manually from AOSP. To do this, [sync the new Android release tag (AOSP)](https://source.android.com/docs/setup/build/downloading) and [create a build](https://source.android.com/docs/setup/build/building) (user preferred) that would pack all the classes into specific `.jar` files.

At the time of writing this documentation, the `.jar` files that should be updated with a new Android release are:

|JAR|AOSP|
|---|---|
|[app/libs/android.jar](https://github.com/seedvault-app/seedvault/blob/android13/app/libs/android.jar)|`out/target/common/obj/JAVA_LIBRARIES/framework-minus-apex_intermediates/classes.jar`|
|[app/libs/libcore.jar](https://github.com/seedvault-app/seedvault/blob/android13/app/libs/libcore.jar)|`out/target/common/obj/JAVA_LIBRARIES/core-libart.com.android.art_intermediates/classes.jar`|
|[contactsbackup/libs/com.android.vcard.jar](https://github.com/seedvault-app/seecontactsbackup/libs/dvault/blob/android13/contactsbackup/libs/com.android.vcard.jar)|`out/target/common/obj/JAVA_LIBRARIES/com.android.vcard_intermediates/classes.jar`|

> The path mentioned in AOSP is for `user` builds and may be different in the case of other build types.

## Helpful Links

- [gradle: Bump kotlin and dependencies version for Android 13](https://github.com/seedvault-app/seedvault/commit/c48aa73ad024ccbda8e53ccaa4515239d5199935)
- [Upgrade more dependencies for Android 13](https://github.com/seedvault-app/seedvault/commit/6ea33632cd2b76aef857962dc1ec55a98ae54d22)