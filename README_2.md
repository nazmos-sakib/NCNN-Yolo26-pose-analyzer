# NCNN implementation tutorial

```bash
UI/ViewModel
     ↓
YoloPoseRepository
     ↓
JNI Bridge (C++)
     ↓
NCNN Runtime
     ↓
YOLO26 Pose Model (.param + .bin)
```

Unlike TensorFlow Lite, NCNN is **not added through Gradle**.

An NCNN Android app consists of:

```text
Kotlin UI
     ↓
JNI bridge (C++)
     ↓
libncnn.so
     ↓
YOLO model (.param + .bin)
```

So you need:

1. Android project (Kotlin)
2. CMake enabled
3. A native C++ library (`native-lib.cpp`)
4. `libncnn.so`
5. Your model files (`.param`, `.bin`)
6. JNI functions to communicate with Kotlin

---

# Step 1 — Download NCNN Shared Package

Since you already downloaded:

```text
ncnn-android-vulkan-shared.zip
```

Extract it.

Inside you'll see something like:

```text
arm64-v8a/libncnn.so
armeabi-v7a/libncnn.so
x86/libncnn.so
x86_64/libncnn.so
include/
```

---

# Step 2 — Create `jniLibs`

Inside your Android module (`app`) create:

```text
app/
 └── src/
     └── main/
         └── jniLibs/
```

Inside it create:

```text
jniLibs/
    arm64-v8a/
    armeabi-v7a/
```

Copy:

```text
libncnn.so
```

from the zip into each ABI folder:

```text
app/src/main/jniLibs/arm64-v8a/libncnn.so
app/src/main/jniLibs/armeabi-v7a/libncnn.so
```

---

# Step 3 — Create Native Source Folder

Create:

```text
app/src/main/cpp/
```

Inside create:

```text
native-lib.cpp
CMakeLists.txt
```

---

# Step 4 — Copy Header Files

From:

```text
ncnn-android-vulkan-shared/include/ncnn
```

copy the whole folder into:

```text
app/src/main/cpp/ncnn/
```

Result:

```text
cpp/
    native-lib.cpp
    CMakeLists.txt
    ncnn/
        net.h
        mat.h
        layer.h
        ...
```

---

# Step 5 — Enable CMake

Inside:

### app/build.gradle.kts

add:

```kotlin
android {

    defaultConfig {

        externalNativeBuild {
            cmake {
                cppFlags += ""
            }
        }

        ndk {
            abiFilters += listOf(
                "arm64-v8a",
                "armeabi-v7a"
            )
        }
    }

    externalNativeBuild {
        cmake {
            path = file("src/main/cpp/CMakeLists.txt")
        }
    }
}
```

---

# Step 6 — Create CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.22.1)

project("yourapp")

add_library(
        native-lib
        SHARED
        native-lib.cpp)

add_library(
        ncnn
        SHARED
        IMPORTED)

set_target_properties(
        ncnn
        PROPERTIES
        IMPORTED_LOCATION
        ${CMAKE_SOURCE_DIR}/src/main/jniLibs/${ANDROID_ABI}/libncnn.so)

target_include_directories(
        native-lib PRIVATE
        ${CMAKE_SOURCE_DIR}/src/main/cpp/ncnn)

find_library(log-lib log)

target_link_libraries(
        native-lib
        ncnn
        ${log-lib})
```

---

# Step 7 — Create Simple Test

### native-lib.cpp

```cpp
#include <jni.h>
#include <string>
#include "net.h"

extern "C"
JNIEXPORT jstring JNICALL
Java_com_example_yourapp_MainActivity_stringFromJNI(
        JNIEnv* env,
        jobject /* this */) {

    ncnn::Net net;

    return env->NewStringUTF("NCNN loaded successfully");
}
```

Replace:

```cpp
Java_com_example_yourapp_MainActivity_stringFromJNI
```

with your package name.

Example:

```cpp
Java_com_fire_gesturecontroller_MainActivity_stringFromJNI
```

---

# Step 8 — Load Native Library

In Kotlin:

```kotlin
class MainActivity : ComponentActivity() {

    companion object {
        init {
            System.loadLibrary("native-lib")
        }
    }
}
```

---

# Step 9 — Declare External Function

```kotlin
external fun stringFromJNI(): String
```

Example:

```kotlin
Text(
    text = stringFromJNI()
)
```

If the app shows:

```text
NCNN loaded successfully
```

then:

✅ JNI works

✅ CMake works

✅ libncnn.so loads

✅ NCNN works

---

# Step 10 — Add Your YOLO26 Pose Model

Place:

```text
model.param
model.bin
```

inside:

```text
app/src/main/assets/
```

Later in C++:

```cpp
ncnn::Net yolo;

yolo.opt.use_vulkan_compute = true;

yolo.load_param(assetManager, "model.param");
yolo.load_model(assetManager, "model.bin");
```

---

# Recommended Project Structure

```text
app
│
├── src/main
│
├── assets
│     model.param
│     model.bin
│
├── cpp
│     native-lib.cpp
│     CMakeLists.txt
│     ncnn/
│
├── jniLibs
│     arm64-v8a/libncnn.so
│     armeabi-v7a/libncnn.so
│
└── java
      MainActivity.kt
```

---

## One important thing

For **YOLO26 Pose**, the hardest part is **not loading NCNN**. The hard part is:

1. Preprocessing bitmap → 640×640.
2. Running inference.
3. Decoding the output tensor.
4. Restoring coordinates to the original image.
5. Drawing skeleton keypoints.

That logic is all written in C++.

I can show you the complete architecture used in production:

```
CameraX
↓
Bitmap
↓
JNI
↓
NCNN + YOLO26 Pose
↓
PoseResult
↓
Kotlin data class
↓
Compose overlay
```

which is exactly how offline pose apps are usually built.

```
Kotlin
 ↓
JNI
 ↓
C++
 ↓
AAssetManager
 ↓
model.ncnn.param
model.ncnn.bin
 ↓
static ncnn::Net yolo
```

