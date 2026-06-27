# NCNN as inference engine
 
(Your NCNN model is not the same graph as your ONNX model.)

# Android On-Device Pose Detection using NCNN

## Project Goal

Develop an Android application capable of performing **real-time human pose estimation completely on-device** using the **YOLO26 Pose model** and the **NCNN inference runtime**.

The application should

* Capture live images from the camera
* Perform pose estimation
* Display detected skeletons
* Execute inference offline
* Support hardware acceleration through Vulkan when available

---

# Overall Architecture

```
CameraX
    │
    ▼
ImageProxy
    │
    ▼
RGB Bitmap
    │
    ▼
Rotation Correction
    │
    ▼
Letterbox Resize (640×640)
    │
    ▼
JNI
    │
    ▼
NCNN Runtime
    │
    ▼
YOLO26 Pose Model
    │
    ▼
Raw Output
    │
    ▼
Pose Decoder
    │
    ▼
NMS
    │
    ▼
Detected Pose Objects
    │
    ▼
Coordinate Mapping
    │
    ▼
Jetpack Compose Overlay
```

---

# Project Structure

```
Presentation
│
├── CameraScreen
├── OverlayCanvas
├── CameraViewModel
│
Domain
│
├── Repository Interfaces
├── Pose Models
├── Gesture Models
│
Data
│
├── Camera Repository
├── NCNN Repository
├── JNI Bridge
│
Native (C++)
│
├── JNI
├── NCNN
├── YOLO Decoder
├── Vulkan
```

---

# Step 1 — CameraX

The application begins by opening the device camera using **CameraX**.

Responsibilities

* Camera Preview
* Image Analysis
* Maintain real-time stream

Output

```
ImageProxy
```

---

# Step 2 — Convert ImageProxy to Bitmap

NCNN cannot consume CameraX ImageProxy directly.

The image is converted into

```
RGBA Bitmap
```

using custom conversion utilities.

Purpose

* Easier preprocessing
* Android graphics compatibility

---

# Step 3 — Rotation Correction

Different phones provide camera frames with different orientations.

The bitmap is rotated so every frame becomes

```
Upright
```

This ensures the neural network always receives the same orientation.

---

# Step 4 — Letterbox Resize

YOLO26 Pose expects

```
640 × 640
```

Most camera frames are

```
640 × 480
```

or

```
1280 × 720
```

Instead of stretching,

the image is

* scaled
* padded with black borders

This preserves aspect ratio.

Result

```
640 × 640 RGB image
```

The preprocessing also stores

* scale
* horizontal padding
* vertical padding

These values are later used to map detections back onto the preview.

---

# Step 5 — JNI Bridge

Android cannot call NCNN directly.

A JNI layer exposes native methods.

Responsibilities

* Receive bitmap
* Convert bitmap into NCNN Mat
* Execute inference
* Return decoded poses

JNI acts as the bridge between Kotlin and C++.

---

# Step 6 — Bitmap to NCNN Mat

Inside native code

```
Bitmap
```

becomes

```
ncnn::Mat
```

using

```
PIXEL_RGBA2RGB
```

because the model expects

```
RGB
```

channels.

---

# Step 7 — Input Normalization

The input image is normalized.

```
0–255

↓

0–1
```

using NCNN preprocessing functions.

The model therefore receives

```
Float32 RGB
```

input.

---

# Step 8 — Load YOLO26 Pose Model

NCNN loads

```
model.param
model.bin
```

during initialization.

The network is kept in memory for future inference.

---

# Step 9 — Vulkan Detection

At startup

NCNN checks

```
GPU count

Vulkan availability
```

If available

```
net.opt.use_vulkan_compute = true
```

is enabled.

Otherwise inference automatically falls back to CPU.

---

# Step 10 — Run Inference

For every incoming frame

```
Extractor

↓

input()

↓

extract()
```

is executed.

Output

```
56 × 8400
```

during the original implementation.

This contains

* bounding boxes
* confidence
* keypoints

---

# Step 11 — Decode YOLO Output

Raw tensor values have little meaning.

The decoder converts them into

```
Pose Objects
```

Each pose contains

```
Bounding Box

Confidence

17 Keypoints
```

Each keypoint includes

```
x

y

visibility score
```

---

# Step 12 — Apply Confidence Threshold

Very weak detections are discarded.

Only poses above the selected confidence threshold continue.

Purpose

Reduce false positives.

---

# Step 13 — Non-Maximum Suppression (NMS)

YOLO predicts multiple overlapping boxes.

NMS removes duplicates.

Result

```
Before

10 detections

↓

After

1 detection
```

This was one of the debugging milestones of the project.

---

# Step 14 — Coordinate Mapping

Model coordinates exist in

```
640 × 640
```

space.

The preview has another resolution.

Coordinates are mapped using

```
scale

padX

padY
```

obtained during letterboxing.

This places skeletons exactly over the camera preview.

---

# Step 15 — Compose Overlay

Jetpack Compose draws

* bounding boxes
* keypoints
* skeleton lines

directly above the live camera feed.

---

# Data Models

The native output is converted into Kotlin models.

Main objects

```
DetectedPose

Bounding Box

Confidence

List<Keypoint>
```

This keeps the UI independent from NCNN.

---

# Repository Layer

The repository manages

* model loading
* inference requests
* native communication

The ViewModel only communicates with the repository.

This keeps the architecture clean.

---

# ViewModel

The CameraViewModel controls

* incoming frames
* preprocessing
* inference timing
* state updates

Compose simply observes the state.

---

# Performance Measurements

The application measures

* Camera FPS
* Analysis FPS
* Inference FPS

These metrics help evaluate runtime performance on different devices.

---

# Hardware Acceleration

The project supports

## CPU

Default execution.

---

## Vulkan GPU

Automatically enabled when

```
GPU Count > 0

Vulkan Supported
```

No application logic changes are required.

---

# Final Processing Pipeline

```
CameraX
      │
      ▼
ImageProxy (RGB)
      │
      ▼
RGB Bitmap
      │
      ▼
Rotation + Mirror
      │
      ▼
640×480 bitmap
      │
      ▼
Letterbox
      │
      ▼
640×640 bitmap
      │
      ▼
JNI
      │
      ▼
RGBA → RGB
      │
      ▼
Bitmap → NCNN Mat
      │
      ▼
Normalize 0-255 → 0-1
      │
      ▼
YOLO26 Pose (NCNN) inference
      │
      ▼
Raw Tensor 8400×56
      │
      ▼
Decode
      │
      ▼
Confidence Filter
      │
      ▼
NMS
      │
      ▼
C++
vector<PoseObject>
      │
      ▼
jFloatArray
      │
      ▼
Kotlin FloatArray
      │
      ▼
flatten
      │
      ▼
Detected Poses
      │
      ▼
Reverse Letterbox
      │
      ▼
Original image Coordinate Mapping
      │
      ▼
Compose Overlay
```

# Key Outcomes

By the end of the project, the application successfully implemented:

* A clean MVVM architecture separating UI, business logic, data, and native inference.
* Real-time camera acquisition using CameraX with continuous frame analysis.
* Image preprocessing pipeline including RGBA-to-RGB conversion, rotation correction, and 640×640 letterbox resizing while preserving aspect ratio.
* Native integration with the NCNN runtime through JNI for efficient on-device inference.
* Automatic selection between CPU execution and Vulkan GPU acceleration based on device capabilities.
* Custom decoding of the YOLO26 Pose model output into structured pose objects containing bounding boxes, confidence scores, and 17 keypoints.
* Confidence thresholding and Non-Maximum Suppression (NMS) to remove duplicate detections.
* Accurate mapping of model-space coordinates back to the camera preview using stored letterbox scale and padding information.
* Real-time rendering of pose skeletons and bounding boxes with Jetpack Compose.
* Runtime performance monitoring through camera, analysis, and inference FPS measurements.

The resulting architecture provides a complete end-to-end pipeline for offline, real-time human pose estimation on Android using NCNN, with a modular design that can be extended to gesture recognition, activity analysis, or robot control in future stages.
