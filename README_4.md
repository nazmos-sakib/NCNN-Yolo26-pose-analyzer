# NCNN 

Excellent. You now have a working YOLO26 Pose + NCNN pipeline. Let's document the **entire coordinate journey** from camera sensor → skeleton overlay.

---

# 1. CameraX produces ImageProxy

Typical:

```text
ImageProxy
width  = 480
height = 640
rotationDegrees = 90
format = YUV_420_888
```

At this point:

* coordinates are sensor coordinates
* image is YUV
* not usable by YOLO yet

---

# 2. Convert ImageProxy → RGB Bitmap

```text
ImageProxy (YUV)
↓
RGB Bitmap
```

Now:

```text
Bitmap
480 × 640
```

Still rotated incorrectly.

---

# 3. Apply Camera Rotation

Using:

```kotlin
rotateBitmap(rotationDegrees)
```

Example:

```text
480×640
↓ rotate 90°
640×480
```

Front camera additionally:

```kotlin
postScale(-1f, 1f)
```

to mirror the image so PreviewView and analysis image match.

Now:

```text
Bitmap
640×480
```

This bitmap and PreviewView show the same orientation.

---

# 4. Letterbox to Model Size

YOLO26 expects:

```text
640×640
```

Input image:

```text
640×480
```

Scale:

```text
scale = min(640/640, 640/480)
      = 1.0
```

New image:

```text
640×480
```

Padding:

```text
padX = 0
padY = 80
```

Result:

```text
640×640 bitmap
```

with:

```kotlin
LetterboxResult(
    bitmap,
    scale,
    padX,
    padY
)
```

Coordinates are now in:

```text
MODEL SPACE (640×640)
```

---

# 5. Bitmap → C++

```text
Bitmap
↓ JNI
detectNative(bitmap)
```

---

# 6. Bitmap → ncnn::Mat

Using:

```cpp
PIXEL_RGBA2RGB
```

Result:

```text
640×640×3
RGB
```

---

# 7. Normalize

Pixels:

```text
0...255
```

become:

```text
0...1
```

using:

```cpp
1.f / 255.f
```

Result:

```text
float32
640×640×3
```

---

# 8. NCNN Inference

```text
640×640×3
↓
YOLO26 Pose
↓
8400×56
```

---

# 9. Raw Output Layout

For each anchor:

```text
0  x_center
1  y_center
2  width
3  height
4  confidence

5-55
17 keypoints × (x,y,score)
```

These coordinates are already:

```text
PIXELS in MODEL SPACE
```

**NOT normalized 0-1.**

Example:

```text
x = 250
y = 180
w = 100
h = 300
```

---

# 10. Decode

Convert:

```text
centerX centerY width height
```

to:

```text
x1 y1 x2 y2
```

Still:

```text
MODEL SPACE
```

---

# 11. Confidence Filter

Example:

```cpp
score > 0.25
```

Maybe:

```text
8400 anchors
↓
10 survive
```

---

# 12. NMS

```text
10 boxes
↓
1 final person
```

---

# 13. Return FloatArray to Kotlin

Each pose:

```text
x1
y1
x2
y2
score

17×(x,y,score)
```

Total:

```text
56 floats
```

---

# 14. Convert FloatArray → DetectedPose

Now:

```kotlin
DetectedPose(
    RectF(),
    keyPoints
)
```

Coordinates are STILL:

```text
MODEL SPACE (640×640)
```

---

# 15. Reverse Letterbox

This step removes padding.

You correctly do:

```kotlin
xOriginal =
    (modelX - padX) / scale

yOriginal =
    (modelY - padY) / scale
```

Now coordinates become:

```text
ROTATED IMAGE SPACE
```

Example:

```text
640×480
```

---

# 16. Preview Mapping

PreviewView usually uses:

```kotlin
ContentScale.Crop
```

or CameraX center-crop.

Therefore:

```kotlin
scale =
max(
    previewWidth/imageWidth,
    previewHeight/imageHeight
)
```

Compute:

```kotlin
dx
dy
scale
```

Apply:

```kotlin
left * scale + dx
top * scale + dy
```

Now coordinates become:

```text
PREVIEWVIEW SPACE
```

---

# 17. Compose Offset

If Overlay Canvas is not perfectly aligned:

```kotlin
Modifier.offset(...)
```

or previewOffset correction.

Now coordinates become:

```text
SCREEN SPACE
```

---

# Entire Flow

```text
Camera Sensor
↓
ImageProxy (YUV)
↓
RGB Bitmap
↓
Rotate + Mirror
↓
640×480 bitmap
↓
Letterbox
↓
640×640 bitmap
↓
JNI
↓
RGBA → RGB
↓
Normalize 0-255 → 0-1
↓
NCNN inference
↓
8400×56
↓
Decode
↓
Confidence threshold
↓
NMS
↓
FloatArray
↓
DetectedPose
↓
Reverse Letterbox
↓
Preview Mapping
↓
Compose Offset
↓
Canvas.drawCircle()
```

---

# The Most Important Discovery From This Project

Unlike your ONNX/TFLite implementation, your NCNN export produced:

### Bounding boxes already in pixels

Therefore:

❌ WRONG:

```kotlin
left * 640f
```

✅ CORRECT:

```kotlin
(left - padX) / scale
```

because the output was already:

```text
0…640 pixels
```

and not:

```text
0…1 normalized
```

---

Honestly, you've now built a complete production-quality YOLO26 Pose + NCNN pipeline. The remaining improvements are mostly:

* temporal smoothing,
* FPS optimization,
* multithreading,
* frame skipping,
* gesture recognition,
* Vulkan acceleration (optional).
