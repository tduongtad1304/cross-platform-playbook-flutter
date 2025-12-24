\[PLAYBOOK\] CHUẨN HÓA KIẾN TRÚC NETWORKING TRONG FLUTTER
=========================================================

Tác giả: Đỗ Thái Dương (Tad) - Flutter Intermediate Software Engineer 1

Chủ đề: Từ Monolithic API Client đến Reusable Package - Nâng cấp kỹ năng lên Level 5

Repository liên quan: [api_client](https://github.com/tduongtad1304/api_client)

1\. Đặt vấn đề & Tầm nhìn Kiến trúc (Purpose & Vision)
------------------------------------------------------

Trong các dự án Mobile lâu năm, tầng Networking thường trở thành "điểm nghẽn" bảo trì do logic xử lý token, bắt lỗi và quản lý file bị trộn lẫn quá chặt chẽ với logic ứng dụng. Mục tiêu của Playbook này là thiết lập một **khuôn mẫu (standardized template)** giúp tách biệt hoàn toàn tầng kỹ thuật mạng ra khỏi tầng nghiệp vụ.

2\. Sự Tiến hóa của Tầng Networking (Architectural Evolution)
-------------------------------------------------------------

### 2.1. Cấu trúc Monolithic (Cũ)

*   **Đặc điểm:** Class ApiClient tự quản lý mọi thứ từ BaseOptions đến Interceptors.
    
*   **Hạn chế:** Logic Refresh Token bị "hard-coded", không thể tái sử dụng cho dự án khác có cơ chế Auth khác nhau.
    

### 2.2. Cấu trúc Package-based (Mới)

Chúng ta chuyển sang mô hình **Inversion of Control (IoC)**: Library cung cấp "khung" xử lý, App cung cấp "dữ liệu" thực thi thông qua các Interface.

3\. Deep Dive: Giải mã Library `api_client`
------------------------------------------

### 3.1. Builder Pattern: Khởi tạo linh hoạt (ApiClientBuilder)

Thay vì khởi tạo trực tiếp, chúng ta sử dụng ApiClientBuilder để cấu hình Client theo từng bước (Fluent Interface).

```dart
// lib/src/config/client_config.dart
class ApiClientBuilder {
  // Cho phép inject các implementation cụ thể từ App
  ApiClientBuilder setTokenStorage(TokenStorage storage) {
    _tokenStorage = storage;
    return this;
  }

  ApiClientInterface build() {
    final dio = Dio(BaseOptions(baseUrl: _baseUrl));
    // Tự động thêm Interceptors dựa trên cấu hình
    if (_tokenStorage != null && _authHandler != null) {
      dio.interceptors.add(AuthInterceptor(...));
    }
    return ApiClientImpl(dio: dio, ...);
  }
}
```

*   **Liên kết:** Trong App, RestClient sẽ gọi Builder để thiết lập kBaseUrl và các lớp xử lý local database của riêng nó.

```dart
class RestClient extends APIClient {
  static final RestClient _instance = RestClient._internal(_apiClientInstance);

  final ApiClientInterface _apiClient;

  RestClient._internal(this._apiClient);

  static ApiClientInterface get _apiClientInstance => ApiClientBuilder()
      //thiet lap baseUrl
      .setBaseUrl('$kBaseUrl/api/v2')
      //thiet lap noi luu tru token
      .setTokenStorage(_AppTokenStorage())
      // thiet lap handler cho cac su kien auth
      .setAuthHandler(_AppAuthHandler())
      // thiet lap handler cho cac loi khong xac dinh
      .setOnUnknownErrors(_handleUnknownError)
      //thiet lap mo khoa mot Dio instance rieng biet de su dung cho cac muc dich khacs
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

### 3.2. Chốt chặn thông minh: AuthInterceptor & Race Condition

Đây là phần giải quyết bài toán: _Làm sao để 10 request cùng lỗi 401 chỉ gọi Refresh Token đúng 1 lần?_.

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
          // dễ gây race condition khi nhiều error cùng thực hiện trong một queue interceptor cho car
          // refreshAccessToken & retryRequest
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
Race condition ở việc gọi đến refresh token quá nhiều

![Old](old_interceptor.png)

#### New
```dart
// lib/src/interceptors/auth_interceptor.dart
static Future<void>? _refreshTokenFuture; // Biến static để đồng bộ luồng

Future<void> _refreshTokenIfNeeded() async {
  if (_refreshTokenFuture != null) {
    await _refreshTokenFuture; // Các request sau sẽ đợi request đầu tiên hoàn thành
    return;
  }

  _refreshTokenFuture = _performTokenRefresh(); // Request đầu tiên thực thi refresh
  await _refreshTokenFuture;
  _refreshTokenFuture = null; // Reset để sẵn sàng cho chu kỳ tiếp theo
}
```
Chỉ call refresh token request 1 lần và sau đó call 8 retry requests, tránh race condition và tiêu tốn tài nguyên gọi API 

![New](new_interceptor.png)

*   **Giải thích:** Việc sử dụng static Future đảm bảo tính **Thread-safe** trong môi trường bất đồng bộ của Dart, giúp giảm tải cho Server và tránh lỗi logic.
    

### 3.3. Tự động hóa Media: RequestTransformer

Giảm thiểu 100% việc thủ công kiểm tra file để tạo FormData.

```dart
// lib/src/transformer/request_transformer.dart
static const List<String> _fileKeys = ['file', 'image', 'video', 'document'];

static bool _isFilePath(dynamic value) {
  if (value is! String) return false;
  final lowerValue = value.toLowerCase();
  // Nhận diện file qua hàng loạt đuôi mở rộng (.png, .jpg, .pdf, .mp4, ...)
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

*   **Liên kết:** Khi bạn gửi một bản tin feedback có kèm ảnh, bạn chỉ cần truyền đường dẫn ảnh vào Map, Library sẽ tự lo phần còn lại.
    

4\. Tích hợp thực tế vào Dự án (App Integration)
------------------------------------------------

Dự án sử dụng lớp RestClient như một Proxy để liên kết với Package.

### Định nghĩa Storage & Auth Handler cho App

App sẽ triển khai các Interface từ Library để thực hiện các logic nghiệp vụ cụ thể.

#### Auth Handlers
```dart
// Trong dự án chính
final class _AppAuthHandler implements AuthEventHandler {
  final _router = locator<AppRouter>();

  @override
  Future<void> onSessionExpired() async {
    // Logic logout, xóa cache và điều hướng UI của App
    await PushNotificationManager().deleteFcmToken(isSessionExpired: true);
    await _router.replaceAll([const AuthenticationRoute()]);
  }

  @override
  String? onParsedNewToken(Response response) {
    // Parse token từ cấu trúc JSON riêng biệt của Server dự án này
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
    // noi goi ra access token thuan tien
    final accessToken = _storage.getValue(AppDatabaseKey.accessToken);
    return accessToken;
  }

  @override
  String? onGetRefreshToken() {
    // noi goi ra refresh token thuan tien
    final refreshToken = _storage.getValue(AppDatabaseKey.refreshToken);
    return refreshToken;
  }

  @override
  Future<void> onSaveAccessToken(String token) async {
    //su dung khi luu mot token moi sau khi goi
    //ham refreshToken
    await _storage.setValue(AppDatabaseKey.accessToken, token);
  }

  @override
  Future<void> onClearTokens() async {
    //su dung cho muc dich logout hoac session expired
    await _storage.deleteAll();
  }
}
```

5\. Bảng so sánh "Trước & Sau"
------------------------------------------------

| Tiêu chí | Trước khi Refactor (Monolith) | Sau khi Refactor (Package-based) |
|--------|------------------------------|----------------------------------|
| Tính tái sử dụng | Gần như bằng 0 (Copy-paste code). | 100% (Sử dụng chung library cho mọi dự án Flutter). |
| Xử lý Token | Rải rác, dễ lỗi race condition. | Tập trung, an toàn tuyệt đối với cơ chế static Future. |
| Boilerplate Code | Phải viết code tạo FormData cho mỗi API upload. | Tự động hóa hoàn toàn nhờ RequestTransformer. |
| Kiểm thử (Testing) | Khó Unit Test do dính chặt vào Framework UI. | Dễ dàng viết Unit Test cho logic Networking độc lập. |


6\. Bài học kinh nghiệm (Lessons Learned)
-----------------------------------------

1.  **Dependency Inversion (DIP):** Việc phụ thuộc vào Interface (TokenStorage, AuthHandler) giúp code linh hoạt và dễ thay đổi library database/router mà không hỏng tầng network.
    
2.  **Granular Logging:** Việc tách biệt LoggingInterceptor giúp debug dễ dàng ở dev mode mà không làm chậm app ở production.
    
3.  **Error Transformation:** Luôn chuẩn hóa lỗi về DioException để tầng UI xử lý đồng bộ.