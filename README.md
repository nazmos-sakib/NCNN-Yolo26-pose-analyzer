# NCNN as inference engine

```
Bitmap
↓
JNI
↓
NCNN Mat
↓
resize + letterbox
↓
ncnn::Net
↓
output tensor
↓
decode pose
↓
remove padding
↓
return detections
```

Your NCNN model is not the same graph as your ONNX model.

```
Camera Bitmap
↓
Kotlin letterbox()
↓
640×640 Bitmap + scale + padX + padY
↓
detectNative(bitmap)
↓
NCNN inference
↓
8400×56
↓
decode + confidence filter + NMS (C++)
↓
vector<PoseObject>
↓
JNI
↓
List<DetectedPose>
↓
reverse letterbox (Kotlin)
↓
UI overlay
```
```
Bitmap
↓
RGB conversion
↓
Normalization (1/255)
↓
NCNN inference
↓
8400×56 output
↓
decode
↓
confidence filter
↓
NMS
↓
final poses
↓
C++
vector<PoseObject>
↓
flatten
↓
jfloatArray
↓
Kotlin FloatArray
↓
DetectedPose objects
```

```
Model output
↓
640×640 coordinates
↓
remove letterbox
↓
original image coordinates
↓
map to PreviewView
```

```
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