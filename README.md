# Tactical Edge Vision (`tactical-edge-vision`)

[![C++20](https://img.shields.io/badge/C%2B%2B-17%2F20-00599C?logo=cplusplus)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/CMake-3.25%2B-064F8C?logo=cmake)](https://cmake.org/)
[![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-INT8%2FFP16-005CED)](https://onnxruntime.ai/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv)](https://opencv.org/)
[![ZeroMQ](https://img.shields.io/badge/ZeroMQ-IPC%20PUB%2FSUB-DF0000)](https://zeromq.org/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-AMQP%200--9--1-FF6600?logo=rabbitmq)](https://www.rabbitmq.com/)
[![Phase](https://img.shields.io/badge/Status-Phase%200%20Specification-blue)](./PROJECT.md)

**High-performance, deterministic C++17/20 Edge AI computer vision sensor software for resource-constrained embedded Linux tactical nodes.**

`tactical-edge-vision` ingests live camera (V4L2) or RTSP video streams, executes quantized real-time object detection (**YOLOv8 / RT-DETR via ONNX Runtime**) and multi-object tracking (**ByteTrack / Kalman**), and dispatches structured tactical telemetry and cropped anomaly ROIs over a dual-layer middleware stack: **ZeroMQ** for sub-2ms local IPC fan-out and **RabbitMQ (AMQP)** with bounded local store-and-forward buffering for resilient command-center uplink.

---

## Documentation Suite

| Document | Scope |
| :--- | :--- |
| [PROJECT.md](./PROJECT.md) | Governance, AI agent & C++ coding rules, directory layout, Phase 1–5 roadmap |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | C4 diagrams, lock-free SPSC ring buffer design, Protobuf/JSON schemas, resource budgets |
| [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md) | System requirements (`SYS-REQ-01..10`), RTM matrix, GTest / Valgrind / sanitizer verification plan |

---

## Real-Time Processing Pipeline

The pipeline strictly isolates I/O, AI inference, and network publishing across dedicated `std::jthread` stages linked by pre-allocated, lock-free Single-Producer Single-Consumer (SPSC) ring buffers using a **Drop-Oldest (Overwrite)** backpressure policy.

```mermaid
flowchart LR
    CAM["Camera / RTSP Stream<br/>(V4L2 / H.264 / H.265)"] --> CAP["Frame Capture Stage<br/>(OpenCV + Auto-Reconnect)"]
    CAP -->|"Zero-Copy Handle<br/>(Drop-Oldest Policy)"| RB1["Lock-Free SPSC<br/>Ring Buffer #1"]
    RB1 --> INF["ONNX Runtime Inference<br/>(YOLOv8 / RT-DETR INT8/FP16)"]
    INF --> TRK["Multi-Object Tracker &<br/>ROI Anomaly Cropper<br/>(ByteTrack / Kalman)"]
    TRK -->|"TelemetryEvent<br/>(Zero-Alloc Pool)"| RB2["Lock-Free SPSC<br/>Ring Buffer #2"]
    RB2 --> SER["Serializer<br/>(Protobuf v3 / JSON)"]
    SER --> ZMQ["ZeroMQ PUB Socket<br/>(Local IPC < 2 ms)"]
    SER --> AMQP["RabbitMQ AMQP Publisher<br/>(Command Center Uplink)"]
    AMQP -.->|"Broker Offline"| SAF["Local Store-and-Forward<br/>Bounded Ring Buffer<br/>(<= 64 MB / 10k Events)"]
    SAF -.->|"FIFO Replay on Reconnect"| AMQP
```

---

## Performance & Reliability Targets

| Metric | Target Budget | Verification Method | Requirement |
| :--- | :--- | :--- | :--- |
| **End-to-End Frame Latency (p95)** | **< 35 ms / frame** (640×640, ≥ 30 FPS) | Google Benchmark + Pipeline Timestamps | `SYS-REQ-03` |
| **Inference Stage Latency (p95)** | **≤ 20 ms / frame** (INT8/FP16) | ONNX Runtime Profiling + Callgrind | `SYS-REQ-04` |
| **Steady-State Memory Footprint (RSS)** | **≤ 512 MB** (4 GB edge node envelope) | `/proc/self/status` + 24h Soak Test | `SYS-REQ-08` |
| **Memory Leaks** | **0 bytes** (`definitely`/`indirectly`/`possibly` lost) | Valgrind Memcheck + ASan | `SYS-REQ-08` |
| **Hot-Path Dynamic Allocations** | **0 heap allocations / frame** after warmup | Custom Allocator Hook + Callgrind | `SYS-REQ-08` |
| **Concurrency Safety** | **0 data races**, shutdown ≤ 2 s | ThreadSanitizer (TSan) + GTest | `SYS-REQ-09` |
| **Local IPC Fan-out Latency** | **< 2 ms** (ZeroMQ `ipc://`) | Integration Benchmark | `SYS-REQ-06` |
| **Uplink Outage Resilience** | **Zero critical alert loss** up to 10k events / 64 MB | RabbitMQ Fault-Injection Test | `SYS-REQ-07` |

### Stage-by-Stage Latency Budget (< 35 ms Total)

| Stage | Budget | Strategy |
| :--- | :--- | :--- |
| 1. Frame Capture & Pool Acquisition | ≤ 3 ms | Pre-allocated `FramePool`, hardware/DMA-friendly capture |
| 2. Preprocessing (Letterbox + Normalize) | ≤ 4 ms | Reusable contiguous `NCHW` FP16/FP32 scratch tensor |
| 3. ONNX Runtime Inference | ≤ 20 ms | Quantized INT8/FP16 YOLOv8/RT-DETR, pinned threads, Execution Provider |
| 4. NMS + ByteTrack + Anomaly ROI Crop | ≤ 4 ms | Vectorized box decoding, lightweight Kalman state update |
| 5. Protobuf/JSON Serialize + ZMQ/AMQP Enqueue | ≤ 4 ms | Non-blocking enqueue to I/O thread with pre-sized arena |

---

## Technology Stack

* **Core Engine:** C++17/20 (RAII, Smart Pointers, Lock-Free SPSC Ring Buffer, `std::jthread`, `std::stop_token`, CMake 3.25+)
* **Computer Vision & Edge AI:** OpenCV 4.x, ONNX Runtime (INT8/FP16 YOLOv8 & RT-DETR)
* **Middleware & Serialization:** ZeroMQ (`libzmq`/`cppzmq`), RabbitMQ (`AMQP 0-9-1`), Protocol Buffers v3, JSON (`nlohmann/json`)
* **Embedded Linux Tooling & Verification:** Valgrind (Memcheck & Callgrind), GDB, ASan, TSan, UBSan, `clang-tidy`
* **Testing & DevOps:** GoogleTest (GTest), Google Benchmark, Multi-Stage Docker, GitHub Actions CI

---

## Setup & Build Instructions (Target Workflow — Starting Phase 1)

> **Note:** The repository is currently in **Phase 0 (Architecture & Specification)**. The build commands below define the standardized cross-platform CMake Preset workflow implemented in Phase 1–5.

### Prerequisites

* **Linux (Recommended — Ubuntu 22.04/24.04 or Embedded Debian/Yocto):**
  * GCC 12+ or Clang 16+, CMake 3.25+, Ninja
  * OpenCV 4.8+, ONNX Runtime 1.17+, `libzmq3-dev`, `libprotobuf-dev`, `protobuf-compiler`, `librabbitmq-dev` / `AMQP-CPP`
  * Verification tools: `valgrind`, `gdb`, `clang-tidy`, `clang-format`
* **Windows (Development / Core Unit Testing):**
  * Visual Studio 2022 (MSVC v143), CMake 3.25+, Ninja, vcpkg manifest mode

### 1. Clone the Repository

```bash
git clone https://github.com/sametttclk/tactical-edge-vision.git
cd tactical-edge-vision
```

### 2. Configure & Build with CMake Presets

```bash
# Release build for Linux edge target
cmake --preset linux-release
cmake --build --preset linux-release -j$(nproc)

# AddressSanitizer + UBSan build for memory safety verification
cmake --preset linux-debug-asan
cmake --build --preset linux-debug-asan -j$(nproc)

# ThreadSanitizer build for lock-free concurrency verification
cmake --preset linux-debug-tsan
cmake --build --preset linux-debug-tsan -j$(nproc)

# Valgrind-compatible build (no ASan instrumentation)
cmake --preset linux-valgrind
cmake --build --preset linux-valgrind -j$(nproc)
```

### 3. Run Verification Suite

```bash
# Execute GoogleTest unit & integration suites
ctest --preset linux-debug-asan --output-on-failure

# Run Valgrind Memcheck zero-leak gate
valgrind --tool=memcheck \
         --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --error-exitcode=1 \
         ./build/linux-valgrind/tests/tev_unit_tests

# Profile hot-path hotspots with Callgrind
valgrind --tool=callgrind \
         --callgrind-out-file=callgrind.out \
         ./build/linux-valgrind/benchmarks/bm_inference_pipeline
```

### 4. Containerized Local Stack (Docker)

```bash
# Launch RabbitMQ broker, synthetic RTSP stream, and tactical-edge-vision node
docker compose -f docker/docker-compose.yml up --build
```

---

## Roadmap Overview

* **Phase 0 (Complete):** Architecture, V-Model verification plan, governance, and repository bootstrap.
* **Phase 1:** CMake presets, `FramePool`, Lock-Free SPSC Ring Buffer, `std::jthread` harness, GTest & CI sanitizers.
* **Phase 2:** V4L2/RTSP capture engine with exponential-backoff recovery and Drop-Oldest telemetry counters.
* **Phase 3:** ONNX Runtime INT8/FP16 YOLOv8 & RT-DETR engine, ByteTrack multi-object tracker, ROI anomaly cropping.
* **Phase 4:** Protobuf/JSON serialization, ZeroMQ IPC publisher, RabbitMQ AMQP publisher with local store-and-forward buffer.
* **Phase 5:** Multi-stage Docker optimization, Valgrind/GDB full-system profiling, 24h soak test, and `v1.0.0` release.
