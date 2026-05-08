# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
CobWeb is an Android library + demo app providing an animated spider-web (蛛网) background widget (`CobWebView`). Two Gradle modules: `app` (demo) and `cobwebview` (library).

### Environment requirements
- **JDK 8** (`JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`): Required by AGP 3.4.2. JDK 11+ will NOT work for this Gradle/AGP version.
- **Android SDK** (`ANDROID_HOME=/opt/android-sdk`): Platform API 26 and build-tools are installed.
- Environment variables are set in `~/.bashrc`.

### Build & test commands
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export ANDROID_HOME=/opt/android-sdk

./gradlew assembleDebug    # Build debug APK
./gradlew test             # Run unit tests
./gradlew lint             # Run Android lint
./gradlew build            # Full build (debug + release + tests + lint)
```

### Key gotchas
- The original project used `jcenter()` (shutdown) and AGP 2.3.3 (no longer on any Maven repo). The build files have been migrated to use `google()` + `mavenCentral()` with AGP 3.4.2 / Gradle 5.1.1.
- Build-tools 26.0.1 is specified in module build.gradle files but AGP 3.4.2 auto-upgrades to 28.0.3 (warning is expected and harmless).
- This is a pure Android UI project with no backend services, databases, or network dependencies.
- No Android emulator is available in Cloud Agent VMs, so instrumented tests (`connectedAndroidTest`) cannot run. Only unit tests (`test`) and lint are executable.
- APK outputs are at `app/build/outputs/apk/debug/app-debug.apk` and `app/build/outputs/apk/release/app-release-unsigned.apk`.
