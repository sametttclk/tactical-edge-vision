# `tactical-edge-vision` — Sistem ve Yazılım Mimarisi (`ARCHITECTURE.md`)

> **Sürüm:** 0.1.0 (Faz 0 Mimari Temel)  
> **İlgili Dokümanlar:** [PROJECT.md](./PROJECT.md) | [README.md](./README.md) | [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md)

---

## 1. Mimari Tasarım İlkeleri

`tactical-edge-vision`, muharebe alanı veya kritik tesis çevresindeki **kaynak kısıtlı gömülü Linux sensör düğümleri** (ARM64 / x86_64, 4–8 çekirdek, 4 GB RAM) için aşağıdaki 5 temel ilke etrafında tasarlanmıştır:

1. **Belirlenimci Gecikme (Deterministic Latency):** Uçtan uca kare işleme süresi p95 **< 35 ms** bütçesi içinde tutulur (`SYS-REQ-03`). Gecikmiş eski karelerin işlenmesi yerine güncel taktik durum korunur.
2. **Sınırlı ve Sızıntısız Bellek (Bounded Zero-Leak Memory):** Sabit boyutlu `FramePool` ve kilit-serbest ring buffer yapıları ile sürekli durum bellek kullanımı **≤ 512 MB RSS** altında tutulur; sıcak yolda dinamik bellek tahsisi yapılmaz (`SYS-REQ-08`).
3. **Kilit-Serbest Boru Hattı (Lock-Free Pipelining):** Görüntü yakalama, AI çıkarımı ve ağ yayını ayrı `std::jthread` iş parçacıklarına izole edilir; iş parçacıkları arası veri aktarımı `std::mutex` bloklaması olmadan SPSC lock-free kuyruklarla yapılır (`SYS-REQ-02`, `SYS-REQ-09`).
4. **Çift Katmanlı Taktik Haberleşme:** Yerel düğüm içi aboneler (HUD, kayıtçı, sağlık izleyicisi) için mikrosaniye/milisaniye düzeyinde **ZeroMQ IPC**, merkez komuta istasyonu (C2) için dayanıklı **RabbitMQ AMQP 0-9-1** kullanılır (`SYS-REQ-06`, `SYS-REQ-07`).
5. **Bağlantı Kesintisine Karşı Kademeli Bozulma (Graceful Degradation):** RTSP bağlantısı koptuğunda üstel geri çekilme ile otomatik bağlanılır; RabbitMQ bağlantısı koptuğunda kritik alarmlar ve kırpılmış anomali verileri sınırlı yerel **Store-and-Forward** tamponuna alınır (`SYS-REQ-01`, `SYS-REQ-07`).

---

## 2. C4 Mimari Diyagramları

### 2.1 C4 Seviye 1 — Sistem Bağlam Diyagramı (System Context)

```mermaid
flowchart TB
    CAM["EO/IR Kamera & RTSP Akış Kaynağı<br/>(V4L2 / RTSP H.264-H.265)"]
    LOCAL["Yerel Sensör Tüketicileri<br/>(Taktik HUD, Kayıtçı, Watchdog)"]
    C2["Merkez Komuta İstasyonu (C2)<br/>(RabbitMQ Cluster & Taktik İzleme)"]
    OPS["Sistem Operatörü / DevOps<br/>(YAML Konfigürasyon & Sağlık Metrikleri)"]

    TEV["tactical-edge-vision<br/>(Gömülü Linux Edge AI Sensör Yazılımı)<br/>C++17/20 • OpenCV • ONNX Runtime"]

    CAM -->|"Canlı Video Kareleri<br/>(≥ 30 FPS)"| TEV
    OPS -->|"Model & Politika Ayarları<br/>(YAML / ENV)"| TEV
    TEV -->|"Düşük Gecikmeli Telemetri<br/>(ZeroMQ IPC PUB/SUB)"| LOCAL
    TEV -->|"Güvenilir Alarm, Hedef & ROI<br/>(AMQP 0-9-1 / TLS)"| C2
```

### 2.2 C4 Seviye 2 — Konteyner Diyagramı (Container Diagram)

```mermaid
flowchart LR
    subgraph EDGE_NODE["Gömülü Linux Sensör Düğümü (RSS <= 512 MB)"]
        direction LR
        APP["TEV Core Daemon (C++20)<br/>Yakalama + ONNX + Takip + Middleware"]
        ZMQ_SOCK["Unix Domain Socket<br/>(ipc:///tmp/tev_telemetry.ipc)"]
        SAF_STORE["Yerel Store-and-Forward<br/>(Sınırlı RAM/Disk Ring <= 64 MB)"]
        MODEL_STORE["Kuantize ONNX Modelleri<br/>(YOLOv8 / RT-DETR INT8-FP16)"]
        LOGS["Yapısal Loglar & Metrikler<br/>(Async spdlog + JSON)"]

        MODEL_STORE -->|"Başlangıçta Yükleme"| APP
        APP -->|"ZeroMQ PUB"| ZMQ_SOCK
        APP <-->|"Kesinti Tamponu"| SAF_STORE
        APP -->|"Asenkron Yazım"| LOGS
    end

    RTSP_SRC["Kamera / RTSP Kaynağı"] -->|"V4L2 / RTSP"| APP
    ZMQ_SOCK -->|"ZeroMQ SUB"| LOCAL_UI["Yerel Taktik İstemci"]
    APP -->|"AMQP 0-9-1 (Publisher Confirms)"| RMQ["RabbitMQ Broker<br/>(Merkez Komuta İstasyonu)"]
```

### 2.3 C4 Seviye 3 — Bileşen ve İş Parçacığı Topolojisi (Component Diagram)

```mermaid
flowchart LR
    subgraph T1["Thread 1: CaptureWorker (std::jthread)"]
        SRC["RtspCaptureSource / V4l2CaptureSource"]
        RECONN["ReconnectStateMachine<br/>(Exponential Backoff)"]
        SRC <--> RECONN
    end

    POOL["FramePool<br/>(Ön-Tahsisli Sabit Bellek Havuzu)"]
    RB1["SpscRingBuffer&lt;FrameSlotHandle, 8&gt;<br/>(Lock-Free, Drop-Oldest)"]

    subgraph T2["Thread 2: InferenceTrackerWorker (std::jthread)"]
        PRE["PreProcessor<br/>(Zero-Alloc Letterbox / NCHW)"]
        ORT["OnnxEngine<br/>(YOLOv8 / RT-DETR INT8-FP16)"]
        TRK["ByteTracker + RoiCropper<br/>(Kalman / Hungarian)"]
        PRE --> ORT --> TRK
    end

    RB2["SpscRingBuffer&lt;TelemetryPacket, 64&gt;<br/>(Lock-Free, Bounded)"]

    subgraph T3["Thread 3: MiddlewareWorker (std::jthread)"]
        SER["TelemetrySerializer<br/>(Protobuf v3 / JSON)"]
        ZMQP["ZmqPublisher<br/>(IPC PUB)"]
        AMQPP["AmqpPublisher<br/>(RabbitMQ + Confirms)"]
        SAFQ["StoreAndForwardQueue<br/>(<= 10k Olay / 64 MB)"]
        SER --> ZMQP
        SER --> AMQPP
        AMQPP <--> SAFQ
    end

    subgraph T0["Main Thread: Lifecycle & Watchdog"]
        SIG["Signal Handler (SIGINT/SIGTERM)"]
        MET["HealthMetricsReporter"]
    end

    POOL -.->|"Slot Tahsisi / İade"| SRC
    POOL -.->|"Slot Okuma / İade"| PRE
    SRC -->|"try_push_overwrite()"| RB1
    RB1 -->|"try_pop()"| PRE
    TRK -->|"try_push()"| RB2
    RB2 -->|"try_pop()"| SER
    SIG -.->|"std::stop_source::request_stop()"| T1
    SIG -.->|"std::stop_source::request_stop()"| T2
    SIG -.->|"std::stop_source::request_stop()"| T3
```

---

## 3. Thread-Safe Lock-Free Kuyruk ve Bellek Havuzu Mimarisi

### 3.1 `SpscRingBuffer<T, Capacity>` Tasarımı (`SYS-REQ-02`)

Görüntü boru hattında her aşama çifti arasında **Tek Üretici – Tek Tüketici (SPSC)** ilişkisi vardır. Bu yapı, kilit (`std::mutex`) ve sistem çağrısı olmadan deterministik veri aktarımı sağlar:

* **Kapasite Kısıtı:** `Capacity` derleme zamanında 2'nin kuvveti (`static_assert((Capacity & (Capacity - 1)) == 0)`) olarak belirlenir; indeks sarımı ucuz bit maskeleme (`idx & (Capacity - 1)`) ile yapılır.
* **False Sharing Koruması:** Üretici (`head_`) ve tüketici (`tail_`) atomik sayaçları farklı CPU önbellek hatlarına (`alignas(64)`) yerleştirilir.
* **Bellek Sıralaması (Memory Ordering):**
  * Üretici yazma öncesi kendi indeksini `memory_order_relaxed`, tüketici indeksini `memory_order_acquire` ile okur; slot yazımı bitince kendi indeksini `memory_order_release` ile yayınlar.
  * Tüketici okuma öncesi kendi indeksini `memory_order_relaxed`, üretici indeksini `memory_order_acquire` ile okur; slotu tükettikten sonra kendi indeksini `memory_order_release` ile günceller.
* **Drop-Oldest (Overwrite) Geri Basınç Politikası:**
  * Çıkarım iş parçacığı geçici olarak yavaşladığında (ör. CPU termal kısma veya yoğun sahne), `CaptureWorker` asla bloke olmaz ve kuyruğu büyütmez.
  * Kuyruk doluysa (`(head - tail) == Capacity`), en eski işlenmemiş kare atomik olarak düşürülür (`dropped_frames_total` metriği artırılır), slot `FramePool`'a iade edilir ve en güncel kare kuyruğa yazılır.
  * Bu yaklaşım, taktik sensörde **gecikme birikmesini (latency drift)** ve **bellek taşmasını (OOM)** yapısal olarak engeller.

### 3.2 `FramePool` Ön-Tahsisli Bellek Havuzu (`SYS-REQ-08`)

* Başlangıç aşamasında sabit sayıda `FrameSlot` (ör. `Capacity + 4 = 12` adet, 1920×1080×3 BGR ≈ 6.2 MB/slot → toplam ~75 MB) tek seferde tahsis edilir.
* Her slot bir `cv::Mat` başlığı, hizalanmış veri tamponu, kare sıra numarası (`frame_id`) ve monotonik zaman damgası (`std::chrono::steady_clock::time_point`) içerir.
* `FrameSlotHandle`, RAII semantiği ile çalışır: tüketici iş parçacığı kapsamdan çıktığında slot otomatik olarak havuza iade edilir; dinamik `malloc`/`free` çağrısı sıfırdır.

### 3.3 Yaşam Döngüsü ve Güvenli Kapanış (`SYS-REQ-09`)

* Tüm iş parçacıkları `std::jthread` ile oluşturulur ve `std::stop_token` dinler.
* `SIGINT` / `SIGTERM` yakalandığında ana iş parçacığı `stop_source.request_stop()` tetikler:
  1. `CaptureWorker` yeni kare alımını durdurur ve RTSP/V4L2 tutamacını kapatır.
  2. `InferenceTrackerWorker` kuyruktaki son kareyi bitirir ve ONNX oturumunu serbest bırakır.
  3. `MiddlewareWorker` bekleyen kritik alarmları RabbitMQ'ya veya yerel `StoreAndForwardQueue` kalıcı dosyasına boşaltır (`flush`), soketleri kapatır.
  4. Toplam kapanış süresi **≤ 2 saniye** içinde tamamlanır.

---

## 4. Middleware ve Mesaj Şemaları (`SYS-REQ-06`, `SYS-REQ-07`, `SYS-REQ-10`)

### 4.1 Kanal ve Yönlendirme Mimarisi

| Katman | Protokol | Uç Nokta / Topoloji | Format | Teslimat Garantisi | Gecikme Hedefi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Yerel IPC** | ZeroMQ `PUB/SUB` | `ipc:///tmp/tev_telemetry.ipc` (opsiyonel `tcp://127.0.0.1:5556`) | Protobuf (varsayılan) veya JSON | Best-effort, HWM (`ZMQ_SNDHWM=64`), non-blocking (`ZMQ_DONTWAIT`) | **< 2 ms** |
| **Komuta Uplink** | RabbitMQ `AMQP 0-9-1` (TLS 1.3 opsiyonel) | Exchange: `tev.tactical.topic` (durable topic) | Protobuf (`application/x-protobuf`) + opsiyonel JSON (`application/json`) | Publisher Confirms, `delivery_mode=2` (alanda kalıcı), kopmada yerel Store-and-Forward | Ağ bağımlı (yerel enqueue ≤ 4 ms) |

#### Routing Key / Topic Konvansiyonu
* **Sürekli Hedef Telemetrisi:** `telemetry.<node_id>.tracks` (yüksek frekans, ~30 Hz)
* **Kritik Anomali / İhlal Alarmı (Kırpılmış ROI dahil):** `alert.<node_id>.<severity>` (`severity`: `low`, `medium`, `high`, `critical`)
* **Düğüm Sağlık / Heartbeat:** `health.<node_id>.status` (1 Hz)

### 4.2 Protocol Buffers v3 Şeması (`proto/tactical_telemetry.proto`)

```protobuf
syntax = "proto3";

package tev.telemetry.v1;

enum Severity {
  SEVERITY_UNSPECIFIED = 0;
  SEVERITY_INFO = 1;
  SEVERITY_WARNING = 2;
  SEVERITY_CRITICAL = 3;
}

message BoundingBox {
  float x_min = 1; // Normalize [0.0, 1.0]
  float y_min = 2;
  float x_max = 3;
  float y_max = 4;
}

message Velocity2D {
  float vx_px_s = 1;
  float vy_px_s = 2;
}

message TrackedTarget {
  uint64 track_id = 1;
  uint32 class_id = 2;
  string class_label = 3;
  float confidence = 4;
  BoundingBox bbox = 5;
  Velocity2D velocity = 6;
  bool is_anomaly = 7;
  bytes cropped_roi_jpeg = 8; // Yalnızca is_anomaly == true ise doldurulur (<= 64 KB)
}

message PipelineMetrics {
  float capture_ms = 1;
  float preprocess_ms = 2;
  float inference_ms = 3;
  float tracking_ms = 4;
  float total_latency_ms = 5;
  uint64 dropped_frames_total = 6;
  uint32 active_tracks = 7;
}

message TelemetryEnvelope {
  string schema_version = 1;     // "1.0.0"
  string node_id = 2;            // Örn. "edge-node-alpha-01"
  uint64 sequence_num = 3;       // Monotonik artan paket numarası
  uint64 frame_id = 4;
  int64 timestamp_utc_us = 5;    // Epoch mikrosaniye
  Severity severity = 6;
  repeated TrackedTarget targets = 7;
  PipelineMetrics metrics = 8;
}
```

### 4.3 JSON Eşlenik Şeması (Hata Ayıklama / REST / İnsan Okunabilir Profil)

```json
{
  "schema_version": "1.0.0",
  "node_id": "edge-node-alpha-01",
  "sequence_num": 14820,
  "frame_id": 14902,
  "timestamp_utc_us": 1796286160123456,
  "severity": "CRITICAL",
  "targets": [
    {
      "track_id": 42,
      "class_id": 2,
      "class_label": "armored_vehicle",
      "confidence": 0.91,
      "bbox": { "x_min": 0.312, "y_min": 0.440, "x_max": 0.485, "y_max": 0.625 },
      "velocity": { "vx_px_s": 18.4, "vy_px_s": -2.1 },
      "is_anomaly": true,
      "cropped_roi_jpeg_b64": "/9j/4AAQSkZJRgABAQAAAQ..."
    }
  ],
  "metrics": {
    "capture_ms": 1.8,
    "preprocess_ms": 2.9,
    "inference_ms": 16.4,
    "tracking_ms": 2.1,
    "total_latency_ms": 25.3,
    "dropped_frames_total": 0,
    "active_tracks": 1
  }
}
```

### 4.4 Kopan RabbitMQ Bağlantısında Yerel Tamponlama (Store-and-Forward)

Merkez komuta istasyonuna giden ağ hattı koptuğunda `AmqpPublisher`, AI çıkarım iş parçacığını bloke etmez; olayları öncelik bazlı olarak `StoreAndForwardQueue` tamponuna aktarır:

* **Kapsam Politikası:** Bağlantı yokken yalnızca `WARNING`/`CRITICAL` alarmlar ve yapılandırılmış örnekleme oranındaki telemetri paketleri saklanır.
* **Üst Sınır:** En fazla **10.000 olay** veya **64 MB** (hangisine önce ulaşılırsa). Kapasite dolarsa en eski düşük öncelikli kayıt düşürülür; kritik alarmlar korunur.
* **Yeniden Bağlanma ve Geri Oynatma:** Arka planda üstel geri çekilme (`1s → 2s → 4s → ... → 30s` max) ile AMQP bağlantısı yeniden kurulur. Bağlantı ve kanal doğrulandığında yerel tampondaki kayıtlar **FIFO sırasıyla** ve publisher-confirm eşliğinde gönderilir.

```mermaid
sequenceDiagram
    participant MW as MiddlewareWorker
    participant AMQP as AmqpPublisher
    participant SAF as StoreAndForwardQueue
    participant RMQ as RabbitMQ Broker

    MW->>AMQP: publish(TelemetryEnvelope)
    AMQP->>RMQ: basic.publish (confirm mode)
    RMQ--xAMQP: TCP Reset / Heartbeat Timeout
    AMQP->>AMQP: state = DISCONNECTED (start backoff)
    AMQP->>SAF: enqueue(envelope) [bounded <= 64 MB]

    loop Broker Çevrimdışı İken
        MW->>AMQP: publish(nextEnvelope)
        AMQP->>SAF: enqueue(nextEnvelope)
    end

    AMQP->>RMQ: reconnect() + channel.confirmSelect()
    RMQ-->>AMQP: Connection & Channel OK
    AMQP->>AMQP: state = DRAINING

    loop SAF Boşalana Kadar (FIFO)
        AMQP->>SAF: peek_oldest()
        AMQP->>RMQ: basic.publish(bufferedEnvelope)
        RMQ-->>AMQP: basic.ack
        AMQP->>SAF: pop_oldest()
    end

    AMQP->>AMQP: state = CONNECTED
```

---

## 5. Donanım Kaynak Kısıtı Yönetim Stratejisi

### 5.1 Bellek Bütçesi Dağılımı (Hedef: ≤ 512 MB RSS)

| Bileşen | Maksimum Bütçe | Kontrol Mekanizması |
| :--- | :---: | :--- |
| `FramePool` (12 × 1080p BGR slot) | ~75 MB | Sabit başlangıç tahsisi, dinamik büyüme yok |
| ONNX Runtime Model Ağırlıkları & Arena (INT8/FP16) | ~180 MB | `OrtArenaCfg` üst sınırı, `EnableMemPattern` aktif |
| OpenCV / Ön-işleme & JPEG ROI Tamponları | ~32 MB | Yeniden kullanılabilir çalışma tamponları |
| `StoreAndForwardQueue` (RAM tampon payı) | ≤ 64 MB | Sert bayt ve olay sayısı kotası |
| ZeroMQ + AMQP Soket Tamponları & Protobuf Arena | ~24 MB | `ZMQ_SNDHWM`, sınırlı AMQP frame boyutu |
| İşletim Sistemi, Paylaşımlı Kütüphaneler, Yığınlar | ~90 MB | Minimal multi-stage Linux runtime imajı |
| **Toplam Beklenen Üst Sınır** | **~465 MB** | **≤ 512 MB RSS sınırına %9 emniyet payı** |

### 5.2 CPU Çekirdek Sabitleme (Affinity) ve ONNX İş Parçacığı Yönetimi

4 çekirdekli tipik bir gömülü Linux düğümünde bağlam değiştirme (context switch) maliyetini azaltmak için çekirdek ayrımı önerilir:

* **Core 0:** İşletim sistemi kesmeleri, `CaptureWorker` ve `MiddlewareWorker` (I/O yoğun).
* **Core 1–3:** `InferenceTrackerWorker` ve ONNX Runtime `intra_op_num_threads = 3`, `inter_op_num_threads = 1` (paralel tensör hesaplama; aşırı iş parçacığı çekişmesi / oversubscription önlenir).
* **Donanım Hızlandırıcı Seçimi:** Konfigürasyon üzerinden Execution Provider seçilebilir (`TensorRTExecutionProvider` → `OpenVINOExecutionProvider` → `CPUExecutionProvider` yedekleme zinciri).

### 5.3 Termal Kısma ve FPS Düşüşü Altında Kademeli Koruma

1. **Seviye 1 — Kuyruk Doygunluğu:** Çıkarım süresi kare aralığını (`33.3 ms`) aşarsa `RB1` üzerinde **Drop-Oldest** otomatik devreye girer; gecikme birikmez.
2. **Seviye 2 — ROI Sıkıştırma Kısılması:** Anomali patlamasında JPEG kalite katsayısı dinamik olarak düşürülür (ör. 80 → 60) ve kare başına kırpılan ROI sayısı üst sınırla (ör. maks. 4 ROI/frame) kısıtlanır.
3. **Seviye 3 — Watchdog ve Sağlık Raporlama:** `HealthMetricsReporter`, ardışık 5 saniye boyunca FPS eşik altına düşerse veya bellek kullanımı %85'i aşarsa `health.<node_id>.status` konusundan uyarı yayınlar ve systemd watchdog (`sd_notify`) durumunu günceller.

### 5.4 Profilleme ve Hata Ayıklama Entegrasyonu

* **Bellek Doğrulama:** `linux-valgrind` profili ile `Valgrind Memcheck` (sıfır sızıntı) ve `linux-debug-asan` profili ile `ASan` + `UBSan`.
* **Eşzamanlılık Doğrulama:** `linux-debug-tsan` profili ile `ThreadSanitizer` (lock-free atomik erişim doğrulaması).
* **Performans Profilleme:** `Valgrind Callgrind` + `perf` ile sıcak yol CPU çevrimi ve önbellek kaçırma (L1/L2 cache miss) analizi; çekirdek dökümleri (core dump) için `GDB` sembolleri.
