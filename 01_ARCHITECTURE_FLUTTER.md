# 01 — ARCHITECTURE (Flutter)
> **Kasih file ini ke AI saat:** membuat fitur baru, refactor widget, atau tanya soal struktur folder.
> **Jangan kasih file ini sendirian** — selalu gabung dengan `06_AI_PROTOCOL.md` di awal session.

---

## Prinsip Utama

**Separation of Concerns** — setiap file punya satu alasan untuk berubah. Kalau `bengkel_card.dart` berubah karena endpoint API berubah (bukan karena desain berubah), berarti ada yang salah secara arsitektur.

**Unidirectional Data Flow** — data hanya mengalir satu arah: dari sumber data ke UI. Jangan shortcut layer. Widget tidak boleh langsung panggil HTTP.

**Blast Radius Awareness** — sebelum ubah file, pikir dulu: *"kalau file ini berubah, berapa file lain yang kena?"* File dengan blast radius tinggi (model, network client, session) harus diubah dengan sangat hati-hati.

---

## Pilih Arsitektur Sesuai Skala

Jangan over-engineer. Pilih satu, konsisten.

| Skala | Pattern | Kapan |
|---|---|---|
| Solo / Skripsi | **MVVM Manual (setState)** | 1 dev, < 10 halaman, deadline mepet |
| Tim Kecil / Portofolio | **MVVM + Provider** | 2-5 dev, data perlu di-share antar halaman |
| Production / Startup | **MVVM + Riverpod** | > 5 dev, perlu testability, long-term |
| Enterprise | **Clean Architecture + BLoC** | Tim besar, domain kompleks, perlu isolation penuh |

> **Aturan emas**: Jangan campur pattern dalam satu project tanpa alasan yang jelas. Kalau pakai `setState`, pakai setState konsisten. Kalau pakai Provider, semua pakai Provider.

---

## A. MVVM Manual (setState) — Pattern Paling Simpel

### Struktur Folder

```
lib/
├── main.dart                    # Entry point — inisialisasi app
│
├── config/
│   ├── app_color.dart           # Design system: warna + TextStyle
│   ├── endpoint.dart            # Registry semua URL API (centralized)
│   ├── network.dart             # HTTP client wrapper (Dio/http)
│   ├── pref.dart                # Session/storage helper (FlutterSecureStorage)
│   └── model/
│       └── resp.dart            # Standard API response wrapper
│
├── model/                       # Data contracts — fromJson/toJson only
│   ├── user_model.dart
│   ├── product_model.dart
│   └── ...
│
├── viewmodel/                   # API callers — Future returning, zero UI
│   ├── auth_viewmodel.dart
│   ├── product_viewmodel.dart
│   └── ...
│
├── views/                       # UI pages — StatefulWidget, setState only
│   ├── splash_screen.dart
│   ├── login_page.dart
│   ├── home_page.dart
│   └── ...
│
└── widget/                      # Reusable widgets — StatelessWidget + const
    ├── product_card.dart
    ├── loading_widget.dart
    └── ...
```

### Aturan Per Layer

#### `config/endpoint.dart` — URL Registry
```dart
// ✅ BENAR — semua URL terdaftar di sini, tidak ada yang tersebar
class Endpoint {
  static const String products    = '/api/products';
  static const String productById = '/api/products'; // pakai: '$productById/$id'
  static const String cart        = '/api/cart';
  static const String cartAdd     = '/api/cart/add';
}

// ❌ HARAM — hardcode URL di ViewModel atau View
final resp = await Network.getApi('/api/products'); // JANGAN
```

#### `config/network.dart` — HTTP Wrapper
```dart
// ✅ BENAR — semua network call lewat sini
class Network {
  static Future<dynamic> getApi(String url) async { ... }
  static Future<dynamic> postApiWithHeaders(String url, dynamic body, Map headers) async { ... }
  static Future<dynamic> putApiWithHeaders(String url, dynamic body, Map headers) async { ... }
  static Future<dynamic> deleteApiWithHeaders(String url, Map headers) async { ... }
}

// ❌ HARAM — instantiate Dio langsung di ViewModel atau View
final dio = Dio();
final response = await dio.get('$baseUrl/api/products'); // JANGAN
```

#### `config/model/resp.dart` — Response Wrapper
```dart
// ✅ BENAR — semua response di-wrap di sini
class Resp {
  final int? code;
  final dynamic data;
  final dynamic message;
  final dynamic error;

  factory Resp.fromJson(Map<String, dynamic> json) { ... }
}

// ❌ HARAM — return raw Map dari ViewModel
Future<Map<String, dynamic>> getProducts() async { // JANGAN
  return await Network.getApi(Endpoint.products);
}
```

#### `model/` — Data Layer
```dart
// ✅ BENAR — hanya data properties + parsing
class ProductModel {
  final int id;
  final String name;
  final int price;

  factory ProductModel.fromJson(Map<String, dynamic> json) {
    return ProductModel(
      id:    json['id']    ?? 0,   // ← WAJIB ada fallback
      name:  json['name']  ?? '',  // ← WAJIB ada fallback
      price: json['price'] ?? 0,   // ← WAJIB ada fallback
    );
  }

  Map<String, dynamic> toJson() => {'id': id, 'name': name, 'price': price};
}

// ❌ HARAM — ada logic bisnis atau network call di model
class ProductModel {
  Future<void> addToCart() async {  // JANGAN — ini urusan ViewModel
    await Network.postApi(Endpoint.cartAdd, {'product_id': id});
  }
}
```

#### `viewmodel/` — Business Logic Layer
```dart
// ✅ BENAR — pure Dart class, hanya call Network dan return Resp
class ProductViewmodel {
  Future<Resp> products({int page = 1, String? keyword}) async {
    String url = '${Endpoint.products}?page=$page';
    if (keyword != null && keyword.isNotEmpty) url += '&keyword=$keyword';

    final resp = await Network.getApi(url);
    return Resp.fromJson(resp);
  }

  Future<Resp> addToCart({required int productId, required int bengkelId}) async {
    final token = await Session().getUserToken();
    if (token == null) return Resp(code: 401, error: 'Unauthorized');

    final headers = {HttpHeaders.authorizationHeader: 'Bearer $token'};
    final body = {'product_id': productId, 'quantity': 1, 'bengkel_id': bengkelId};

    final resp = await Network.postApiWithHeaders(Endpoint.cartAdd, body, headers);
    return Resp.fromJson(resp);
  }
}

// ❌ HARAM — ViewModel akses UI
class ProductViewmodel {
  Future<void> addToCart(BuildContext context, int productId) async { // JANGAN
    final resp = await Network.postApi(Endpoint.cartAdd, {'product_id': productId});
    Navigator.push(context, ...);   // JANGAN — ViewModel tidak boleh navigasi
    showDialog(context: context, ...); // JANGAN
  }
}
```

#### `views/` — UI Layer
```dart
// ✅ BENAR — hanya UI + setState, ViewModel dipanggil dari sini
class _ProductPageState extends State<ProductPage> {
  final _viewmodel = ProductViewmodel();
  bool _isLoading = true;
  List<ProductModel> _products = [];
  String? _error;

  @override
  void initState() {
    super.initState();
    _loadProducts(); // ← load data saat init
  }

  Future<void> _loadProducts() async {
    setState(() => _isLoading = true);
    try {
      final resp = await _viewmodel.products();
      if (!mounted) return; // ← WAJIB setelah await
      if (resp.data != null) {
        setState(() {
          _products = (resp.data as List)
              .map((e) => ProductModel.fromJson(e))
              .toList();
        });
      } else {
        setState(() => _error = resp.message?.toString());
      }
    } catch (e) {
      if (!mounted) return;
      setState(() => _error = 'Terjadi kesalahan');
    } finally {
      if (mounted) setState(() => _isLoading = false);
    }
  }
}

// ❌ HARAM — View langsung panggil Network
class _ProductPageState extends State<ProductPage> {
  Future<void> _loadProducts() async {
    final dio = Dio(); // JANGAN
    final resp = await dio.get('$baseUrl/api/products'); // JANGAN
  }
}
```

#### `widget/` — Reusable Widgets
```dart
// ✅ BENAR — StatelessWidget, const, tidak tahu sumber data
class ProductCard extends StatelessWidget {
  final ProductModel product;
  final VoidCallback onTap;
  final VoidCallback onAddToCart;

  const ProductCard({
    super.key,
    required this.product,
    required this.onTap,
    required this.onAddToCart,
  });

  @override
  Widget build(BuildContext context) {
    return Card( ... );
  }
}

// ❌ HARAM — widget reusable punya logic fetch sendiri
class ProductCard extends StatefulWidget {
  final int productId;
  // Widget fetch datanya sendiri → tidak reusable, susah di-test
  Future<void> _loadDetail() async {
    final resp = await ProductViewmodel().detailProduct(id: productId); // JANGAN
  }
}
```

### Aliran Data (Urutan Tidak Boleh Dibalik)

```
[REST API / Backend]
       ↓
[config/endpoint.dart]    ← 1. Daftarkan URL dulu
       ↓
[config/network.dart]     ← 2. HTTP call lewat wrapper
       ↓
[model/]                  ← 3. Parse response ke typed object
       ↓
[viewmodel/]              ← 4. Orchestrate: call network, return Resp
       ↓
[views/]                  ← 5. setState → trigger rebuild
       ↓
[widget/]                 ← 6. Render dari props, emit via callback
```

---

## B. MVVM + Provider — Pattern untuk Shared State

Gunakan ini ketika data perlu diakses atau di-update dari **lebih dari satu halaman** (cart badge, user profile, auth state).

### Tambahan Struktur Folder

```
lib/
├── ...                          # sama seperti MVVM Manual
│
└── providers/                   # GLOBAL STATE — ChangeNotifier classes
    ├── auth_provider.dart       # login state, user data
    ├── cart_provider.dart       # cart items, cart count
    └── theme_provider.dart      # dark mode, locale
```

### Setup di main.dart

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await dotenv.load(fileName: '.env');

  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        ChangeNotifierProvider(create: (_) => CartProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

### Aturan Provider Layer

```dart
// ✅ BENAR — Provider expose state + method, notify saat berubah
class CartProvider extends ChangeNotifier {
  List<CartModel> _items = [];
  bool _isLoading = false;

  // Expose state (read-only dari luar)
  List<CartModel> get items => _items;
  int get itemCount => _items.length;
  bool get isLoading => _isLoading;
  int get totalPrice => _items.fold(0, (sum, item) => sum + (item.price * item.quantity));

  final _viewmodel = CartViewmodel(); // ← tetap pakai viewmodel sebagai API layer

  Future<void> fetchCart() async {
    _isLoading = true;
    notifyListeners(); // ← trigger rebuild di semua listener

    final resp = await _viewmodel.carts();
    if (resp.data != null) {
      _items = (resp.data as List).map((e) => CartModel.fromJson(e)).toList();
    }
    _isLoading = false;
    notifyListeners();
  }

  Future<void> addItem({required int productId, required int bengkelId}) async {
    await _viewmodel.addCart(productId: productId, bengkelId: bengkelId);
    await fetchCart(); // re-fetch → cart count otomatis update di semua halaman
  }

  Future<void> removeItem(int cartId) async {
    await _viewmodel.removeCart(id: cartId);
    _items.removeWhere((item) => item.id == cartId);
    notifyListeners(); // optimistic update
  }
}

// ✅ Consume di View
class CartBadge extends StatelessWidget {
  const CartBadge({super.key});

  @override
  Widget build(BuildContext context) {
    final count = context.watch<CartProvider>().itemCount; // ← listen perubahan
    return Badge(label: Text('$count'));
  }
}

// ✅ Trigger action tanpa listen (tidak rebuild)
ElevatedButton(
  onPressed: () => context.read<CartProvider>().addItem(
    productId: product.id,
    bengkelId: product.bengkelId,
  ),
  child: const Text('Tambah ke Keranjang'),
)

// ❌ HARAM — setState + Provider untuk data yang sama
class _ProductPageState extends State<ProductPage> {
  int _cartCount = 0; // JANGAN — duplikat state yang sudah ada di CartProvider

  Future<void> _addToCart() async {
    await CartViewmodel().addCart(...);
    setState(() => _cartCount++); // JANGAN — pakai CartProvider
  }
}
```

### Kapan Pakai Provider vs setState

| Kondisi | Pakai |
|---|---|
| Data hanya dipakai di satu halaman | `setState` |
| Data perlu live update di halaman lain | `Provider` |
| Badge count (cart, notifikasi) | `Provider` |
| Loading state form | `setState` |
| User profile (dipakai di banyak halaman) | `Provider` |
| Filter/search di dalam satu halaman | `setState` |
| Auth state (login/logout) | `Provider` |

---

## C. Clean Architecture — Pattern untuk Enterprise / Long-term

Gunakan ini ketika: project skala besar, tim > 5 orang, perlu unit test yang proper, atau domain logic kompleks.

### Struktur Folder

```
lib/
├── core/                        # Shared infrastructure
│   ├── error/
│   │   ├── exceptions.dart      # Custom exceptions (NetworkException, etc.)
│   │   └── failures.dart        # Failure types untuk Either pattern
│   ├── network/
│   │   └── dio_client.dart      # Dio singleton + interceptors
│   ├── storage/
│   │   └── secure_storage.dart  # FlutterSecureStorage wrapper
│   └── usecase/
│       └── usecase.dart         # Abstract UseCase<Type, Params>
│
├── features/                    # Feature-first organization
│   │
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   └── auth_remote_datasource.dart    # raw API call
│   │   │   ├── models/
│   │   │   │   └── user_model.dart                # JSON parsing
│   │   │   └── repositories/
│   │   │       └── auth_repository_impl.dart      # implementasi contract
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── user.dart                      # pure Dart, no JSON
│   │   │   ├── repositories/
│   │   │   │   └── auth_repository.dart           # abstract contract
│   │   │   └── usecases/
│   │   │       ├── login_usecase.dart
│   │   │       └── logout_usecase.dart
│   │   └── presentation/
│   │       ├── bloc/                              # atau: provider/, cubit/
│   │       │   ├── auth_bloc.dart
│   │       │   ├── auth_event.dart
│   │       │   └── auth_state.dart
│   │       ├── pages/
│   │       │   └── login_page.dart
│   │       └── widgets/
│   │           └── login_form.dart
│   │
│   └── product/
│       ├── data/ ...
│       ├── domain/ ...
│       └── presentation/ ...
│
└── main.dart
```

### Dependency Rule (Tidak Boleh Dibalik)

```
Presentation → Domain ← Data
                ↑
        (domain tidak tahu presentation atau data)

Artinya:
  ✅ Presentation boleh depend ke Domain (UseCase, Entity)
  ✅ Data boleh depend ke Domain (implement Repository interface)
  ❌ Domain TIDAK BOLEH depend ke Presentation atau Data
  ❌ Data TIDAK BOLEH depend ke Presentation
```

### Contoh Aliran Data Clean Arch

```dart
// 1. Domain Entity — pure Dart, no JSON, no Flutter
class User {
  final int id;
  final String name;
  final String email;
  const User({required this.id, required this.name, required this.email});
}

// 2. Domain Repository (abstract contract)
abstract class AuthRepository {
  Future<Either<Failure, User>> login({required String email, required String password});
}

// 3. Domain UseCase
class LoginUseCase implements UseCase<User, LoginParams> {
  final AuthRepository _repository;
  LoginUseCase(this._repository);

  @override
  Future<Either<Failure, User>> call(LoginParams params) {
    return _repository.login(email: params.email, password: params.password);
  }
}

// 4. Data Model (extends Entity, adds fromJson)
class UserModel extends User {
  const UserModel({required super.id, required super.name, required super.email});

  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id:    json['id']    ?? 0,
      name:  json['name']  ?? '',
      email: json['email'] ?? '',
    );
  }
}

// 5. Data Repository Implementation
class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource _remote;
  AuthRepositoryImpl(this._remote);

  @override
  Future<Either<Failure, User>> login({required String email, required String password}) async {
    try {
      final user = await _remote.login(email: email, password: password);
      return Right(user); // ← success
    } on NetworkException catch (e) {
      return Left(NetworkFailure(e.message)); // ← failure
    }
  }
}

// 6. Presentation (BLoC/Cubit)
class AuthCubit extends Cubit<AuthState> {
  final LoginUseCase _loginUseCase;
  AuthCubit(this._loginUseCase) : super(AuthInitial());

  Future<void> login({required String email, required String password}) async {
    emit(AuthLoading());
    final result = await _loginUseCase(LoginParams(email: email, password: password));
    result.fold(
      (failure) => emit(AuthError(failure.message)),
      (user)    => emit(AuthSuccess(user)),
    );
  }
}
```

---

## Aliran Data — Semua Pattern

### MVVM Manual
```
User Action → View (setState) → ViewModel.method() → Network.call()
           ← setState rebuild ← Resp.fromJson()    ← HTTP Response
```

### MVVM + Provider
```
User Action → context.read<Provider>().method() → ViewModel.method() → Network.call()
           ← notifyListeners()                  ← Resp              ← HTTP Response
Widget rebuild otomatis di semua widget yang watch Provider ini
```

### Clean Architecture
```
UI Action → Bloc/Cubit.event() → UseCase.call() → Repository.method()
                                                 → RemoteDataSource.call()
                                                 → HTTP Response
         ← emit(State)         ← Either<F, T>   ← Model.fromJson()
```

---

## Aturan Widget yang Berlaku di Semua Pattern

### Pecah Widget Besar — Wajib

```dart
// ❌ HARAM — satu file > 300 baris, semua dalam satu build()
@override
Widget build(BuildContext context) {
  return Scaffold(
    // 50 baris AppBar custom
    // 80 baris search + filter section
    // 150 baris list content
    // 60 baris bottom section
  );
}

// ✅ BENAR — pecah jadi widget terpisah
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: const _HomeAppBar(),          // widget terpisah, bisa const
    body: Column(
      children: [
        const SearchFilterSection(),      // widget terpisah
        Expanded(
          child: ProductList(data: _products), // non-const, terima data
        ),
      ],
    ),
  );
}

// Di file terpisah atau di bawah class yang sama:
class _HomeAppBar extends StatelessWidget implements PreferredSizeWidget {
  const _HomeAppBar();
  @override
  Widget build(BuildContext context) { ... }
  @override
  Size get preferredSize => const Size.fromHeight(kToolbarHeight);
}
```

### State Management Lokal vs Global

| State | Pakai | Contoh |
|---|---|---|
| Loading satu halaman | `setState` | `_isLoading` di `_ProductPageState` |
| Data satu halaman | `setState` | `_products` di `_ProductPageState` |
| Error satu halaman | `setState` | `_errorMessage` |
| Cart count (multi halaman) | `Provider / Riverpod` | `CartProvider.itemCount` |
| User profile (multi halaman) | `Provider / Riverpod` | `AuthProvider.currentUser` |
| Form input | `TextEditingController` | `_emailController` |
| Dialog open/close | `setState` lokal | `_isDialogOpen` |

### Routing — Sesuai Pattern

```dart
// Navigator 1.0 (default, cocok untuk MVVM Manual)
Navigator.push(
  context,
  MaterialPageRoute(builder: (_) => ProductDetailPage(id: product.id)),
);

Navigator.pushAndRemoveUntil(      // setelah login — clear semua history
  context,
  MaterialPageRoute(builder: (_) => const HomePage()),
  (route) => false,
);

// GoRouter (direkomendasikan untuk Provider/Riverpod/Clean Arch)
// pubspec.yaml: go_router: ^14.x.x
final router = GoRouter(
  routes: [
    GoRoute(path: '/', builder: (_, __) => const HomePage()),
    GoRoute(path: '/products/:id', builder: (_, state) =>
      ProductDetailPage(id: int.parse(state.pathParameters['id']!))),
  ],
);

context.push('/products/${product.id}');
context.go('/home'); // go = replace (clear history)
```

---

## Naming Conventions

```
Files:         snake_case.dart        → product_detail_page.dart
Classes:       PascalCase             → ProductDetailPage
Variables:     camelCase              → isLoading, productList
Private:       _camelCase             → _isLoading, _loadProducts()
Constants:     camelCase              → baseUrl, maxRetry
Enums:         PascalCase value       → enum Status { active, inactive }

Views:         *_page.dart            → product_detail_page.dart
ViewModels:    *_viewmodel.dart       → product_viewmodel.dart
Models:        *_model.dart           → product_model.dart
Providers:     *_provider.dart        → cart_provider.dart
Widgets:       *_widget.dart          → product_card.dart (atau descriptive name)
BLoC:          *_bloc.dart, *_event.dart, *_state.dart
Cubit:         *_cubit.dart, *_state.dart
```

---

## Anti-Pattern — Langsung Reject Saat Code Review

```dart
// ❌ 1. Network call langsung di View atau Widget
class _ProductPageState extends State<ProductPage> {
  Future<void> _load() async {
    final dio = Dio(); // HARAM
    final resp = await dio.get('$baseUrl/api/products'); // HARAM
  }
}

// ❌ 2. URL hardcode di ViewModel
Future<Resp> getProducts() async {
  return Resp.fromJson(await Network.getApi('/api/products')); // HARAM — pakai Endpoint class
}

// ❌ 3. setState setelah async tanpa mounted check
final resp = await viewmodel.getData();
setState(() => _data = resp.data); // CRASH jika widget sudah dispose

// ❌ 4. Future baru di build() method
Widget build(BuildContext context) {
  return FutureBuilder(
    future: viewmodel.getData(), // HARAM — buat Future baru setiap rebuild
    builder: ...
  );
}

// ❌ 5. ListView dengan children untuk data dinamis
ListView(
  children: products.map((p) => ProductCard(product: p)).toList(), // HARAM untuk list panjang
)

// ❌ 6. Token dari SharedPreferences
final prefs = await SharedPreferences.getInstance();
final token = prefs.getString('token'); // HARAM — pakai FlutterSecureStorage

// ❌ 7. API key hardcode
const apiKey = 'AIzaSyBxxxxxxxxxxxxxxx'; // HARAM — pakai .env

// ❌ 8. Model tanpa fallback di fromJson
factory UserModel.fromJson(Map<String, dynamic> json) {
  return UserModel(id: json['id']); // CRASH jika API return null
}

// ❌ 9. ViewModel akses BuildContext atau Navigator
class ProductViewmodel {
  Future<void> addToCart(BuildContext context) async { // HARAM
    Navigator.push(context, ...); // HARAM — urusan View
  }
}

// ❌ 10. God Widget > 300 baris tanpa dipecah
// File 500+ baris dengan semua logic dan UI dalam satu class = bom waktu

// ❌ 11. Tidak dispose Controller
class _FormPageState extends State<FormPage> {
  final _ctrl = TextEditingController();
  // lupa @override void dispose() { _ctrl.dispose(); super.dispose(); }
  // → memory leak
}

// ❌ 12. Campur pattern tanpa alasan
// Satu halaman pakai setState, halaman lain pakai Provider untuk data yang sama
// → inkonsisten, susah di-maintain
```

---

## Health Check Cepat

```
Arsitektur
  □ Network call tidak pernah langsung di View atau Widget
  □ Semua URL ada di Endpoint class
  □ Response selalu di-wrap dalam Resp.fromJson()
  □ ViewModel tidak punya parameter BuildContext
  □ Model hanya punya data fields + fromJson/toJson

View & Widget
  □ Tidak ada file View lebih dari 300 baris (jika lebih: pecah)
  □ Widget reusable ada di folder widget/ sebagai StatelessWidget
  □ mounted check ada setelah setiap await yang diikuti setState
  □ FutureBuilder pakai late Future yang di-assign di initState
  □ ListView dinamis pakai ListView.builder

State
  □ State yang dipakai > 1 halaman menggunakan Provider/Riverpod
  □ State lokal satu halaman menggunakan setState
  □ Tidak ada duplikasi state (sama data, dua tempat)

Security & Storage
  □ Token di FlutterSecureStorage, bukan SharedPreferences
  □ API key dari .env, tidak hardcode
  □ .env ada di .gitignore

Resource Management
  □ Semua TextEditingController di-dispose
  □ Semua ScrollController di-dispose
  □ Semua StreamSubscription di-cancel
  □ AnimationController di-dispose
```
