# `tactical-edge-vision` — Proje Yönetişimi, Mühendislik Kuralları ve Uygulama Yol Haritası

> **Durum:** Faz 0 (Kodlama Öncesi — Spesifikasyon ve Mimari Temel)  
> **Hedef Alan:** Savunma Sanayii Gömülü Bilgisayarlı Görü (Edge AI) & Taktik Sensör Yazılımı  
> **Referans Dokümanlar:** [README.md](./README.md) | [ARCHITECTURE.md](./ARCHITECTURE.md) | [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md)

---

## 1. Proje Özeti ve Kapsam

`tactical-edge-vision`, kaynak kısıtlı gömülü Linux sensör düğümleri (ARM64 / x86_64) üzerinde çalışan, yüksek performanslı ve deterministik bir **Modern C++17/20 Edge AI** uygulamasıdır. Sistem; kamera (V4L2) veya RTSP video akışlarından gerçek zamanlı görüntü alır, **ONNX Runtime** (INT8/FP16 kuantize YOLOv8 / RT-DETR) ile nesne tespiti ve çoklu hedef takibi (Multi-Object Tracking) yürütür; üretilen taktik telemetri ve kırpılmış anomali görüntülerini **ZeroMQ** (yerel düşük gecikmeli IPC) ve **RabbitMQ / AMQP** (merkez komuta istasyonuna güvenilir uplink) üzerinden iletir.

### Temel Mühendislik Hedefleri
| Parametre | Hedef Değer | İlgili Gereksinim |
| :--- | :--- | :--- |
| Uçtan Uca Çerçeve Gecikmesi (p95) | **< 35 ms / frame** (640×640, ≥ 30 FPS) | `SYS-REQ-03` |
| Sürekli Durum Bellek Kullanımı (RSS) | **≤ 512 MB** | `SYS-REQ-08` |
| Bellek Sızıntısı (Valgrind Memcheck) | **0 byte** (`definitely`, `indirectly`, `possibly lost = 0`) | `SYS-REQ-08` |
| Veri Yarışı (ThreadSanitizer) | **0 data race** | `SYS-REQ-09` |
| Kuyruk Doygunluk Politikası | **Drop-Oldest (Overwrite)** — Sınırsız kuyruk büyümesi yasaktır | `SYS-REQ-02` |
| Broker Kesintisinde Dayanıklılık | **Yerel Store-and-Forward Tamponu** (maks. 10.000 olay / 64 MB) | `SYS-REQ-07` |

---

## 2. AI Agent & Geliştirici Mühendislik Kuralları

Bu depoda kod üreten tüm mühendisler ve otonom AI ajanları aşağıdaki bağlayıcı kurallara uymak zorundadır:

### 2.1 Faz Disiplini ve Değişiklik Kontrolü
1. **Spesifikasyon Önceliği:** Kaynak kod yazılmadan önce ilgili modülün [ARCHITECTURE.md](./ARCHITECTURE.md) içindeki arayüz sözleşmesi ve [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md) içindeki doğrulama kriteri kontrol edilmelidir.
2. **İzlenebilirlik (Traceability):** Her yeni sınıf, PR ve test vakası mutlaka ilgili `SYS-REQ-XX` gereksinim kimliğine referans vermelidir.
3. **Kapsam Dışı Değişiklik Yasağı:** İlgili fazın görev tanımı dışındaki modüllere spekülatif ekleme veya erken soyutlama yapılmaz.

### 2.2 Modern C++17/20 & Gömülü Sistem Kodlama Standartları
1. **Katı RAII & Akıllı İşaretçiler:** Ham `new` / `delete` kullanımı **kesinlikle yasaktır**. Sahiplik modeli `std::unique_ptr`, paylaşımlı immutable tamponlar için yalnızca zorunlu alanlarda `std::shared_ptr`, görünüm (non-owning) için `std::span` / `std::string_view` ile ifade edilir.
2. **Sıcak Yolda (Hot Path) Sıfır Dinamik Bellek Tahsisi:** İlk ısınma (warmup) sonrasında yakalama → ön-işleme → çıkarım → takip döngüsünde `malloc`/`new` çağrısı yapılmaz. Tüm `cv::Mat` ve tensör tamponları başlangıçta `FramePool` üzerinden önceden tahsis edilir.
3. **Kilit-Serbest (Lock-Free) Eşzamanlılık:** Üretici-tüketici veri aktarımı yalnızca tek üretici / tek tüketici (SPSC) lock-free ring buffer (`std::atomic` acquire/release semantiği) üzerinden yapılır. Sıcak yolda `std::mutex` bloklaması yasaktır.
4. **İş Parçacığı Yaşam Döngüsü:** Tüm arka plan iş parçacıkları `std::jthread` ve `std::stop_token` ile yönetilir; `detached` thread (`detach()`) kullanımı yasaktır.
5. **Hata Yönetimi:** Sıcak yolda istisna (exception) fırlatılmaz; beklenen çalışma zamanı hataları (`RTSP kopması`, `AMQP zaman aşımı`, `kuyruk dolu`) için `ErrorCode` / `Result<T, E>` (C++20 uyumlu `tl::expected` veya dahili `Expected<T, E>`) kullanılır.
6. **Derleyici Sıkılaştırması:** Tüm hedefler `-Wall -Wextra -Wpedantic -Werror -Wconversion -Wshadow` (MSVC için `/W4 /WX`) bayrakları ile uyarı vermeden derlenmelidir.
7. **Biçimlendirme ve Statik Analiz:** `.clang-format` (Google/LLVM hibrit, 100 sütun) ve `.clang-tidy` (`cppcoreguidelines-*`, `modernize-*`, `performance-*`, `bugprone-*`, `concurrency-*`) kuralları CI kapısı olarak zorunludur.

### 2.3 Güvenlik ve Savunma Sınıfı Hijyen
1. **Gizli Bilgi Yasağı:** RTSP kimlik bilgileri, AMQP parola/sertifikaları ve IP adresleri kaynak koda gömülemez; yalnızca ortam değişkenleri veya dış yapılandırma dosyaları aracılığıyla enjekte edilir.
2. **Belirlenimci Kaynak Sınırları:** Her tampon, kuyruk, yeniden bağlanma geri çekilmesi (exponential backoff) ve yerel disk önbelleği üst sınıra (bounded cap) sahip olmalıdır.
3. **Test Zorunluluğu:** Birim testi (`GTest`) yazılmamış ve `ASan` + `UBSan` geçişi doğrulanmamış hiçbir kod parçası ana dala (`main`) birleştirilemez.

---

## 3. Hedef Klasör Yapısı

Aşağıdaki dizin mimarisi Faz 1 itibarıyla oluşturulacak olup tüm CMake hedefleri ve başlık yolu (`#include "tev/..."`) kuralları bu yapıya dayanır:

```text
tactical-edge-vision/
├── PROJECT.md                        # Proje yönetişimi, ajan kuralları, klasör yapısı, yol haritası
├── README.md                         # İngilizce proje vitrini, pipeline diyagramı, kurulum kılavuzu
├── ARCHITECTURE.md                   # C4 diyagramları, lock-free mimari, mesaj şemaları, kaynak yönetimi
├── V_MODEL_TEST_PLAN.md              # SYS-REQ-01..10, RTM tablosu, birim/entegrasyon doğrulama planı
├── CMakeLists.txt                    # Kök CMake 3.25+ yapılandırması
├── CMakePresets.json                 # Linux/Windows, Release, ASan, TSan, Valgrind derleme profilleri
├── .clang-format                     # Kod biçimlendirme standardı
├── .clang-tidy                       # Statik analiz kuralları
├── .gitignore                        # Derleme çıktıları, modeller, yerel önbellek istisnaları
│
├── include/
│   └── tev/                          # Dahili ve harici C++ başlık dosyaları
│       ├── core/                     # SpscRingBuffer, FramePool, Expected, Config, Metrics, Logger
│       ├── capture/                  # IFrameSource, RtspCaptureSource, V4l2CaptureSource
│       ├── inference/                # IInferenceEngine, OnnxEngine, YoloV8Adapter, RtDetrAdapter, ByteTracker
│       ├── middleware/               # ITelemetryPublisher, ZmqPublisher, AmqpPublisher, StoreAndForwardQueue
│       └── telemetry/                # TelemetrySerializer (Protobuf/JSON), FrameMetadata, TrackedTarget
│
├── src/
│   ├── main.cpp                      # Uygulama giriş noktası, sinyal yakalama, bağımlılık enjeksiyonu
│   ├── core/                         # Bellek havuzu, yapılandırma yükleyici, sağlık/metrik izleyicisi
│   ├── capture/                      # Kamera/RTSP yakalama iş parçacığı ve kopma kurtarma makinesi
│   ├── inference/                    # ONNX Runtime çıkarım boru hattı, NMS, takipçi ve ROI kırpma
│   └── middleware/                   # ZeroMQ IPC PUB/SUB, RabbitMQ AMQP istemcisi ve yerel tamponlama
│
├── proto/
│   └── tactical_telemetry.proto      # Protobuf v3 telemetri, hedef ve anomali alarm şemaları
│
├── configs/
│   ├── edge_node_default.yaml        # Gömülü Linux üretim varsayılan profili
│   └── dev_local.yaml                # Geliştirme ve simülasyon profili
│
├── tests/
│   ├── unit/                         # GTest birim testleri (RingBuffer, FramePool, NMS, Tracker, Serializer)
│   ├── integration/                  # Uçtan uca pipeline, RTSP drop, RabbitMQ kesinti/kurtarma testleri
│   ├── mocks/                        # Sahte kamera kaynağı, sahte ONNX motoru, sahte AMQP brokerı
│   └── fixtures/                     # Sentetik test kareleri, örnek yapılandırmalar, örnek Protobuf/JSON yükleri
│
├── benchmarks/
│   ├── bm_ring_buffer.cpp            # SPSC Ring Buffer gecikme ve verim (throughput) mikro-benchmarkları
│   ├── bm_inference_pipeline.cpp     # Ön-işleme + ONNX + Tracker p50/p95/p99 gecikme ölçümü
│   └── soak_test_runner.sh           # Uzun süreli bellek sızıntısı ve CPU kararlılık betiği
│
├── docker/
│   ├── Dockerfile                    # Multi-stage build (builder -> dev/valgrind -> minimal runtime)
│   └── docker-compose.yml            # Yerel RabbitMQ, RTSP simülatörü (MediaMTX) ve TEV düğümü yığını
│
└── .github/
    └── workflows/
        └── ci.yml                    # Build + GTest + ASan/TSan/UBSan + Valgrind + Docker doğrulaması
```

---

## 4. Faz 1–5 Uygulama Yol Haritası

| Faz | Ad | Ana Teslimatlar | İlgili Gereksinimler | Çıkış Kriteri (Definition of Done) |
| :--- | :--- | :--- | :--- | :--- |
| **Faz 0** | **Spesifikasyon & Mimari (Mevcut)** | `PROJECT.md`, `README.md`, `ARCHITECTURE.md`, `V_MODEL_TEST_PLAN.md`, Git repo başlangıcı | Tümü (`SYS-REQ-01..10`) | 4 temel dokümanın birbiriyle %100 tutarlı şekilde onaylanması ve ilk commit. |
| **Faz 1** | **Çekirdek Altyapı & Lock-Free Temel** | `CMakeLists.txt`, `CMakePresets.json`, `FramePool`, `SpscRingBuffer<T, N>`, `Expected<T, E>`, `spdlog` entegrasyonu, `std::jthread` yaşam döngüsü, GTest & CI iskeleti | `SYS-REQ-02`, `SYS-REQ-08`, `SYS-REQ-09`, `SYS-REQ-10` | Ring buffer birim testleri ve çok iş parçacıklı stres testleri ASan + TSan + Valgrind (0 leak) ile geçer. |
| **Faz 2** | **Video Yakalama & Dayanıklı RTSP (`src/capture`)** | `IFrameSource`, OpenCV V4L2/RTSP yakalayıcı, üstel geri çekilmeli (exponential backoff) yeniden bağlanma, Drop-Oldest sayaçları, sentetik RTSP test düzeneği | `SYS-REQ-01`, `SYS-REQ-02`, `SYS-REQ-09` | ≥ 30 FPS kararlı yakalama; RTSP akışı kesilip açıldığında ≤ 5 s içinde kayıpsız toparlanma; yavaş tüketici altında bounded latency doğrulaması. |
| **Faz 3** | **Edge AI Çıkarım & Hedef Takibi (`src/inference`)** | ONNX Runtime INT8/FP16 oturum yöneticisi, sıfır-tahsisli letterbox/normalizasyon, YOLOv8 & RT-DETR çözücü adaptörleri, ByteTrack/Kalman takipçi, anomali ROI kırpma | `SYS-REQ-03`, `SYS-REQ-04`, `SYS-REQ-05`, `SYS-REQ-08` | 640×640 modelde p95 uçtan uca gecikme < 35 ms; takipçi ID sürekliliği testlerinin geçmesi; sıcak yolda 0 heap tahsisi. |
| **Faz 4** | **Taktik Middleware & Telemetri (`src/middleware`)** | `tactical_telemetry.proto`, Protobuf & JSON serileştiriciler, ZeroMQ IPC PUB/SUB yayıncısı, RabbitMQ AMQP 0-9-1 yayıncısı (publisher confirms), yerel Store-and-Forward tamponu | `SYS-REQ-06`, `SYS-REQ-07`, `SYS-REQ-10` | ZeroMQ yerel gecikme < 2 ms; RabbitMQ kesintisinde olayların yerel tampona yazılıp bağlantı gelince FIFO sırayla iletilmesi. |
| **Faz 5** | **Sertleştirme, Profilleme & Gömülü Dağıtım** | Multi-stage Docker imajları, Valgrind Memcheck/Callgrind + GDB profilleme raporu, 24 saatlik soak testi, RTM doğrulama kapanışı, `v1.0.0` etiketi | Tümü (`SYS-REQ-01..10`) | Tüm RTM satırları `PASS`, RSS ≤ 512 MB, 0 bellek sızıntısı, Docker çalışma zamanı imajı < 250 MB. |

---

## 5. Araç Zinciri ve Derleme Profilleri Özeti

Faz 1 ile birlikte `CMakePresets.json` içinde tanımlanacak zorunlu yapılandırmalar:

* **`linux-release`:** GCC 12+/Clang 16+, `-O3 -march=native` (veya hedef ARM64 için `-mcpu=cortex-a78ae`), LTO aktif, sembol soyulmamış ayrı debuginfo.
* **`linux-debug-asan`:** `-O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer` (bellek ihlalleri ve tanımsız davranış yakalama).
* **`linux-debug-tsan`:** `-O1 -g -fsanitize=thread -fno-omit-frame-pointer` (lock-free kuyruk ve thread yaşam döngüsü veri yarışı kontrolü).
* **`linux-valgrind`:** `-O1 -g -fno-omit-frame-pointer` (ASan olmadan; `valgrind --tool=memcheck --leak-check=full --error-exitcode=1` ve `callgrind` profilleri için).
* **`windows-msvc-release`:** Windows geliştirme istasyonlarında hızlı çekirdek derleme ve birim test doğrulaması için MSVC 2022 + Ninja profili.
