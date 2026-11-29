# Android APK Builder (Java/Kotlin + C++/NDK)

A phone-friendly GitHub Actions builder. Upload Android project files, loose C/C++ files, or a ZIP; push to `main`; download the APK from the Actions run.

## Upload options

### 1. Loose C/C++ source files
- Create/use the `incoming/` folder.
- Upload your `.cpp`, `.cc`, `.c`, `.h`, or `.hpp` files into it.
- Keep related folders together if your code uses relative includes.
- Commit the changes to `main`.

The workflow copies these files into the Android template's native source folder and compiles them with Android NDK + CMake.

### 2. ZIP containing C/C++ source files
- Upload the ZIP into the repository root or `incoming/`.
- Commit it to `main`.

The workflow extracts the ZIP during the build. If it contains a complete Android Gradle project (a `settings.gradle` or `settings.gradle.kts` file), that project is built. Otherwise, its contents are treated as native source input for this template.

### 3. ZIP containing a complete Android project
Upload the ZIP into the repository root or `incoming/`. The workflow extracts it, finds the Gradle project root, and runs `assembleDebug`.

## Download the APK
1. Open the repository's **Actions** tab.
2. Open the newest **Build Android APK** run.
3. Wait for the green success status.
4. Under **Artifacts**, download `android-debug-apk`.

You can also run the workflow manually from **Actions → Build Android APK → Run workflow**.

## Native C++ notes
- The template uses Android Gradle Plugin 8.5.2, Gradle 8.7, NDK 27.2.12479018 and CMake 3.22.1.
- Uploaded C/C++ sources are compiled into `libnative-lib.so` and packaged in the APK.
- This generic mode compiles source files; it cannot automatically infer arbitrary third-party libraries, custom build systems, or an application-specific JNI interface. Those can be wired in after inspecting your actual source ZIP.
- If your C++ code is a desktop executable with its own `main()`, it may need adapting to Android/JNI before it can function as an Android app. Compilation alone does not automatically create an Android UI.

## Important
This repository is currently **public**. Files committed here are visible to everyone. Change its visibility to **Private** in GitHub repository Settings before uploading private or proprietary source code.
