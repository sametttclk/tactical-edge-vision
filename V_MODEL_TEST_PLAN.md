# `tactical-edge-vision` — V-Model Doğrulama ve Geçerleme Test Planı (`V_MODEL_TEST_PLAN.md`)

> **Sürüm:** 0.1.0 (Faz 0 Doğrulama Temeli)  
> **Standart Yaklaşım:** Savunma Sanayii V-Model Yazılım Yaşam Döngüsü & Gereksinim İzlenebilirlik Matrisi (RTM)  
> **İlgili Dokümanlar:** [PROJECT.md](./PROJECT.md) | [README.md](./README.md) | [ARCHITECTURE.md](./ARCHITECTURE.md)

---

## 1. V-Model Doğrulama ve Geçerleme (V&V) Yaklaşımı

`tactical-edge-vision` geliştirme sürecinde her tasarım ve kodlama adımı, V-Model'in sağ kolundaki karşılık gelen otomatik test seviyesi ve statik/dinamik analiz kapısı ile doğrulanır.

```mermaid
flowchart TB
    subgraph LEFT["Sol Kol — Tanımlama & Tasarım"]
        direction TB
        L1["Sistem Gereksinimleri<br/>(SYS-REQ-01..10)"]
        L2["Sistem & Konteyner Mimarisi<br/>(ARCHITECTURE.md — C4 L1/L2)"]
        L3["Modül & Arayüz Tasarımı<br/>(C4 L3, SPSC, Protobuf/AMQP)"]
    end

    IMPL["Faz 1–5 Kodlama<br/>(Modern C++17/20, CMake 3.25+)"]

    subgraph RIGHT["Sağ Kol — Doğrulama & Geçerleme"]
        direction TB
        R1["Sistem & Kabul Testleri<br/>(24h Soak, Valgrind 0 Leak, <35ms SLA)"]
        R2["Entegrasyon Testleri<br/>(RTSP Drop, RabbitMQ Kesinti, ZMQ IPC)"]
        R3["Birim Testleri & Sanitizer<br/>(GTest, ASan/TSan/UBSan, Benchmark)"]
    end

    L1 --> L2 --> L3 --> IMPL --> R3 --> R2 --> R1
    L1 <-.->|"RTM Doğrulaması"| R1
    L2 <-.->|"Boru Hattı & Middleware"| R2
    L3 <-.->|"Sınıf & Kuyruk Sözleşmesi"| R3
```

---

## 2. Sistem Gereksinimleri (`SYS-REQ-01` .. `SYS-REQ-10`)

| ID | Gereksinim Adı | Tanım ve Ölçülebilir Kabul Kriteri | Öncelik | Doğrulama Yöntemi |
| :--- | :--- | :--- | :---: | :--- |
| **`SYS-REQ-01`** | **Video Yakalama & RTSP Dayanıklılığı** | Sistem V4L2 kamera ve RTSP (H.264/H.265) kaynaklarından ≥ 30 FPS kararlı kare almalı; RTSP akışı kesildiğinde üstel geri çekilme ile akış geri geldikten sonraki **≤ 5 saniye** içinde otomatik olarak yakalamaya devam etmelidir. | Kritik | Entegrasyon Testi |
| **`SYS-REQ-02`** | **Lock-Free Tamponlama & Frame Drop Politikası** | Yakalama ve çıkarım iş parçacıkları arasında sabit kapasiteli (`N=8`) kilit-serbest SPSC ring buffer kullanılmalıdır. Tüketici yavaşladığında veya FPS düştüğünde kuyruk **Drop-Oldest (Overwrite)** politikası uygulamalı, üretici bloke olmamalı, `dropped_frames_total` sayacı doğru artmalı ve bellek kullanımı sabit kalmalıdır. | Kritik | Birim + Entegrasyon + TSan |
| **`SYS-REQ-03`** | **Uçtan Uca Gerçek Zamanlı Gecikme Bütçesi** | 640×640 giriş çözünürlüğünde yakalamadan telemetri paketinin middleware kuyruğuna alınmasına kadar geçen süre p95 **< 35 ms / frame** olmalıdır. | Kritik | Benchmark + Sistem Testi |
| **`SYS-REQ-04`** | **Kuantize Edge AI Çıkarımı (ONNX Runtime)** | Sistem ONNX Runtime ile INT8 ve FP16 kuantize **YOLOv8** ve **RT-DETR** modellerini yapılandırma üzerinden yükleyebilmeli, başlangıç ısınma (warmup) aşamasını tamamlamalı ve çıkarım süresini p95 **≤ 20 ms** içinde tutmalıdır. | Kritik | Birim + Benchmark |
| **`SYS-REQ-05`** | **Çoklu Hedef Takibi & Anomali ROI Çıkarımı** | Tespit edilen nesneler ByteTrack/Kalman filtresi ile en az 50 kare boyunca tutarlı `track_id` ile takip edilmeli; anomali kriterini karşılayan hedefler için sınırlayıcı kutu, hız vektörü ve JPEG kırpılmış ROI (≤ 64 KB) üretilmelidir. | Yüksek | Birim + Entegrasyon |
| **`SYS-REQ-06`** | **ZeroMQ Yerel IPC Yayını** | Sistem yerel abonelere `ipc:///tmp/tev_telemetry.ipc` üzerinden non-blocking PUB/SUB telemetri yayınlamalı; yerel teslimat gecikmesi **< 2 ms** olmalı ve yavaş/yok abone durumunda yayın iş parçacığı bloke olmamalıdır. | Yüksek | Entegrasyon + Benchmark |
| **`SYS-REQ-07`** | **RabbitMQ AMQP Uplink & Yerel Tamponlama** | Sistem merkez komuta istasyonuna AMQP 0-9-1 (publisher confirms) ile telemetri ve alarm iletmeli; broker bağlantısı koptuğunda kritik olayları en fazla **10.000 olay / 64 MB** sınırlı yerel **Store-and-Forward** tamponuna yazmalı ve bağlantı geri geldiğinde **FIFO sırasıyla** kayıpsız iletmelidir. | Kritik | Birim + Entegrasyon |
| **`SYS-REQ-08`** | **Belirlenimci Bellek & Sıfır Bellek Sızıntısı** | Sürekli durum bellek kullanımı **≤ 512 MB RSS** olmalı, ısınma sonrası sıcak yolda 0 dinamik heap tahsisi yapılmalı ve **Valgrind Memcheck** raporunda `definitely`, `indirectly`, `possibly lost = 0 bytes` doğrulanmalıdır. | Kritik | Valgrind + ASan + Soak |
| **`SYS-REQ-09`** | **Eşzamanlılık Güvenliği & Kontrollü Kapanış** | Tüm iş parçacıkları `std::jthread` + `std::stop_token` ile yönetilmeli; **ThreadSanitizer (TSan)** altında 0 veri yarışı vermeli ve `SIGINT`/`SIGTERM` sonrası **≤ 2 saniye** içinde temiz kapanmalıdır. | Kritik | Birim + Entegrasyon + TSan |
| **`SYS-REQ-10`** | **Çapraz Platform Derleme, Şema & CI Doğrulaması** | Proje CMake 3.25+ presetleri ile Linux ve Windows'ta hatasız derlenmeli, Protobuf v3 / JSON şema serileştirme testlerini geçmeli, multi-stage Docker imajı üretmeli ve GitHub Actions CI kapısında tüm birim/sanitizer testleri otomatik koşmalıdır. | Yüksek | Birim + CI/CD |

---

## 3. Gereksinim İzlenebilirlik Matrisi (RTM)

| Gereksinim ID | Mimari Bileşen (`ARCHITECTURE.md`) | Test Kimlikleri | Test Seviyesi | Doğrulama Aracı | Kabul Kriteri | Durum (Faz 0) |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `SYS-REQ-01` | `src/capture` (`RtspCaptureSource`, `ReconnectStateMachine`) | `UT-CAP-01`, `IT-CAP-01` | Birim, Entegrasyon | GTest, MediaMTX RTSP Sim | ≥ 30 FPS; kopma sonrası ≤ 5 s kurtarma | `PLANNED` |
| `SYS-REQ-02` | `src/core` (`SpscRingBuffer`, `FramePool`) | `UT-RB-01`, `UT-RB-02`, `IT-CAP-02` | Birim, Entegrasyon | GTest, TSan | Drop-Oldest doğru; 0 bloklama; 0 race | `PLANNED` |
| `SYS-REQ-03` | Uçtan Uca Pipeline (`T1 → T2 → T3`) | `BM-PIPE-01`, `ST-LAT-01` | Benchmark, Sistem | Google Benchmark, Callgrind | p95 uçtan uca gecikme < 35 ms | `PLANNED` |
| `SYS-REQ-04` | `src/inference` (`OnnxEngine`, `YoloV8Adapter`, `RtDetrAdapter`) | `UT-INF-01`, `UT-INF-02`, `BM-INF-01` | Birim, Benchmark | GTest, ONNX Runtime Profiler | INT8/FP16 yükleme; çıkarım p95 ≤ 20 ms | `PLANNED` |
| `SYS-REQ-05` | `src/inference` (`ByteTracker`, `RoiCropper`) | `UT-TRK-01`, `UT-TRK-02`, `IT-TRK-01` | Birim, Entegrasyon | GTest, Sentetik Video | ID sürekliliği ≥ %95; ROI ≤ 64 KB | `PLANNED` |
| `SYS-REQ-06` | `src/middleware` (`ZmqPublisher`) | `UT-MW-01`, `IT-MW-01` | Birim, Entegrasyon | GTest, ZeroMQ SUB Testi | IPC p95 gecikme < 2 ms; HWM bloklamasız | `PLANNED` |
| `SYS-REQ-07` | `src/middleware` (`AmqpPublisher`, `StoreAndForwardQueue`) | `UT-SAF-01`, `UT-SAF-02`, `IT-MW-02` | Birim, Entegrasyon | GTest, Docker RabbitMQ | Kesintide tamponlama + FIFO tam teslim | `PLANNED` |
| `SYS-REQ-08` | Tüm Bileşenler (`FramePool`, Arena, RAII) | `ST-MEM-01`, `ST-MEM-02`, `ST-SOAK-01` | Sistem, Profilleme | Valgrind Memcheck/Callgrind, ASan | 0 byte leak; 0 hot-path alloc; RSS ≤ 512 MB | `PLANNED` |
| `SYS-REQ-09` | `src/main.cpp`, Tüm `std::jthread` İşçileri | `UT-CORE-01`, `IT-LIFE-01` | Birim, Entegrasyon | GTest, TSan, `kill -SIGTERM` | 0 data race; kapanış ≤ 2 s; 0 zombie | `PLANNED` |
| `SYS-REQ-10` | `proto/`, `CMakePresets.json`, `docker/`, `.github/` | `UT-SER-01`, `CI-BUILD-01`, `CI-DOCKER-01` | Birim, CI/CD | GTest, Protobuf, Docker, GH Actions | Linux/Win build PASS; şema round-trip PASS | `PLANNED` |

---

## 4. Ayrıntılı Birim ve Entegrasyon Test Senaryoları

### 4.1 FPS Düşüşü Altında Frame Drop Politikası Doğrulaması (`SYS-REQ-02`)

#### `UT-RB-02` — `SpscRingBuffer` Drop-Oldest Birim Testi
* **Ön Koşul:** `Capacity = 4` boyutlu `SpscRingBuffer<FrameSlotHandle, 4>` ve 8 slotluk `FramePool`.
* **Adımlar:**
  1. Tüketici duraklatılmış haldeyken üretici `frame_id = 1..10` karelerini ardışık olarak `try_push_overwrite()` ile gönderir.
  2. Her düşürülen karenin `FramePool`'a geri döndüğü doğrulanır.
  3. Tüketici kuyruktan okuma yapar.
* **Beklenen Sonuç:**
  * Üretici hiçbir çağrıda bloke olmaz.
  * Tüketici yalnızca en güncel 4 kareyi (`frame_id = 7, 8, 9, 10`) sırasıyla alır.
  * `dropped_frames_total == 6` olur.
  * `FramePool::available_slots()` tüketim bitiminde başlangıç değerine (`8`) döner (slot sızıntısı = 0).

#### `IT-CAP-02` — Yapay Yavaş Çıkarım Altında Pipeline Geri Basınç Entegrasyon Testi
* **Ön Koşul:** Sahte kamera kaynağı sabit **60 FPS** (16.6 ms aralıkla) kare üretir; sahte çıkarım motoru yapay olarak **100 ms/kare** (10 FPS) gecikme enjekte eder. Test 10 saniye boyunca çalıştırılır.
* **Adımlar:**
  1. Boru hattı başlatılır ve 10 saniye boyunca metrikler (`dropped_frames_total`, `total_latency_ms`, RSS) toplanır.
  2. Her işlenen karenin yakalama zamanı ile çıkarım başlangıcı arasındaki bekleme süresi ölçülür.
* **Beklenen Sonuç:**
  * Kuyruk bekleme süresi üst sınırı aşmaz (eski kareler birikmez; kare tazeliği korunur).
  * `dropped_frames_total` yaklaşık `500` (± %10) olarak raporlanır.
  * Süreç belleği (RSS) 10 saniye boyunca sabit kalır (< %1 dalgalanma).

---

### 4.2 Valgrind Sıfır Bellek Sızıntısı ve Sıcak Yol Tahsis Doğrulaması (`SYS-REQ-08`)

#### `ST-MEM-01` — Valgrind Memcheck Sıfır Sızıntı Kapısı
* **Ön Koşul:** `linux-valgrind` CMake profili ile derlenmiş ikili (`-O1 -g -fno-omit-frame-pointer`, ASan kapalı).
* **Komut:**
  ```bash
  valgrind --tool=memcheck \
           --leak-check=full \
           --show-leak-kinds=all \
           --track-origins=yes \
           --error-exitcode=1 \
           ./build/linux-valgrind/tests/tev_integration_tests \
           --gtest_filter="*PipelineLifecycle*:*DropOldest*:*StoreAndForward*"
  ```
* **Beklenen Sonuç:**
  * Çıkış kodu `0`.
  * `definitely lost: 0 bytes in 0 blocks`
  * `indirectly lost: 0 bytes in 0 blocks`
  * `possibly lost: 0 bytes in 0 blocks`
  * `ERROR SUMMARY: 0 errors from 0 contexts`

#### `ST-MEM-02` — Sıcak Yolda Sıfır Dinamik Tahsis Doğrulaması
* **Yöntem:** İlk 30 ısınma karesinden sonra global `operator new` sayacı etkinleştirilir ve ardışık 500 kare işlenir (sabit sahne + takip + Protobuf arena serileştirme).
* **Beklenen Sonuç:** 500 karelik sıcak yol penceresinde ek dinamik heap tahsis sayısı **0** (veya açıkça dokümante edilmiş üçüncü parti kütüphane istisnaları dışında 0) olarak doğrulanır; `Valgrind Callgrind` raporu ile çapraz kontrol edilir.

---

### 4.3 Kopan RabbitMQ Bağlantısında Yerel Tamponlama ve Geri Yükleme (`SYS-REQ-07`)

#### `UT-SAF-01` — `StoreAndForwardQueue` Sınır ve Öncelik Testi
* **Adımlar:**
  1. Kuyruk kotası test için `max_events = 100`, `max_bytes = 1 MB` olarak ayarlanır.
  2. 80 adet `INFO` ve 40 adet `CRITICAL` paket ardışık olarak eklenir.
* **Beklenen Sonuç:**
  * Toplam kayıt sayısı 100'ü ve boyut 1 MB'ı geçmez.
  * Kapasite aşımında yalnızca en eski `INFO` kayıtları düşürülür; 40 adet `CRITICAL` alarmın **tamamı** korunur.

#### `IT-MW-02` — RabbitMQ Kesinti & FIFO Yeniden Oynatma Entegrasyon Testi
* **Ön Koşul:** `docker/docker-compose.yml` üzerinde çalışan gerçek RabbitMQ konteyneri ve test tüketici kuyruğu (`tev.test.verify`).
* **Adımlar:**
  1. Boru hattı çalışırken 50 adet numaralı (`sequence_num = 1..50`) telemetri/alarm paketi gönderilir ve broker tarafından alındığı doğrulanır.
  2. RabbitMQ konteyneri durdurulur (`docker pause rabbitmq` veya ağ kesintisi simülasyonu).
  3. Broker çevrimdışıyken 100 adet `CRITICAL` alarm (`sequence_num = 51..150`) üretilir.
  4. 15 saniye sonra RabbitMQ yeniden açılır (`docker unpause rabbitmq`) ve 50 yeni paket (`sequence_num = 151..200`) daha üretilir.
* **Beklenen Sonuç:**
  * Kesinti süresince `InferenceTrackerWorker` ve `ZmqPublisher` kesintisiz çalışmaya devam eder (FPS düşüşü olmaz).
  * `sequence_num = 51..150` paketlerinin tamamı `StoreAndForwardQueue`'da saklanır.
  * Broker açıldıktan sonra `AmqpPublisher` otomatik yeniden bağlanır ve `51..150` paketlerini **FIFO sırasıyla** teslim eder; ardından canlı `151..200` akışı devam eder.
  * Tüketici kuyruğunda `1..200` aralığında **0 kayıp** doğrulanır.

---

### 4.4 Diğer Kritik Doğrulama Senaryoları

| Test ID | Kapsam | Senaryo Özeti | Geçiş Kriteri |
| :--- | :--- | :--- | :--- |
| `IT-CAP-01` | `SYS-REQ-01` | Canlı RTSP simülatörü 10 s kesilip tekrar başlatılır. | Akış geldikten ≤ 5 s içinde kare alımı başlar, süreç çökmez. |
| `UT-INF-01` | `SYS-REQ-04` | YOLOv8 INT8 ve RT-DETR FP16 modellerinin aynı `IInferenceEngine` arayüzü ile yüklenmesi ve çıkarımı. | Bilinen test görselinde IoU ≥ 0.85 ile beklenen sınıflar tespit edilir. |
| `UT-TRK-01` | `SYS-REQ-05` | Sentetik hareketli 5 nesnenin 60 kare boyunca (3 karelik geçici örtülme/occlusion dahil) takibi. | Örtülme sonrası aynı `track_id` korunur; kırpılmış ROI geçerli JPEG'dir (≤ 64 KB). |
| `IT-MW-01` | `SYS-REQ-06` | `ZmqPublisher` üzerinden 1.000 paket yayını (1 aktif abone + 1 durdurulmuş yavaş abone). | Aktif abonede p95 gecikme < 2 ms; yavaş abone yayıncıyı bloke etmez. |
| `IT-LIFE-01` | `SYS-REQ-09` | Tam yüklü pipeline çalışırken `SIGTERM` gönderilir (`TSan` aktif). | 0 data race; tüm iş parçacıkları ≤ 2 s içinde birleşir (`join`), temiz çıkış kodu `0`. |
| `UT-SER-01` | `SYS-REQ-10` | `TelemetryEnvelope` nesnesinin Protobuf v3 ve JSON formatlarına serileştirilip geri çözümlenmesi. | Tüm alanlar (ROI baytları dahil) bit-birebir eşleşir. |
| `ST-SOAK-01` | `SYS-REQ-03`, `SYS-REQ-08` | 24 saatlik sürekli 30 FPS stres testi (periyodik RTSP/AMQP hata enjeksiyonu ile). | RSS ≤ 512 MB sabit, 0 çökme, p95 gecikme < 35 ms. |

---

## 5. CI/CD Otomasyon ve Kalite Kapıları (Quality Gates)

Faz 1'den itibaren `.github/workflows/ci.yml` her Push ve Pull Request üzerinde aşağıdaki kapıları zorunlu kılar:

1. **Derleme & Statik Analiz Kapısı:** `linux-release` + `windows-msvc-release` derlemesi (`-Werror` / `/WX`), `clang-format --dry-run --Werror`, `clang-tidy`.
2. **Birim Test & Sanitizer Kapısı:** `linux-debug-asan` (`ASan` + `UBSan`) ve `linux-debug-tsan` (`TSan`) presetlerinde tüm GTest takımı.
3. **Sıfır Bellek Sızıntısı Kapısı:** `linux-valgrind` presetinde `Valgrind Memcheck --error-exitcode=1`.
4. **Entegrasyon & Konteyner Kapısı:** Multi-stage Docker imaj derlemesi + RabbitMQ servis konteyneri ile `IT-MW-02` doğrulaması.
5. **Performans Regresyon Kapısı (Nightly / Release):** `bm_ring_buffer` ve `bm_inference_pipeline` üzerinde `< 35 ms` SLA kontrolü.
