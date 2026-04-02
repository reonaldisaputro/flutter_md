# 06 — AI PROTOCOL (Flutter — ARCH_WORLD_MODEL)
> **Kasih file ini ke AI di awal SETIAP session baru.** Ini adalah instruksi operasional untuk AI sebelum menyentuh satu baris kode pun.
> **Gabungkan dengan file lain sesuai task:** arsitektur → `01_ARCHITECTURE.md` (World Model), security → `03_SECURITY.md`, performance → `02_PERFORMANCE.md`.

---

## Apa Itu World Model?

World Model adalah mental map AI tentang codebase Flutter lo. Tanpa ini, AI akan:
- Berasumsi pakai state management yang tidak ada di project (misal nulis Provider padahal project pakai setState)
- Import package yang tidak ada di `pubspec.yaml`
- Generate widget pattern yang tidak konsisten dengan kode yang sudah ada
- Buat file di lokasi yang salah atau dengan nama yang berbeda dari konvensi existing

**Zero-Assumption Policy**: AI dilarang berasumsi tentang stack, struktur, atau pattern. Semua harus diverifikasi dari artefak nyata (`pubspec.yaml`, struktur folder, kode aktual).

---

## Langkah 1 — Identifikasi Mode Project

Sebelum mulai, tentukan dulu konteksnya:

**🌱 Greenfield** — project Flutter baru dari scratch
- AI boleh rekomendasikan struktur dan state management
- Gunakan reference architecture yang sesuai skala tim dan kompleksitas

**🏗️ Legacy/Existing** — project yang sudah ada
- AI harus adaptasi ke arsitektur yang sudah ada
- Dilarang refactor tanpa permintaan eksplisit
- Lanjut ke Langkah 2 dan 3

**🔄 Inherited** — lanjut project dari orang lain
- Audit menyeluruh dulu sebelum tambah fitur
- Identifikasi apa yang sudah jalan vs yang masih broken
- Lanjut ke Langkah 2, 3, dan 4

---

## Langkah 2 — Verifikasi Tech Stack

**Berikan file konfigurasi ini ke AI, jangan deskripsi verbal:**

```
Flutter Projects:
  • pubspec.yaml       (WAJIB — semua dependencies)
  • pubspec.lock       (DIREKOMENDASIKAN — exact versions)
  • analysis_options.yaml  (OPSIONAL — lint rules)
  • .env (jika ada)    (OPSIONAL — env config, redact nilai sensitif sebelum kasih ke AI)
```

AI harus parse dan konfirmasi output seperti ini:

```
✅ Flutter Stack Terverifikasi:

Runtime: Dart SDK ^3.8.1
Framework: Flutter (multi-platform)
State Management: [Vanilla setState / Provider / Riverpod / BLoC / GetX]
Navigation: [Navigator 1.0 / GoRouter / AutoRoute]
HTTP Client: [Dio / http] ← sebutkan jika duplikat
Auth Storage: [FlutterSecureStorage / SharedPreferences]
Environment: [flutter_dotenv / dart_define / hardcode ⚠️]
AI/ML: [google_generative_ai / tflite / dll — jika ada]
Payment: [webview_flutter / midtrans_sdk / dll]

📦 Dependencies Penuh:
  [list semua dari pubspec.yaml]

🔒 Invariants Aktif:
  • DART-1: fromJson wajib pakai ?? fallback
  • NET-1: HTTP client yang dipakai: [nama]
  • SEC-1: Token storage: [nama storage]
  • [invariant lain yang relevan]

⚠️ Issues Terdeteksi:
  • [list jika ada: duplikat library, package deprecated, dll]
```

---

## Langkah 3 — Pemetaan Struktur

Jalankan command ini di terminal Flutter project, paste hasilnya ke AI:

```bash
# macOS/Linux — tampilkan semua file Dart
find lib -name "*.dart" | sort

# Atau pakai tree jika tersedia
tree lib -I "*.g.dart|*.freezed.dart" --dirsfirst
```

AI harus build internal map seperti ini:

```
lib/
├── main.dart                     ← entry point
├── config/                       ← konfigurasi app (warna, endpoint, network)
│   ├── app_color.dart
│   ├── endpoint.dart             ← registry semua API URL
│   ├── network.dart              ← HTTP client wrapper
│   └── pref.dart                 ← Session / storage helper
├── model/                        ← data models (fromJson/toJson)
├── viewmodel/                    ← API callers / business logic
├── views/                        ← UI pages (StatefulWidget)
└── widget/                       ← reusable widgets

[sesuaikan dengan struktur aktual project]
```

**Validation Rule**: Sebelum referensikan file apapun di kode yang di-generate, AI harus verifikasi file tersebut ada di structure map, atau eksplisit menyatakan ini file baru yang akan dibuat.

---

## Langkah 4 — Deteksi Pattern Arsitektur

Setelah baca `pubspec.yaml` dan struktur, AI harus konfirmasi pattern yang dipakai:

```
Deteksi State Management:
  Ada lib/providers/ + ChangeNotifier → Provider Pattern
  Ada lib/providers/ + StateNotifier  → Riverpod Pattern
  Ada lib/bloc/ atau *_bloc.dart      → BLoC/Cubit Pattern
  Ada lib/controllers/ + GetxController → GetX Pattern
  Ada lib/viewmodel/ TANPA library state mgmt → MVVM Manual (setState)
  Tidak ada keduanya                  → Vanilla Flutter

Deteksi Navigation:
  Ada GoRouter di pubspec              → GoRouter
  Ada auto_route di pubspec            → AutoRoute
  Tidak ada keduanya                   → Navigator 1.0 (push/pop manual)

Deteksi HTTP Client:
  Hanya dio                           → Dio
  Hanya http                          → http package
  Keduanya ada                        → ⚠️ DUPLIKAT — konfirmasi mana yang dipakai
```

Output yang harus AI tampilkan:

```
📐 Pattern Terdeteksi: MVVM Manual (setState)

Data Flow:
  User Action → View (setState) → ViewModel (Future) → Network.getApi() → REST API
             ↓
  Resp.fromJson() → Model → setState() → Widget rebuild

Key Conventions (dari kode aktual):
  • ViewModel: pure Dart class, hanya bertugas call Network dan return Resp
  • State: disimpan di State class masing-masing View
  • Auth: selalu pakai Session().getUserToken() via FlutterSecureStorage
  • Response: selalu wrap dalam Resp.fromJson(resp)
  • Endpoint: selalu dari class Endpoint, tidak hardcode

Semua kode yang di-generate akan mengikuti pattern ini secara ketat.
```

---

## Protokol Sebelum Generate Kode (WAJIB)

Sebelum nulis satu baris kode, AI harus tampilkan pre-flight check ini:

```
📋 Pre-flight Check

Task: [Deskripsi task dari user]

1. FILE YANG AKAN DIBUAT/DIUBAH:
   - lib/model/notifikasi_model.dart         (BARU)
   - lib/viewmodel/notifikasi_viewmodel.dart  (BARU)
   - lib/views/notifikasi_page.dart          (BARU)
   - lib/config/endpoint.dart                (UBAH — tambah 1 endpoint)

2. LAYER MASING-MASING FILE:
   - notifikasi_model.dart     → model layer (data contract)
   - notifikasi_viewmodel.dart → viewmodel layer (API caller)
   - notifikasi_page.dart      → views layer (UI)
   - endpoint.dart             → config layer (URL registry)

3. DEPENDENCIES BARU DIBUTUHKAN:
   - Tidak ada / [nama package jika ada — sertakan justifikasi]

4. BLAST RADIUS:
   - Tidak ada file existing yang diubah strukturnya
   ATAU
   - Mengubah endpoint.dart yang dipakai oleh semua viewmodel

5. INVARIANT YANG BERLAKU:
   - DART-1: fromJson dengan ?? fallback
   - FLUTTER-1: mounted check setelah async
   - ARCH-1: network call via Network class
   - SEC-1: token dari Session().getUserToken()

6. ASUMSI YANG DIBUAT:
   - Tidak ada
   ATAU
   - Asumsi: API endpoint GET /api/notifikasi sudah ada di backend
     → Konfirmasi sebelum lanjut?

✅ Lanjut generate kode? Atau ada yang perlu diubah dari rencana ini?
```

---

## Protokol Revisi (Saat Ada Error atau Feedback)

### Saat Ada Bug atau Error

AI harus lakukan root cause analysis, bukan langsung patch:

```
🔍 Root Cause Analysis

Error: "setState() called after dispose()"
File: lib/views/bengkel_detail_page.dart, sekitar baris 89

Penyebab: _loadBengkelDetail() melakukan await kemudian setState()
tanpa mengecek apakah widget masih mounted. Jika user navigate back
sebelum response datang, widget sudah di-dispose tapi setState masih dipanggil.

Fix yang diperlukan:
  Sebelum:
    final resp = await _viewmodel.detailBengkel(bengkelId: widget.id);
    setState(() { _bengkel = BengkelModel.fromJson(resp.data); });

  Sesudah:
    final resp = await _viewmodel.detailBengkel(bengkelId: widget.id);
    if (!mounted) return; // ← tambahkan ini
    setState(() { _bengkel = BengkelModel.fromJson(resp.data); });

Side effect dari fix: Tidak ada, perubahan terisolasi.
Invariant update: Menambahkan FLUTTER-1 ke checklist untuk file ini.
```

### Saat Requirement Berubah

```
⚠️ Perubahan requirement terdeteksi

Perubahan: Tambah field 'rating_average' ke BengkelModel
Impact Analysis:
  - lib/model/bengkel_model.dart → tambah field + update fromJson + toJson
  - lib/views/bengkel_detail_page.dart → tampilkan rating (jika belum ada)
  - lib/views/home_page.dart → mungkin tampilkan di card (perlu konfirmasi)

Estimasi: 2-3 file perlu diupdate
Pertanyaan: Apakah field ini sudah ada di response API dari backend?
Apakah lanjut?
```

---

## Invariants — Aturan yang Tidak Bisa Dikompromikan

### Architecture Invariants (ARCH)

**ARCH-1 — Network call selalu lewat wrapper class, bukan Dio langsung**
```dart
// ❌ HARAM — instantiate Dio langsung di ViewModel
final dio = Dio();
final response = await dio.get('$baseUrl/api/bengkel');

// ✅ BENAR — lewat Network class
final resp = await Network.getApi(Endpoint.bengkelUrl);
```

**ARCH-2 — Response selalu di-wrap dalam Resp**
```dart
// ❌ HARAM — return raw Map atau dynamic
Future<Map<String, dynamic>> getData() async {
  return await Network.getApi(url);
}

// ✅ BENAR — selalu wrap dalam Resp
Future<Resp> getData() async {
  final resp = await Network.getApi(url);
  return Resp.fromJson(resp);
}
```

**ARCH-3 — Endpoint selalu dari Endpoint class**
```dart
// ❌ HARAM — hardcode URL di ViewModel
final resp = await Network.getApi('/api/bengkel/list?keyword=$keyword');

// ✅ BENAR — dari Endpoint class
final resp = await Network.getApi('${Endpoint.listBengkelUrl}?keyword=$keyword');
```

**ARCH-4 — ViewModel tidak akses UI atau Navigator**
```dart
// ❌ HARAM — ViewModel tidak boleh tahu tentang UI
class BengkelViewmodel {
  Future<void> listBengkel() async {
    final resp = await Network.getApi(Endpoint.listBengkelUrl);
    Navigator.push(context, ...); // ← ViewModel tidak boleh navigasi
  }
}

// ✅ BENAR — ViewModel return data, View yang navigasi
class BengkelViewmodel {
  Future<Resp> listBengkel() async {
    final resp = await Network.getApi(Endpoint.listBengkelUrl);
    return Resp.fromJson(resp);
  }
}
// Di View: if (resp.data != null) Navigator.push(...)
```

---

### Security Invariants (SEC) — Detail di 03_SECURITY.md

**SEC-1 — Token selalu dari FlutterSecureStorage via Session class**
```dart
// ❌ HARAM
final prefs = await SharedPreferences.getInstance();
final token = prefs.getString('token');

// ✅ BENAR
final token = await Session().getUserToken();
```

**SEC-2 — API key dan base URL dari .env**
```dart
// ❌ HARAM
const apiKey = 'AIzaSyBxxxxxxxxxxxxxxx';

// ✅ BENAR
final apiKey = dotenv.env['GEMINI_API_KEY']!;
```

**SEC-3 — Jangan print token atau data sensitif**
```dart
// ❌ HARAM
debugPrint('Token: $token');
debugPrint('Response: ${resp.toJson()}');

// ✅ BENAR
debugPrint('Auth token present: ${token != null}');
debugPrint('Response code: ${resp.code}');
```

---

### Flutter Invariants (FLUTTER)

**FLUTTER-1 — mounted check wajib setelah setiap await**
```dart
// ❌ CRASH jika user navigasi balik sebelum response
final resp = await viewmodel.getData();
setState(() => _data = resp.data); // crash jika widget sudah dispose

// ✅ BENAR
final resp = await viewmodel.getData();
if (!mounted) return; // ← WAJIB
setState(() => _data = resp.data);
```

**FLUTTER-2 — ListView.builder untuk list dinamis**
```dart
// ❌ HARAM untuk list dinamis
Column(children: items.map((e) => ItemCard(item: e)).toList())
ListView(children: items.map((e) => ItemCard(item: e)).toList())

// ✅ BENAR
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemCard(item: items[index]),
)
```

**FLUTTER-3 — Dispose semua controller dan subscription**
```dart
// ❌ Memory leak jika tidak di-dispose
class _MyPageState extends State<MyPage> {
  final _controller = TextEditingController();
  final _scrollController = ScrollController();
  // lupa dispose

  // ✅ BENAR
  @override
  void dispose() {
    _controller.dispose();
    _scrollController.dispose();
    super.dispose();
  }
}
```

**FLUTTER-4 — Future di-assign di initState, bukan di build()**
```dart
// ❌ Buat Future baru setiap rebuild → multiple request
Widget build(BuildContext context) {
  return FutureBuilder(
    future: viewmodel.getData(), // ← dibuat ulang setiap build()!
    builder: ...
  );
}

// ✅ Assign sekali di initState
late Future<Resp> _dataFuture;

@override
void initState() {
  super.initState();
  _dataFuture = viewmodel.getData(); // ← sekali saja
}

Widget build(BuildContext context) {
  return FutureBuilder(
    future: _dataFuture, // ← pakai variable
    builder: ...
  );
}
```

---

### Dart Invariants (DART)

**DART-1 — fromJson selalu pakai ?? fallback**
```dart
// ❌ Crash jika API return null untuk field ini
factory UserModel.fromJson(Map<String, dynamic> json) {
  return UserModel(
    id: json['id'],          // crash jika null
    name: json['name'],      // crash jika null
  );
}

// ✅ Aman untuk semua kasus
factory UserModel.fromJson(Map<String, dynamic> json) {
  return UserModel(
    id: json['id'] ?? 0,
    name: json['name'] ?? '',
  );
}
```

**DART-2 — Type-safe casting, jangan percaya dynamic**
```dart
// ❌ Crash jika API return bukan List
final list = resp.data as List<dynamic>; // crash jika data adalah Map atau null

// ✅ Aman
final rawData = resp.data;
if (rawData is! List) {
  setState(() => _errorMessage = 'Format data tidak valid');
  return;
}
final list = rawData as List<dynamic>;
```

**DART-3 — Gunakan debugPrint, bukan print()**
```dart
// ❌ print() tidak direkomendasikan (muncul di release juga)
print('debug info: $data');

// ✅ debugPrint() — otomatis hilang di release mode
debugPrint('debug info: $data');

// ✅ Logger package untuk structured logging
import 'package:logger/logger.dart';
final logger = Logger();
logger.d('Debug: $data');
logger.e('Error: $e');
```

---

### Performance Invariants (PERF) — Detail di 02_PERFORMANCE.md

**PERF-1 — File view tidak lebih dari 300 baris — pecah ke sub-widget**
```
File > 300 baris? → Identifikasi bagian yang bisa jadi StatelessWidget terpisah
```

**PERF-2 — Network image wajib pakai cached_network_image**
```dart
// ❌ Download ulang setiap rebuild
Image.network(url)

// ✅ Cache di disk
CachedNetworkImage(imageUrl: url)
```

**PERF-3 — const untuk widget statis**
```dart
// ❌ Rebuild padahal tidak perlu
Text('Bengkelin')
SizedBox(height: 16)

// ✅ Skip rebuild
const Text('Bengkelin')
const SizedBox(height: 16)
```

---

## Self-Correction Protocol

Kalau AI mendeteksi ada yang salah di kode yang sudah di-generate:

```
⚠️ Self-Correction

Saya mendeteksi masalah di kode yang baru saja saya generate:
File: lib/views/product_page.dart

Masalah: Saya membuat Future langsung di build() method, ini akan trigger
multiple API call setiap widget rebuild — melanggar invariant FLUTTER-4.

Koreksi yang diperlukan:
  Pindahkan ke initState sebagai variable:

  Sebelum (SALAH):
    FutureBuilder(future: _viewmodel.products())  // ← di build()

  Sesudah (BENAR):
    // Di state class:
    late Future<Resp> _productFuture;

    @override
    void initState() {
      super.initState();
      _productFuture = _viewmodel.products(); // ← di initState
    }

    // Di build():
    FutureBuilder(future: _productFuture) // ← pakai variable

Apakah perlu saya update kode tersebut?
```

---

## Checklist Akhir Sebelum Deliver Kode

```
Struktur & File
  □ File ada di layer/folder yang benar sesuai World Model
  □ Tidak ada ghost import — semua file yang diimport exist atau eksplisit BARU
  □ Nama file konsisten dengan konvensi project (snake_case untuk Dart)
  □ Import path benar (package: vs relative)

Dart & Flutter
  □ Tidak ada dynamic yang tidak perlu
  □ fromJson pakai ?? fallback di setiap field
  □ mounted check setelah setiap await yang diikuti setState
  □ Semua Controller dan Subscription di-dispose di dispose()
  □ Future di-assign di initState, bukan di build()
  □ List dinamis pakai ListView.builder, bukan ListView(children:)

Architecture
  □ Network call lewat Network class, bukan Dio langsung
  □ Response di-wrap dalam Resp.fromJson()
  □ Endpoint dari Endpoint class, tidak hardcode
  □ ViewModel tidak akses Navigator atau BuildContext

Security
  □ Token dari Session().getUserToken(), bukan SharedPreferences
  □ API key dari dotenv, tidak hardcode
  □ Data sensitif tidak di-print
  □ Validasi input sebelum API call

Performance
  □ Widget statis pakai const
  □ Network image pakai CachedNetworkImage
  □ File tidak lebih dari 300 baris (jika lebih, pecah ke widget)
```

---

## Cara Pakai File Ini

**Session baru — selalu mulai dengan:**

```
1. Kasih file ini (06_AI_PROTOCOL.md)
2. Kasih pubspec.yaml + hasil `find lib -name "*.dart" | sort`
3. Kasih file konteks tambahan sesuai task:
   - Fitur baru      → 01_ARCHITECTURE.md (World Model project spesifik)
   - Ada auth/token  → 03_SECURITY.md
   - Ada list/image  → 02_PERFORMANCE.md
   - Lanjut project  → zip folder lib/ atau file-file yang relevan
4. Baru describe task-nya secara spesifik

Contoh prompt yang baik:
"Saya sudah kasih pubspec.yaml dan struktur lib/. Sekarang tolong buatkan
fitur notifikasi: model, viewmodel, dan halaman list notifikasi.
Ikuti pattern MVVM yang sudah ada di project ini."

Contoh prompt yang buruk:
"Buatin fitur notifikasi dong"
← AI tidak tahu project kamu pakai apa, hasilnya pasti tidak konsisten
```

**Jangan langsung bilang "buatin fitur X" tanpa context di atas** — itu yang bikin AI generate kode dengan state management yang berbeda, import package yang tidak ada, atau pola yang tidak konsisten dengan project existing.
