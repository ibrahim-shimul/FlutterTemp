# Flutter Project Principles — based on `flutter_template`

This document captures the code structure and conventions used in the reference repo
(`FlutterTemp/flutter_template`) so future Flutter projects can follow the same pattern.

## Architecture

**Feature-first folder organization** with a light reactive-MVVM layering inside each feature:

```
Screen (View) → Rx class (ViewModel, RxDart BehaviorSubject) → Api class (data/service) → Dio client (network)
```

Not strict Clean Architecture — no domain/use-case layer, no repository interfaces. The `Api`
class IS the repository, called directly by the `Rx` class. Keep it this way for consistency
unless a project explicitly needs a domain layer.

## Folder Structure

```
lib/
├── main.dart                      # entry point, ScreenUtilInit, MaterialApp, onGenerateRoute
├── loading_screen.dart            # splash/init screen
├── navigation_screen.dart         # bottom-nav/tab shell
│
├── common_widgets/                # shared, reusable UI (flat, no subfolders)
│
├── constants/
│   ├── app_constants.dart         # regex, storage keys, misc consts
│   ├── custom_theme.dart          # ThemeData / MaterialColor swatch
│   ├── text_font_style.dart       # TextStyle catalogue
│   └── validator.dart
│
├── features/                      # ⭐ feature-first modules
│   └── <feature_name>/
│       ├── model/                 # plain classes, manual fromJson/toJson
│       ├── data/
│       │   └── rx_<verb>_<resource>/
│       │       ├── api.dart       # <Verb><Resource>Api — singleton, calls Dio
│       │       └── rx.dart        # <Verb><Resource>Rx — extends RxResponseInt<T>
│       └── presentation/
│           ├── <screen>.dart      # <Name>Screen
│           └── widget/            # feature-local widgets
│
├── gen/                           # flutter_gen generated code — never hand-edit
│
├── helpers/                       # cross-cutting utilities/services (flat)
│   ├── all_routes.dart            # Routes + RouteGenerator (named routes)
│   ├── di.dart                    # get_it locator setup
│   ├── register_provider.dart     # module-level Rx-object singletons
│   ├── navigation_service.dart    # global navigatorKey
│   └── ...
│
└── networks/
    ├── endpoints.dart             # Endpoints class + NetworkConstants
    ├── rx_base.dart               # abstract RxResponseInt<T>
    ├── dio/dio.dart                # DioSingleton + getHttp/postHttp/putHttp/deleteHttp
    └── exception_handler/
```

## Naming Conventions

- **Folders:** `snake_case`, feature name as noun (`auth`, `product`, `user_profile`).
- **Rx module subfolders:** `rx_<verb>_<resource>` e.g. `rx_get_products`, `rx_post_login`.
- **Files inside an rx module:** always exactly `api.dart` + `rx.dart`.
- **API classes:** `<Verb><Resource>Api`, e.g. `GetProductsApi`. Manual singleton
  (`_singleton` / `.instance`), not registered in DI container.
- **Rx (ViewModel) classes:** `<Verb><Resource>Rx`, e.g. `GetProductsRx`. Always extend
  `RxResponseInt<T>`.
- **Screens:** `PascalCase` + `Screen` suffix, e.g. `ProductsScreen`.
- **Reusable widgets:** plain `PascalCase`, e.g. `CustomAppBar`, `CustomButton`.
- **Models:** `PascalCase` + `Model`/`Response` suffix, e.g. `ProductModel`, `ProductsResponse`.
- **Constants:** `kCamelCase` for keys (`kKeyAccessToken`); `SCREAMING_SNAKE_CASE` for
  enum-like static consts in `NetworkConstants`.
- **Global Rx singleton instances:** `camelCase` + `Obj` suffix, declared in
  `register_provider.dart`, e.g. `getProductsRxObj`, `postLoginRxObj`.
- No typos in filenames/classnames (avoid repeats of past mistakes like `custome_theme.dart`,
  `expample.dart`, `url_lunch.dart`).

## State Management — RxDart

Base class (`lib/networks/rx_base.dart`):

```dart
abstract class RxResponseInt<T> {
  T empty;
  BehaviorSubject<T> dataFetcher;
  RxResponseInt({required this.empty, required this.dataFetcher});

  dynamic handleSuccessWithReturn(T data) { dataFetcher.sink.add(data); return data; }
  dynamic handleErrorWithReturn(dynamic error) {
    dataFetcher.sink.addError(error);
    ErrorMessageHandler.showErrorToast(error);
    return false;
  }
  void clean() => dataFetcher.sink.add(empty);
  void dispose() => dataFetcher.close();
}
```

Concrete Rx example:

```dart
final class GetProductsRx extends RxResponseInt {
  final api = GetProductsApi.instance;
  GetProductsRx({required super.empty, required super.dataFetcher});
  ValueStream get fileData => dataFetcher.stream;

  Future<bool> fetchProducts({int pageNum = 1, int perPage = 100}) async {
    try {
      final data = await api.getProductsData(pageNum: pageNum, perPage: perPage);
      return await handleSuccessWithReturn(data);
    } catch (error) {
      return await handleErrorWithReturn(error);
    }
  }
}
```

Registered once as a module-level global in `helpers/register_provider.dart`:

```dart
GetProductsRx getProductsRxObj = GetProductsRx(empty: {}, dataFetcher: BehaviorSubject<Map>());
```

Consumed directly in the UI with `StreamBuilder` against the global object — no constructor
injection, screens import the global `xxxRxObj` and call its methods in `initState`.

**Improvement to apply going forward:** type the Rx stream and `empty` with the actual model
(e.g. `ValueStream<ProductModel>`), and parse JSON → model inside the `Rx`/`Api` layer, not in
the widget's `build()`.

## Routing

Manual named routes, no `go_router`/`auto_route`.

- `lib/helpers/all_routes.dart`: `Routes` class with `static const String` route names, plus
  `RouteGenerator.generateRoute(RouteSettings)` switch-statement returning platform-aware
  transitions (`CupertinoPageRoute` on iOS, custom fade `PageRouteBuilder` elsewhere).
- Route arguments passed as untyped `Map` via `settings.arguments`.
- `main.dart` wires `onGenerateRoute: RouteGenerator.generateRoute`.
- `NavigationService` exposes a global `navigatorKey` for context-free navigation.
- Navigate with `Navigator.pushNamed(context, Routes.someScreen)`.

## Dependency Injection

`get_it` as a bare service locator — used minimally, only for things like `GetStorage`:

```dart
final locator = GetIt.instance;
void diSetup() { locator.registerSingleton<GetStorage>(GetStorage()); }
```

API and Rx objects are NOT put in `get_it`. Instead:

- API classes: private-constructor singleton (`._internal()` / `.instance`).
- Rx objects: instantiated once at file scope in `helpers/register_provider.dart`, imported
  wherever needed as ambient globals.

## Networking

Dio-based, one `Api` class per operation, manual JSON parsing (no retrofit/chopper/json_serializable).

- `lib/networks/endpoints.dart`: base URL + `Endpoints` static-method catalogue +
  `NetworkConstants` header keys.
- `lib/networks/dio/dio.dart`: `DioSingleton` (`.create()` unauthenticated, `.update(token)`
  authenticated with Bearer header), global error interceptor, request/response logger
  interceptor. Exposes free functions `getHttp`/`postHttp`/`putHttp`/`deleteHttp`.
- Per-feature `api.dart` singleton calls those functions and returns raw `Map`, throwing a
  `DataSource`-derived `Failure` on non-2xx:

```dart
final class GetProductsApi {
  static final GetProductsApi _singleton = GetProductsApi._internal();
  static GetProductsApi get instance => _singleton;
  Future<Map> getProductsData({required int pageNum, required int perPage}) async {
    final response = await getHttp(Endpoints.products(pageNum, perPage));
    if (response.statusCode == 200 || response.statusCode == 201) {
      return json.decode(json.encode(response.data));
    }
    throw DataSource.DEFAULT.getFailure();
  }
}
```

- Error mapping: `DataSource` enum → `Failure(code, message)` via `ErrorHandler.handle(error)`
  in `networks/exception_handler/`. Keep error handling in ONE place — don't duplicate between
  `RxResponseInt.handleErrorWithReturn` and a separate helper.
- Models: plain classes with manual `fromJson`/`toJson`, nullable fields, snake_case JSON keys
  mapped by hand to camelCase Dart fields.

## Key Dependencies

```yaml
flutter_screenutil   # responsive sizing (.w/.h/.sp), designSize 375x812
rxdart                # state management (BehaviorSubject)
dio                   # HTTP client
get_it                # DI/service locator (minimal use)
get_storage            # local KV storage
cached_network_image
url_launcher
lottie / dotlottie_loader
intl
flutter_gen_runner (dev) # generates lib/gen/* from assets
flutter_lints (dev)      # stock rules, no project overrides
```

Avoid dangling/commented-out packages that are still referenced in code (e.g. don't leave a
`.tr` call from `package:get` if `get` isn't a real dependency).

## Theming

- **Colors:** define in `assets/color/colors.xml`, generate via `flutter_gen` into
  `lib/gen/colors.gen.dart` as `class AppColors` with static `Color c<HEX>` constants. Never
  hand-edit generated files.
- **Theme:** one `CustomTheme` class in `constants/custom_theme.dart` holding the
  `MaterialColor` swatch and `static ThemeData get mainTheme`. Use this as the single source
  of truth — don't also build an inline `ThemeData` in `main.dart`.
- **Typography:** `TextFontStyle` class in `constants/text_font_style.dart` with static
  `TextStyle` fields named `textStyle<size><colorHex><fontFamily><weight>`, e.g.
  `textStyle18c172B4DDMSans500`. Sizes use `.sp` from `flutter_screenutil`.
- **Responsive sizing:** `ScreenUtilInit` in `main.dart`; use `.w`/`.h`/`.sp` throughout instead
  of raw pixel values.
- **Assets:** organize under `assets/{color,fonts,icons,images,lottie}/`, declared in
  `pubspec.yaml`.

## Constants / Utils

- `constants/app_constants.dart`: regex patterns, storage/preference keys as top-level
  `const String k...`.
- `constants/validator.dart`: form validators.
- `helpers/`: flat bucket for cross-cutting services (navigation, notifications, location, DI)
  and utility functions (time conversion, URL launching, UI helpers). Keep it flat unless it
  grows large enough to warrant subfolders.
- No barrel files — import directly from source files.
- Consider adding a dedicated `extensions/` folder for Dart extension methods (not present in
  the reference repo, but a reasonable addition).

## Testing

Reference repo has no real tests. Going forward, add:
- Unit tests for `Api` and `Rx` classes per feature.
- Widget tests for key screens.
- A mocking library (`mockito` or `mocktail`) as a dev dependency.

## Linting

Use stock `flutter_lints` unless the project needs stricter rules (e.g. `very_good_analysis`).

## Rules to Follow (Do / Don't)

1. **Do** keep one `Api` class per endpoint, one `Rx` class per `Api`, grouped in a
   `rx_<verb>_<resource>` folder under `features/<feature>/data/`.
2. **Do** type Rx streams and models properly — parse JSON into typed models inside the
   `Api`/`Rx` layer, not in widget `build()` methods.
3. **Do** keep `Api` classes as manual singletons; don't register them in `get_it` unless the
   project deliberately moves to full DI.
4. **Do** use `Routes` + `RouteGenerator` for navigation; don't introduce `go_router` unless
   asked.
5. **Do** use `AppColors` (generated) and `TextFontStyle`/`CustomTheme` for all styling — no
   inline hardcoded colors or ad-hoc `ThemeData`.
6. **Do** use `.w`/`.h`/`.sp` via `flutter_screenutil` for all dimensions.
7. **Don't** introduce typos in file/class names — proofread new file names against this doc's
   conventions.
8. **Don't** duplicate error-handling logic — route all API errors through
   `RxResponseInt.handleErrorWithReturn` → `ErrorMessageHandler`.
9. **Don't** leave commented-out/dangling dependencies that code still references.
10. **Don't** add a domain/repository abstraction layer unless the project explicitly requires
    one — stay consistent with the existing `Api`-as-repository pattern.
