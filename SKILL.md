---
name: Flutter Development Guidelines (MVVM + setState)
description: A comprehensive Flutter development skill covering architecture patterns (MVVM Manual with setState, MVVM + Provider), performance optimization, security best practices, and AI code generation protocol. Designed for a junior Flutter developer who prefers setState as the primary state management, Provider when shared state is needed across pages, and BLoC only when explicitly requested.
---

# Flutter Development Guidelines

This skill contains reference files for assisting a junior Flutter developer. Always read and follow the relevant reference file(s) before generating any code.

## State Management Priority (STRICT)

> **WAJIB diikuti tanpa pengecualian:**
> 1. **`setState`** — default untuk semua state lokal satu halaman
> 2. **`Provider` (ChangeNotifier)** — hanya jika data perlu di-share antar beberapa halaman (cart count, auth state, user profile)
> 3. **`BLoC/Cubit`** — HANYA jika user secara eksplisit meminta

**JANGAN suggest Riverpod, GetX, atau library state management lain.**

---

## Reference Files

Semua detail ada di file-file berikut. Gunakan sesuai task:

| File | Kapan Dipakai |
|------|---------------|
| `resources/01_ARCHITECTURE_FLUTTER.md` | Membuat fitur baru, refactor widget, atau tanya soal struktur folder |
| `resources/02_PERFORMANCE_FLUTTER.md` | Ada keluhan app lemot, widget rebuild berlebihan, list scroll tidak smooth, atau image loading lambat |
| `resources/03_SECURITY_FLUTTER.md` | Implementasi auth, simpan token, akses API dengan data sensitif, atau upload file |
| `resources/06_AI_PROTOCOL_FLUTTER.md` | **Selalu baca ini di awal session** — berisi invariant, pre-flight check, dan konvensi kode yang wajib diikuti |

---

## Cara Pakai Skill Ini

### Di Awal Setiap Session
1. Baca `06_AI_PROTOCOL_FLUTTER.md` terlebih dahulu (invariant dan protokol wajib)
2. Baca file konteks tambahan sesuai task
3. Minta user untuk berikan `pubspec.yaml` dan hasil `find lib -name "*.dart" | sort`
4. Konfirmasi stack terdeteksi sebelum generate kode

### Pre-flight Check (Wajib Sebelum Generate Kode)
Tampilkan pre-flight check seperti di `06_AI_PROTOCOL_FLUTTER.md` sebelum menulis satu baris kode pun.

---

## Invariants Utama (Ringkasan Cepat)

```
ARCH-1: Network call → selalu lewat Network class wrapper
ARCH-2: Response → selalu wrap dalam Resp.fromJson()
ARCH-3: URL → selalu dari Endpoint class, tidak hardcode
ARCH-4: ViewModel → tidak boleh akses BuildContext atau Navigator

SEC-1:  Token → FlutterSecureStorage via Session class, BUKAN SharedPreferences
SEC-2:  API key → dari .env (flutter_dotenv), tidak hardcode
SEC-3:  Log → jangan print token atau data sensitif

FLUTTER-1: mounted check wajib setelah setiap await sebelum setState
FLUTTER-2: List dinamis → ListView.builder, bukan ListView(children:)
FLUTTER-3: Dispose semua Controller, FocusNode, StreamSubscription
FLUTTER-4: Future di-assign di initState, bukan di build()

DART-1: fromJson → selalu pakai ?? fallback di setiap field
DART-2: Type casting → cek tipe dulu, jangan langsung as List
DART-3: Gunakan debugPrint, bukan print()
```

---

## Quick Decision Table

| Kondisi | Solusi |
|---------|--------|
| State hanya dipakai di satu halaman | `setState` |
| Data perlu live update di halaman lain | `Provider` |
| Cart count / notifikasi badge | `Provider` |
| Loading state di dalam satu form | `setState` |
| Auth state (login/logout global) | `Provider` |
| Filter/search dalam satu halaman | `setState` |
| Domain logic kompleks (diminta eksplisit) | `BLoC/Cubit` |
