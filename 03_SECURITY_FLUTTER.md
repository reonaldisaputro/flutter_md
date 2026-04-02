# 03 — SECURITY (Flutter)
> **Kasih file ini ke AI saat:** implementasi auth, simpan token, akses API dengan data sensitif, payment, atau upload file.
> **Invariants di sini tidak bisa dikompromikan** — satu lubang security bisa bocorkan data user.

---

## Mental Model Security Flutter

Aturan paling fundamental: **jangan percaya apapun yang datang dari luar app — dan jangan simpan rahasia di tempat yang bisa dibaca orang.**

- `SharedPreferences` bisa dibaca di device yang di-root
- `String` hardcode di source code bisa di-reverse engineer dari APK
- Token yang tidak expired bisa dipakai selamanya jika dicuri
- Input user bisa berisi karakter berbahaya

Semua data sensitif harus terenkripsi. Semua validasi penting harus ada di server (backend), bukan hanya di Flutter.

---

## SEC-1 — Token Auth di FlutterSecureStorage, Bukan SharedPreferences

Ini kesalahan paling umum di project Flutter.

```dart
// ❌ BERBAHAYA — SharedPreferences tidak terenkripsi
// Bisa dibaca di device rooted atau via adb backup
final prefs = await SharedPreferences.getInstance();
prefs.setString('token', userToken);           // JANGAN
prefs.setString('user_id', userId.toString()); // JANGAN

// ❌ BERBAHAYA — simpan di variable static global
class AppState {
  static String? userToken; // JANGAN — hilang saat app restart pun
}

// ✅ AMAN — FlutterSecureStorage menggunakan Keychain (iOS) / Keystore (Android)
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class Session {
  static const _storage = FlutterSecureStorage(
    aOptions: AndroidOptions(
      encryptedSharedPreferences: true,
      keyCipherAlgorithm: KeyCipherAlgorithm.RSA_ECB_OAEPwithSHA_256andMGF1Padding,
      storageCipherAlgorithm: StorageCipherAlgorithm.AES_GCM_NoPadding,
    ),
    iOptions: IOSOptions(accessibility: KeychainAccessibility.first_unlock),
  );

  Future<void> setToken(String token) async {
    await _storage.write(key: 'user_token', value: token);
  }

  Future<String?> getToken() async {
    return await _storage.read(key: 'user_token');
  }

  Future<void> logout() async {
    await _storage.deleteAll(); // ← hapus SEMUA, bukan satu per satu
  }
}
```

---

## SEC-2 — API Key & Base URL dari .env, Bukan Hardcode

```dart
// ❌ HARAM — API key hardcode di source code
// Bisa di-decompile dari APK → key bocor ke publik
const String geminiApiKey = 'AIzaSyBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'; // JANGAN
const String baseUrl = 'https://api.bengkelin.com';                  // JANGAN

// ❌ HARAM — hardcode di build config
class Config {
  static const String apiKey = 'AIzaSyBxxxxxxxxxxxxxxx'; // JANGAN
}

// ✅ AMAN — dari .env via flutter_dotenv
import 'package:flutter_dotenv/flutter_dotenv.dart';

// Di main.dart:
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await dotenv.load(fileName: '.env');
  runApp(const MyApp());
}

// Akses di mana saja:
final baseUrl = dotenv.env['BASEURL_STAGING_CLIENT']!;
final geminiKey = dotenv.env['GEMINI_API_KEY']!;

// ✅ File .env WAJIB ada di .gitignore
// .gitignore:
// .env
// .env.*
// !.env.example  ← boleh commit template tanpa value
```

### Contoh .env.example yang Aman untuk di-Commit

```bash
# .env.example — template tanpa nilai asli
BASEURL_STAGING_CLIENT=https://your-api-url-here
BASEURL_PRODUCTION=https://your-prod-url-here
GEMINI_API_KEY=your-gemini-api-key-here
```

---

## SEC-3 — Validasi Input Sebelum Kirim ke API

Flutter hanya second line of defense — server WAJIB validasi juga. Tapi validasi di client tetap penting untuk UX dan mencegah request tidak perlu.

```dart
// ❌ Kirim langsung tanpa validasi
Future<void> _submitLogin() async {
  final resp = await AuthViewmodel().login(
    email: _emailController.text,    // bisa kosong, bisa format salah
    password: _passwordController.text,
  );
}

// ✅ Validasi sebelum API call
Future<void> _submitLogin() async {
  final email = _emailController.text.trim();
  final password = _passwordController.text;

  // Validasi di client
  if (email.isEmpty) {
    _showError('Email tidak boleh kosong');
    return;
  }

  if (!RegExp(r'^[^@]+@[^@]+\.[^@]+').hasMatch(email)) {
    _showError('Format email tidak valid');
    return;
  }

  if (password.length < 8) {
    _showError('Password minimal 8 karakter');
    return;
  }

  // Baru panggil API
  final resp = await AuthViewmodel().login(email: email, password: password);
}

// ✅ Gunakan Form + validator untuk UX yang lebih baik
TextFormField(
  controller: _emailController,
  validator: (value) {
    if (value == null || value.trim().isEmpty) return 'Email wajib diisi';
    if (!value.contains('@')) return 'Format email tidak valid';
    return null; // null = valid
  },
  keyboardType: TextInputType.emailAddress,
  textInputAction: TextInputAction.next,
)
```

---

## SEC-4 — Jangan Expose Token di Log / Debug Print

```dart
// ❌ BERBAHAYA — token muncul di log, bisa ter-capture di crash reporting tools
debugPrint('Token: $token');
print('Headers: $headers'); // header berisi Bearer token
logger.d('Response: ${resp.toJson()}'); // resp mungkin ada token di dalamnya

// ✅ Redact data sensitif sebelum log
debugPrint('Token: ${token?.substring(0, 10)}...'); // cukup awal saja
debugPrint('Auth header present: ${headers.containsKey('Authorization')}');
debugPrint('Response code: ${resp.code}'); // log code-nya, bukan full response

// ✅ Di production, disable semua debug log
// Di main.dart:
void main() async {
  if (kReleaseMode) {
    debugPrint = (message, {wrapWidth}) {}; // disable debugPrint di release
  }
  // ...
}
```

---

## SEC-5 — Handle 401 dengan Proper Logout

Ketika token expired atau invalid, user HARUS di-redirect ke login dan semua data lokal HARUS dihapus.

```dart
// Di Network layer — deteksi 401 dan trigger logout
static Future<dynamic> getApiWithHeaders(String url, Map<String, dynamic> headers) async {
  try {
    // ...
  } on DioException catch (e) {
    if (e.response?.statusCode == 401) {
      // ✅ Clear semua stored data
      await Session().logout();
      
      // ✅ Navigate ke login — hilangkan semua route history
      navigatorKey.currentState?.pushNamedAndRemoveUntil(
        '/login',
        (route) => false,
      );
    }
    return e.response?.data ?? {'error': e.message};
  }
}

// Session.logout() WAJIB hapus semua field — jangan partial
Future<void> logout() async {
  await _storage.delete(key: 'user_id');
  await _storage.delete(key: 'user_token');
  await _storage.delete(key: 'user_refresh_token');
  await _storage.delete(key: 'user_type');
  await _storage.delete(key: 'user_fullname');
  await _storage.delete(key: 'user_email');
  await _storage.delete(key: 'user_avatar');
  // ← jangan skip field manapun
}
```

---

## SEC-6 — File Upload — Validasi Tipe & Ukuran

```dart
// ❌ Upload tanpa validasi — user bisa upload file executable, video 4GB, dll
Future<void> _pickAndUpload() async {
  final result = await FilePicker.platform.pickFiles();
  if (result != null) {
    _uploadFile(result.files.first); // langsung upload tanpa cek
  }
}

// ✅ Validasi tipe file dan ukuran sebelum upload
Future<void> _pickAndUpload() async {
  final result = await FilePicker.platform.pickFiles(
    type: FileType.custom,
    allowedExtensions: ['jpg', 'jpeg', 'png', 'webp'], // whitelist ekstensi
  );

  if (result == null || result.files.isEmpty) return;

  final file = result.files.first;

  // Cek ukuran (max 5MB)
  const maxSizeBytes = 5 * 1024 * 1024;
  if ((file.size) > maxSizeBytes) {
    _showError('Ukuran file maksimal 5MB');
    return;
  }

  // Cek tipe file dari magic bytes, bukan hanya ekstensi
  final allowedMimeTypes = ['image/jpeg', 'image/png', 'image/webp'];
  // Gunakan mime package untuk deteksi dari bytes jika diperlukan

  _uploadFile(file);
}
```

---

## SEC-7 — WebView — Validasi URL Payment Gateway

```dart
// ❌ BERBAHAYA — buka URL apapun di WebView tanpa validasi
class PaymentWebviewPage extends StatelessWidget {
  final String paymentUrl;
  // user bisa manipulasi paymentUrl dari luar

  Widget build(BuildContext context) {
    return WebViewWidget(controller: _controller..loadRequest(Uri.parse(paymentUrl)));
  }
}

// ✅ Validasi URL sebelum load — pastikan dari domain yang diizinkan
class PaymentWebviewPage extends StatefulWidget {
  final String paymentUrl;

  @override
  State<PaymentWebviewPage> createState() => _PaymentWebviewPageState();
}

class _PaymentWebviewPageState extends State<PaymentWebviewPage> {
  static const _allowedDomains = [
    'midtrans.com',
    'sandbox.midtrans.com',
    'app.midtrans.com',
    // tambahkan domain payment gateway yang valid
  ];

  bool _isUrlValid(String url) {
    try {
      final uri = Uri.parse(url);
      return uri.scheme == 'https' &&
          _allowedDomains.any((domain) => uri.host.endsWith(domain));
    } catch (_) {
      return false;
    }
  }

  @override
  Widget build(BuildContext context) {
    if (!_isUrlValid(widget.paymentUrl)) {
      return const Scaffold(
        body: Center(child: Text('URL pembayaran tidak valid')),
      );
    }
    // lanjut load WebView
  }
}
```

---

## SEC-8 — Jangan Simpan Data Sensitif di SharedPreferences

```dart
// ❌ SharedPreferences untuk data sensitif
SharedPreferences prefs = await SharedPreferences.getInstance();
prefs.setString('user_token', token);     // JANGAN
prefs.setString('pin', userPin);          // JANGAN SEKALI-KALI
prefs.setString('card_number', cardNum);  // JANGAN SEKALI-KALI

// ✅ Panduan pemilihan storage
// FlutterSecureStorage  → token, refresh token, PIN, data sensitif apapun
// SharedPreferences     → preferensi UI (dark mode, language), data non-sensitif
// Hive/Isar/SQLite      → data besar non-sensitif (cache data, draft, history)

// Contoh yang benar:
final session = Session(); // wrapper FlutterSecureStorage
await session.setUserToken(token);   // ✅ sensitif → secure storage
await session.setUserId(userId);     // ✅ sensitif → secure storage

final prefs = await SharedPreferences.getInstance();
await prefs.setBool('isDarkMode', true);  // ✅ non-sensitif → shared prefs
await prefs.setString('language', 'id'); // ✅ non-sensitif → shared prefs
```

---

## Checklist Security (Wajib Sebelum Release)

```
Token & Auth
  □ Token disimpan di FlutterSecureStorage, BUKAN SharedPreferences
  □ Logout hapus SEMUA key di secure storage (bukan hanya token)
  □ 401 response trigger logout otomatis + redirect ke login
  □ Tidak ada token yang di-print di log production

API Keys & Secrets
  □ Semua API key dan base URL dari .env
  □ .env ada di .gitignore
  □ Ada .env.example tanpa nilai asli untuk dokumentasi
  □ Tidak ada string API key hardcode di source code

Input & Upload
  □ Semua form divalidasi sebelum API call
  □ File upload dicek tipe (whitelist ekstensi) dan ukuran
  □ Input yang akan dikirim di-trim() terlebih dulu

WebView & Deep Link
  □ URL yang dibuka di WebView divalidasi domain-nya
  □ URL payment hanya dari domain payment gateway yang diizinkan

Logging
  □ Token tidak pernah di-print di debugPrint/print/logger
  □ Response body yang mungkin berisi data sensitif tidak di-log lengkap
  □ debugPrint di-disable di kReleaseMode

General
  □ Tidak ada logika keamanan yang hanya di UI (selalu ada validasi di server juga)
  □ Error message ke user tidak mengekspos detail teknis/stack trace
  □ Semua data yang diterima dari API dicek null-safety sebelum dipakai
```
