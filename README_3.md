# NCNN as inference engine

**Vulkan, OpenGL, and DirectX**: they are not inference engines. They are **graphics and compute APIs** that allow software to use GPU hardware.

### The hierarchy

```
Application
       │
       ▼
Inference Engine (e.g. TFLite, ONNX Runtime, TensorRT)
       │
       ▼
Hardware Acceleration Backend / Delegate
       │
       ▼
Vulkan / OpenGL / DirectX / CUDA / Metal
       │
       ▼
GPU Driver
       │
       ▼
GPU Hardware
```

### What are Vulkan, OpenGL, and DirectX?

* Vulkan

    * Low-level API from Khronos Group.
    * Supports graphics and general-purpose GPU computation.
    * Common on Android, Linux, Windows.

* OpenGL

    * Older graphics API.
    * Primarily for rendering graphics.
    * Can also perform computation through shaders, though less efficiently than Vulkan.

* DirectX

    * Microsoft's API suite.
    * For ML inference, the relevant parts are:

        * Direct3D 12
        * DirectML

### How they relate to inference

Neural network inference is mostly math:

```
Matrix Multiply
Convolution
Activation Functions
Tensor Operations
```

These operations can run on:

* CPU
* GPU
* NPU / AI accelerator

An inference engine like TFLite/NCNN decides **what operations need to be executed**.

The backend/API determines **how those operations reach the hardware**.

For example:

```
TFLite
  ↓
Vulkan Delegate
  ↓
Vulkan API
  ↓
GPU Driver
  ↓
GPU
```

or

```
ONNX Runtime
  ↓
DirectML Execution Provider
  ↓
DirectX / DirectML
  ↓
GPU
```

### Analogy

Think of a food delivery service:

| Component             | Analogy                                           |
| --------------------- | ------------------------------------------------- |
| Inference Engine      | Restaurant manager deciding what meals to prepare |
| Vulkan/OpenGL/DirectX | Roads and transportation system                   |
| GPU Driver            | Dispatcher                                        |
| GPU                   | Kitchen staff doing the actual cooking            |

The inference engine knows the neural network. Vulkan/OpenGL/DirectX do not know anything about neural networks; they simply provide a way to send work to the GPU.

### Modern ML examples

* Android:

    * TFLite → Vulkan delegate → Vulkan → GPU
    * TFLite → GPU delegate → OpenGL ES → GPU
    * TFLite → NNAPI → NPU/GPU

* Windows:

    * ONNX Runtime → DirectML → DirectX → GPU

* NVIDIA:

    * TensorRT → CUDA → GPU

* Apple:

    * Core ML → Metal → GPU/Neural Engine

A useful distinction is:

* **Inference engine** = understands neural networks.
* **Vulkan/OpenGL/DirectX** = understands how to submit work to the GPU.
* **GPU** = performs the actual computation.
