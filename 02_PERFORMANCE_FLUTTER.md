# 02 — PERFORMANCE (Flutter)
> **Kasih file ini ke AI saat:** ada keluhan app lemot, widget rebuild berlebihan, list scroll tidak smooth, atau image loading lambat.

---

## Mental Model Performa Flutter

Performa di Flutter bukan soal "tambah `const` dimana-mana" — tapi soal **jangan rebuild widget yang tidak perlu, jangan block UI thread, dan kirim sesedikit mungkin ke render pipeline.**

Urutan prioritas:
1. Jangan rebuild widget yang tidak berubah (isolasi state, `const`, widget kecil)
2. Jangan block main thread (semua I/O dan komputasi berat di isolate / async)
3. Jangan load resource yang belum dibutuhkan (lazy load, image caching)
4. Jangan render list panjang sekaligus (ListView.builder, pagination)

---

## Widget Tree & Rebuild

### Prinsip Utama: Isolasi State Sedekat Mungkin ke Sumbernya

```dart
// ❌ BURUK — setState di level tinggi, semua child rebuild
class HomePage extends StatefulWidget {
  const HomePage({super.key});
  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  bool _isLoading = true;
  int _cartCount = 0; // ← state ini harusnya di widget cart badge saja

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // Setiap _cartCount berubah → SELURUH HomePage rebuild
      appBar: AppBar(
        actions: [CartBadge(count: _cartCount)],
      ),
      body: _isLoading ? const LoadingWidget() : const BengkelList(),
    );
  }
}

// ✅ BAIK — pisah widget yang punya state sendiri
class CartBadge extends StatefulWidget {
  const CartBadge({super.key});
  @override
  State<CartBadge> createState() => _CartBadgeState();
}

class _CartBadgeState extends State<CartBadge> {
  int _count = 0;

  @override
  void initState() {
    super.initState();
    _loadCount(); // ← state ini terisolasi, tidak affect HomePage
  }
  // ...
}
```

### `const` Constructor — Senjata Gratis

```dart
// ❌ Widget dibuat ulang setiap parent rebuild
Text('Hello World')
SizedBox(height: 16)
Icon(Icons.star)
Padding(padding: EdgeInsets.all(16), child: Text('Hello'))

// ✅ Flutter skip rebuild karena referensi identik
const Text('Hello World')
const SizedBox(height: 16)
const Icon(Icons.star)
const Padding(padding: EdgeInsets.all(16), child: Text('Hello'))

// ✅ Widget builder yang selalu return konstanta
class _HeaderWidget extends StatelessWidget {
  const _HeaderWidget(); // ← const constructor
  
  @override
  Widget build(BuildContext context) {
    return const Column(
      children: [
        Icon(Icons.garage, size: 48),
        SizedBox(height: 8),
        Text('Bengkelin', style: TextStyle(fontSize: 24)),
      ],
    );
  }
}
```

### Pecah Widget Besar Jadi Kecil

```dart
// ❌ BURUK — satu file 500+ baris, semua dalam satu build()
@override
Widget build(BuildContext context) {
  return Column(
    children: [
      // 50 baris header
      // 80 baris search bar
      // 100 baris filter chips
      // 200 baris list bengkel
      // dst...
    ],
  );
}

// ✅ BAIK — pecah jadi widget terpisah yang bisa di-const
@override
Widget build(BuildContext context) {
  return Column(
    children: [
      const HomeHeader(),        // file: widget/home_header.dart
      const SearchBar(),         // file: widget/search_bar.dart
      const FilterChips(),       // file: widget/filter_chips.dart
      BengkelList(data: _data),  // non-const karena dapat data dinamis
    ],
  );
}
```

---

## ListView & Scroll Performance

```dart
// ❌ HARAM untuk list panjang — render semua item sekaligus
ListView(
  children: bengkelList.map((b) => BengkelCard(bengkel: b)).toList(),
)

// ❌ HARAM — Column di dalam SingleChildScrollView untuk data dinamis
SingleChildScrollView(
  child: Column(
    children: productList.map((p) => ProductCard(product: p)).toList(),
  ),
)

// ✅ WAJIB untuk list dinamis — lazy render
ListView.builder(
  itemCount: bengkelList.length,
  itemBuilder: (context, index) => BengkelCard(bengkel: bengkelList[index]),
)

// ✅ Untuk list dengan header/footer
ListView.builder(
  itemCount: bengkelList.length + 2, // +header +footer
  itemBuilder: (context, index) {
    if (index == 0) return const SearchSection();
    if (index == bengkelList.length + 1) return const LoadMoreButton();
    return BengkelCard(bengkel: bengkelList[index - 1]);
  },
)

// ✅ Untuk grid
GridView.builder(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    childAspectRatio: 0.75,
  ),
  itemCount: products.length,
  itemBuilder: (context, index) => ProductCard(product: products[index]),
)
```

---

## Image Performance

```dart
// ❌ Tanpa caching — download ulang setiap kali widget rebuild
Image.network('https://api.bengkelin.com/images/bengkel/1.jpg')

// ✅ Dengan caching — download sekali, simpan di disk
// Tambah: flutter pub add cached_network_image
import 'package:cached_network_image/cached_network_image.dart';

CachedNetworkImage(
  imageUrl: bengkel.image,
  placeholder: (context, url) => const BengkelImageSkeleton(),
  errorWidget: (context, url, error) => const Icon(Icons.broken_image),
  fit: BoxFit.cover,
  // Opsional: atur cache duration
  // cacheManager: CacheManager(Config('bengkelKey', stalePeriod: Duration(days: 7))),
)

// ✅ Untuk image yang sering dipakai (avatar, logo) — precache
@override
void didChangeDependencies() {
  super.didChangeDependencies();
  precacheImage(NetworkImage(user.avatarUrl), context);
}
```

---

## Async & Main Thread

### Mounted Check — Wajib Setelah Async

```dart
// ❌ CRASH jika user navigasi balik sebelum async selesai
Future<void> _loadData() async {
  final resp = await viewmodel.getData(); // await = bisa lama
  setState(() { _data = resp.data; }); // ← widget mungkin sudah dispose!
}

// ✅ Selalu cek mounted setelah setiap await
Future<void> _loadData() async {
  setState(() => _isLoading = true);
  
  try {
    final resp = await viewmodel.getData();
    if (!mounted) return; // ← EXIT jika widget sudah tidak di tree
    
    setState(() {
      _data = resp.data;
      _isLoading = false;
    });
  } catch (e) {
    if (!mounted) return; // ← EXIT di catch juga
    setState(() {
      _errorMessage = e.toString();
      _isLoading = false;
    });
  }
}
```

### Operasi Berat di Isolate / compute()

```dart
// ❌ Parsing JSON besar di main thread → UI freeze
Future<void> _loadProducts() async {
  final resp = await Network.getApi(url);
  // Parsing 1000+ item di main thread = jank
  final products = (resp['data'] as List)
      .map((e) => ProductModel.fromJson(e))
      .toList();
  setState(() => _products = products);
}

// ✅ Parsing berat di background isolate
import 'package:flutter/foundation.dart';

List<ProductModel> _parseProducts(List<dynamic> rawData) {
  return rawData.map((e) => ProductModel.fromJson(e)).toList();
}

Future<void> _loadProducts() async {
  final resp = await Network.getApi(url);
  if (!mounted) return;
  
  // compute() jalankan di background isolate, UI tetap smooth
  final products = await compute(_parseProducts, resp['data'] as List);
  if (!mounted) return;
  
  setState(() => _products = products);
}
```

---

## Pagination — Jangan Load Semua Sekaligus

```dart
class _ProductPageState extends State<ProductPage> {
  final _viewmodel = ProductViewmodel();
  final _scrollController = ScrollController();
  
  List<ProductModel> _products = [];
  int _currentPage = 1;
  bool _hasMore = true;
  bool _isLoadingMore = false;

  @override
  void initState() {
    super.initState();
    _loadInitial();
    _scrollController.addListener(_onScroll);
  }

  @override
  void dispose() {
    _scrollController.dispose(); // ✅ WAJIB dispose controller
    super.dispose();
  }

  void _onScroll() {
    if (_scrollController.position.pixels >=
        _scrollController.position.maxScrollExtent - 200) {
      _loadMore();
    }
  }

  Future<void> _loadMore() async {
    if (_isLoadingMore || !_hasMore) return;
    setState(() => _isLoadingMore = true);
    
    final resp = await _viewmodel.products(page: _currentPage + 1);
    if (!mounted) return;
    
    final newProducts = (resp.data['data'] as List)
        .map((e) => ProductModel.fromJson(e))
        .toList();
    
    setState(() {
      _products.addAll(newProducts);
      _currentPage++;
      _hasMore = newProducts.isNotEmpty;
      _isLoadingMore = false;
    });
  }

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      controller: _scrollController,
      itemCount: _products.length + (_isLoadingMore ? 1 : 0),
      itemBuilder: (context, index) {
        if (index == _products.length) {
          return const Center(child: CircularProgressIndicator());
        }
        return ProductCard(product: _products[index]);
      },
    );
  }
}
```

---

## TextEditingController & FocusNode — Selalu Dispose

```dart
class _FormPageState extends State<FormPage> {
  // Deklarasi
  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _nameFocus = FocusNode();

  @override
  void dispose() {
    // ✅ WAJIB dispose semua, atau ada memory leak
    _nameController.dispose();
    _emailController.dispose();
    _nameFocus.dispose();
    super.dispose();
  }
}
```

---

## FutureBuilder vs initState — Pilih Yang Tepat

```dart
// FutureBuilder: cocok untuk data yang tampil sekali dan tidak perlu refresh manual
Widget build(BuildContext context) {
  return FutureBuilder<Resp>(
    future: _viewmodel.getData(), // ⚠️ JANGAN buat Future baru di build()!
    // ↑ ini buat Future baru setiap rebuild → request berulang!
    builder: (context, snapshot) { ... },
  );
}

// ✅ Simpan Future di state variable
class _MyPageState extends State<MyPage> {
  late Future<Resp> _dataFuture;

  @override
  void initState() {
    super.initState();
    _dataFuture = _viewmodel.getData(); // ← assign sekali di initState
  }

  Widget build(BuildContext context) {
    return FutureBuilder<Resp>(
      future: _dataFuture, // ← pakai variable, bukan buat Future baru
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const LoadingWidget();
        }
        if (snapshot.hasError || !snapshot.hasData) {
          return ErrorWidget(message: 'Gagal memuat data');
        }
        // render data
      },
    );
  }
}

// initState + setState: lebih fleksibel, bisa refresh manual
class _MyPageState extends State<MyPage> {
  bool _isLoading = true;
  List<MyModel> _data = [];

  @override
  void initState() {
    super.initState();
    _loadData(); // ← panggil sekali
  }

  // bisa dipanggil lagi untuk refresh (pull to refresh, retry, dll)
  Future<void> _loadData() async { ... }

  Widget build(BuildContext context) {
    return RefreshIndicator(
      onRefresh: _loadData, // ← support pull to refresh
      child: _isLoading ? LoadingWidget() : DataList(data: _data),
    );
  }
}
```

---

## Checklist Performa

```
Widget Tree
  □ File view tidak lebih dari 300 baris — pecah ke sub-widget
  □ Widget statis menggunakan const constructor
  □ State diletakkan sedekat mungkin ke widget yang memakainya
  □ Tidak ada setState() di level parent yang trigger rebuild masif

List & Scroll
  □ Semua list dinamis pakai ListView.builder / GridView.builder
  □ Tidak ada ListView(children: list.map(...).toList()) untuk data besar
  □ Implementasi pagination untuk data lebih dari 20 item
  □ ScrollController di-dispose di dispose()

Image
  □ Semua network image pakai cached_network_image
  □ Image lokal pakai Image.asset dengan caching bawaan Flutter
  □ Tidak ada Image.network() langsung tanpa caching

Async
  □ Mounted check (if (!mounted) return) setelah setiap await
  □ Parsing data besar (>100 item) pakai compute() / isolate
  □ TextEditingController dan FocusNode di-dispose di dispose()
  □ StreamSubscription di-cancel di dispose()

FutureBuilder
  □ Future variable di-assign di initState, bukan di build()
  □ Semua ConnectionState di-handle (waiting, error, done)

Memory
  □ AnimationController di-dispose
  □ Timer.periodic di-cancel
  □ Tidak ada circular reference di model
```
