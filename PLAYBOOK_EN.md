[PLAYBOOK] STANDARDIZING NETWORKING ARCHITECTURE IN FLUTTER
===========================================================

Author: Đỗ Thái Dương (Tad) – Flutter Intermediate Software Engineer 1

Topic: From a Monolithic API Client to a Reusable Package – Leveling Up to Level 5

Reference Repository: [api_client](https://github.com/tduongtad1304/api_client)

1\. Problem Statement & Architectural Vision (Purpose & Vision)
--------------------------------------------------------------

In long-lived mobile projects, the Networking layer often becomes a **maintenance bottleneck** because token handling, error processing, and file management logic are tightly coupled with application business logic.  
The goal of this Playbook is to establish a **standardized template** that completely decouples the networking technical layer from the business layer.

2\. Evolution of the Networking Layer (Architectural Evolution)
--------------------------------------------------------------

### 2.1. Monolithic Structure (Legacy)

- **Characteristics:** The `ApiClient` class manages everything itself, from `BaseOptions` to `Interceptors`.
- **Limitations:** Refresh Token logic is hard-coded and cannot be reused across projects with different authentication mechanisms.

### 2.2. Package-based Structure (Modern)

We move to an **Inversion of Control (IoC)** model:  
The Library provides the *processing framework*, while the App provides the *execution data* via Interfaces.

3\. Deep Dive: Decoding the `api_client` Library
-----------------------------------------------

### 3.1. Builder Pattern: Flexible Initialization (ApiClientBuilder)

Instead of direct instantiation, we use `ApiClientBuilder` to configure the client step by step using a Fluent Interface.

```dart
// lib/src/config/client_config.dart
class ApiClientBuilder {
  // Allows injecting concrete implementations from the App
  ApiClientBuilder setTokenStorage(TokenStorage storage) {
    _tokenStorage = storage;
    return this;
  }

  ApiClientInterface build() {
    final dio = Dio(BaseOptions(baseUrl: _baseUrl));
    // Automatically add Interceptors based on configuration
    if (_tokenStorage != null && _authHandler != null) {
      dio.interceptors.add(AuthInterceptor(...));
    }
    return ApiClientImpl(dio: dio, ...);
  }
}
````

* **Integration:** In the App, `RestClient` calls the Builder to configure `kBaseUrl` and its own local database handlers.

```dart
class RestClient extends APIClient {
  static final RestClient _instance = RestClient._internal(_apiClientInstance);

  final ApiClientInterface _apiClient;

  RestClient._internal(this._apiClient);

  static ApiClientInterface get _apiClientInstance => ApiClientBuilder()
      // set baseUrl
      .setBaseUrl('$kBaseUrl/api/v2')
      // set token storage
      .setTokenStorage(_AppTokenStorage())
      // set auth event handlers
      .setAuthHandler(_AppAuthHandler())
      // set unknown error handler
      .setOnUnknownErrors(_handleUnknownError)
      // expose a separate Dio instance for other purposes
      .setDioExposedEnabled(true)
      .build();

  static final Dio? _exposedDio = ApiClientBuilder().dio;

  static Dio? get dio => _exposedDio;

  factory RestClient() => _instance;

  static Future<void> _handleUnknownError(DioException error) async {
    await FirebaseCrashlytics.instance
        .recordError(error.type, error.stackTrace);
  }
}
```

### 3.2. Smart Gatekeeper: AuthInterceptor & Race Conditions

This section solves the problem:
*How can 10 simultaneous requests that fail with 401 trigger only **one** Refresh Token call?*

#### Old
```dart
@override
  void onError(DioError err, ErrorInterceptorHandler handler) async {
    switch (err.response?.statusCode) {
      case 401:
        final requestOptions = err.response?.requestOptions;

        try {
          if (requestOptions == null) {
            await storage.deleteAll();

            router.replaceAll([const AuthenticationRoute()]);

            return handler.next(err);
          }
          
          //easy to encounter  race condition here if multiple erors jump into the error interceptor queue
          //for both refreshToken and retryRequest
          await refreshAccessToken();

          final newResponse = await retryRequest(requestOptions);

          return handler.resolve(newResponse);
        } catch (e) {
          await storage.deleteAll();
          router.replaceAll([const AuthenticationRoute()]);
          return handler.next(err);
        }

      default:
        return handler.next(err);
    }
  }

  Future<void> refreshAccessToken() async {
    final dio = Dio(
      BaseOptions(
          baseUrl: '${const String.fromEnvironment('BASE_URL')}/api/v2'),
    );

    final refreshToken = storage.getValue(AppDatabaseKey.refreshToken);
    final request =
        AuthenticationRequest.refreshToken(refreshToken: refreshToken);

    try {
      log('♻️ Refreshing token...');
      final response = await dio.request(
        request.path,
        queryParameters: request.parameters,
        data: request.body,
        options: Options(
          method: request.method.value,
          contentType: Headers.jsonContentType,
        ),
      );

      log('♻️ Token refresh successful!');

      final apiResponse = APIResponse.fromJson(response.data);
      final object = Authentication.fromJson(apiResponse.data);

      await storage.setValue(AppDatabaseKey.accessToken, object.accessToken);
    } catch (e) {
      log('⛔️ Token refresh failed!');
      rethrow;
    }
  }
```
Race condition in calling the refresh token too much time

![Old](old_interceptor.png)
#### New
```dart
// lib/src/interceptors/auth_interceptor.dart
static Future<void>? _refreshTokenFuture; // Static variable to synchronize execution

Future<void> _refreshTokenIfNeeded() async {
  if (_refreshTokenFuture != null) {
    await _refreshTokenFuture; // Subsequent requests wait for the first one
    return;
  }

  _refreshTokenFuture = _performTokenRefresh(); // First request performs refresh
  await _refreshTokenFuture;
  _refreshTokenFuture = null; // Reset for the next cycle
}
```
No race condition in refresh token, only 1 request is called and retry 8 original request

![New](new_interceptor.png)

* **Explanation:** Using a static `Future` guarantees **thread safety** in Dart’s asynchronous environment, reducing server load and preventing logical errors.

### 3.3. Media Automation: RequestTransformer

Eliminates 100% of the manual work required to inspect files and create `FormData`.

```dart
// lib/src/transformer/request_transformer.dart
static const List<String> _fileKeys = ['file', 'image', 'video', 'document'];

static bool _isFilePath(dynamic value) {
  if (value is! String) return false;
  final lowerValue = value.toLowerCase();
  // Detect files via common extensions (.png, .jpg, .pdf, .mp4, ...)
  return _allFileExtensions.any((ext) => lowerValue.endsWith(ext));
}

static Future<FormData> _createFormData(Map<String, dynamic> data) async {
  final Map<String, dynamic> formDataMap = {};
  for (final entry in data.entries) {
    if (_shouldProcessAsFile(entry.key, entry.value)) {
      formDataMap[entry.key] = await MultipartFile.fromFile(entry.value);
    } else {
      formDataMap[entry.key] = entry.value;
    }
  }
  return FormData.fromMap(formDataMap);
}
```

* **Integration:** When sending a feedback request with an attached image, you only pass the image path in the `Map`. The Library handles the rest automatically.


4\. Practical Integration into the Project (App Integration)
-----------------------------------------------

The project uses `RestClient` as a Proxy to connect the App with the Package.

### Defining Storage & Auth Handlers for the App

The App implements the Interfaces from the Library to handle project-specific business logic.

#### Auth Handlers
```dart
// In the main project
final class _AppAuthHandler implements AuthEventHandler {
  final _router = locator<AppRouter>();

  @override
  Future<void> onSessionExpired() async {
    // App-specific logout, cache clearing, and UI navigation logic
    await PushNotificationManager().deleteFcmToken(isSessionExpired: true);
    await _router.replaceAll([const AuthenticationRoute()]);
  }

  @override
  String? onParsedNewToken(Response response) {
    // Parse token from this project's custom server JSON structure
    final apiResponse = APIResponse.fromJson(response.data);
    return Authentication.fromJson(apiResponse.data).accessToken;
  }
}
```
#### Token Storage
```dart
final class _AppTokenStorage implements TokenStorage {
  final AppDatabase _storage = locator<AppDatabase>();

  @override
  String? onGetAccessToken() {
    // Convenient access token retrieval
    final accessToken = _storage.getValue(AppDatabaseKey.accessToken);
    return accessToken;
  }

  @override
  String? onGetRefreshToken() {
    // Convenient refresh token retrieval
    final refreshToken = _storage.getValue(AppDatabaseKey.refreshToken);
    return refreshToken;
  }

  @override
  Future<void> onSaveAccessToken(String token) async {
    // Used when saving a new token after refreshToken call
    await _storage.setValue(AppDatabaseKey.accessToken, token);
  }

  @override
  Future<void> onClearTokens() async {
    // Used for logout or session expiration
    await _storage.deleteAll();
  }
}
```

5\. "Before & After" Comparison Table
-----------------------------------------------

| Criteria         | Before Refactor (Monolith)                                 | After Refactor (Package-based)                          |
| ---------------- | ---------------------------------------------------------- | ------------------------------------------------------- |
| Reusability      | Nearly zero (copy-paste code).                             | 100% (Shared library across all Flutter projects).      |
| Token Handling   | Scattered, prone to race conditions.                       | Centralized, fully safe with static `Future` mechanism. |
| Boilerplate Code | Manual `FormData` creation for every upload API.           | Fully automated via `RequestTransformer`.               |
| Testing          | Hard to Unit Test due to tight coupling with UI framework. | Easy Unit Testing for independent Networking logic.     |

6\. Lessons Learned
-----------------------------------------------

1. **Dependency Inversion (DIP):** Depending on Interfaces (`TokenStorage`, `AuthHandler`) makes the code flexible and allows swapping databases or routers without breaking the networking layer.
2. **Granular Logging:** Separating `LoggingInterceptor` enables easy debugging in dev mode without slowing down production builds.
3. **Error Transformation:** Always normalize errors into `DioException` so the UI layer can handle them consistently.