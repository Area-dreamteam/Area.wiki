# Mobile Contributing Guide

This guide provides essential information for contributing to the AREA mobile application.

## Technology Stack

The mobile application is built with the following technologies:

- **Framework**: Flutter 3.x
- **Language**: Dart
- **Architecture**: MVVM (Model-View-ViewModel) + Repository Pattern
- **State Management**: Provider package
- **HTTP Client**: Dio
- **Storage**: FlutterSecureStorage
- **Deep Linking**: app_links, url_launcher
- **Testing**: Flutter test framework

## Architecture Overview

The AREA mobile application follows the **MVVM (Model-View-ViewModel)** architectural pattern combined with the **Repository Pattern**.

This structure ensures a clear separation of concerns:

- **View (Pages/Widgets)**: The pure UI layer, responsible for displaying information and capturing user interactions.
- **ViewModel**: Acts as a bridge between the View and the Repositories. It manages the UI state and executes presentation logic.
- **Repository**: Abstracts the data source. It centralizes business logic and decides whether to fetch data from the API or a local cache.
- **Service**: A low-level layer responsible for a specific task (e.g., performing HTTP calls, managing secure storage).
- **Model**: Simple Dart objects representing data structures (e.g., `AppletModel`, `UserModel`).

State management is primarily handled by the **provider** package, which injects ViewModels and Repositories into the widget tree.

## Core Components

### 1. Entry Point (`main.dart`)

The application's entry point initializes and injects all major dependencies using `MultiProvider`.

- **Injected Services and Repositories**: `ApiService`, `OAuthService`, `AuthRepository`, `ServiceRepository`, and all `ViewModels` (e.g., `LoginViewModel`, `CreateViewModel`).

### 2. Services Layer (`services/`)

This layer handles the raw data received from the backend:

- **`ApiService`**: The core of network communication. It uses **Dio**, manages the base URL, and automatically injects the **session_cookie** (authentication token) via an interceptor.
- **`OAuthService`**: Manages the mobile-specific OAuth flow (using **url_launcher** and **app_links** for deep links) and securely stores tokens in **FlutterSecureStorage**.
- **`ApiUrlService`**: A utility service used to store and retrieve the custom API URL.

### 3. Repositories Layer (`repositories/`)

This layer contains the business logic and acts as the intermediary:

> [!NOTE]
> All server errors, such as 404 or 500, are caught and handled in this layer.

- **`AuthRepository`**: Manages the logic for signing in (`loginWithEmailPassword`) and signing up (`register`).
- **`ServiceRepository`**: Handles the majority of "business" API interactions (fetching, creating, updating Applets, services, etc.).

### 4. ViewModels Layer (`viewmodels/`)

ViewModels extend `ChangeNotifier` and manage the user interface state:

- `LoginViewModel`: Manages the state of the login page.
- `MyAppletViewModel`: Manages the state of the user's areas ("My Areas").
- `CreateViewModel`: Manages the state for creating/editing an Applet.
- `ProfileViewModel`: Manages user information and the linking of OAuth accounts.

### 5. Views (Pages) (`pages/`)

These are the visual components of the application, utilizing `Consumer` or `context.watch<MyViewModel>()` to react to state changes.

> [!IMPORTANT]
> The View layer should never contain business logic; its sole purpose is to display information.

## Login Feature Example

Here is how the architecture layers collaborate during a user login process:

| Layer | Component | Responsibility / Action Flow |
| :--- | :--- | :--- |
| **View** | `LoginPage` | 1. Captures user input (email/password). 2. Calls `viewModel.signIn(...)` when the login button is pressed. 3. Observes `viewModel.isLoading` to show a loading spinner. 4. Observes `viewModel.errorMessage` to display error messages. |
| **ViewModel** | `LoginViewModel` | 5. Sets `isLoading = true` and calls `notifyListeners()`. 6. Calls `authRepository.login(...)`. 7. Receives the result (success or error). 8. Sets `isLoading = false` and updates `errorMessage` if needed, then calls `notifyListeners()`. |
| **Repository** | `AuthRepository` | 9. Centralizes business logic (e.g., validation, decision to use API or cache). 10. Calls `apiService.post('/auth/login')`. 11. Catches API errors (e.g., 401 Unauthorized) and transforms them into application-specific exceptions. |
| **Service** | `ApiService` | 12. Executes the raw HTTP POST request to the backend. 13. On success, extracts and handles the authentication token (`session_cookie`). |

## Getting Started

### Prerequisites

- Flutter SDK (3.0 or higher recommended)
- Dart SDK
- Android Studio or Xcode (for mobile development)
- AREA backend running locally

### Installation

1. Navigate to the mobile directory:

```bash
cd mobile
```

2. Install dependencies:

```bash
flutter pub get
```

3. Set up environment variables:

> [!IMPORTANT]
> The mobile app requires a running backend instance. Start the backend using Docker from the repo root.

### Development

Start the development server (from repo root):

```bash
docker compose -f docker-compose.dev.yml up --build
```

Launch the mobile app on your device or emulator:

```bash
cd mobile
adb reverse tcp:8081 tcp:8081 && adb reverse tcp:8080 tcp:8080 # reverse proxy to access frontend within your mobile (for oauth)
flutter run --dart-define API_URL=http://localhost:8080 # API_URL can be anything as long as it leads to a correct backend ip
```

> [!NOTE]
> The development app includes hot reload for faster development cycles.

## Code Standards

### Dart Style

The project follows standard Dart and Flutter conventions:

- Effective Dart style guidelines
- Proper use of const constructors
- Descriptive variable and function names
- Documentation comments for public APIs

### Project Organization

- **Models**: Data classes using Dart class syntax
- **ViewModels**: State management using ChangeNotifier
- **Repositories**: Business logic and API orchestration
- **Services**: Low-level utilities and API clients
- **Pages**: UI screens organized by feature

### Testing

Write tests for ViewModels, Repositories, and Widgets:

```bash
flutter test
```

Test files should be placed in the `test/` directory, mirroring the structure of `lib/`.

> [!WARNING]
> All tests must pass before submitting a pull request. The CI pipeline will automatically run tests on your changes.

## Widget Development

### Creating New Pages

When creating new pages:

1. Create the page file in `pages/`
2. Define the page widget with proper state management
3. Use ViewModels for business logic via Provider
4. Implement proper error handling and loading states
5. Ensure responsive design for different screen sizes

Example page structure:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../viewmodels/my_viewmodel.dart';

class MyPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final viewModel = context.watch<MyViewModel>();
    
    return Scaffold(
      appBar: AppBar(title: Text('My Page')),
      body: viewModel.isLoading
          ? Center(child: CircularProgressIndicator())
          : ListView(
              children: viewModel.items.map((item) => 
                ListTile(title: Text(item.name))
              ).toList(),
            ),
    );
  }
}
```

### State Management with Provider

Use Provider for dependency injection and state management:

```dart
// In main.dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => MyViewModel()),
    Provider(create: (_) => ApiService()),
  ],
  child: MyApp(),
)

// In widgets
final viewModel = context.watch<MyViewModel>(); // Rebuilds on change
final service = context.read<ApiService>(); // No rebuild
```

> [!TIP]
> Use `context.read` when you don't need to rebuild the widget on state changes, and `context.watch` when you do.

## Working with APIs

### ApiService

All API calls should go through `ApiService`:

```dart
final response = await apiService.get('/api/applets');
final applets = response.data.map((json) => AppletModel.fromJson(json)).toList();
```

The ApiService automatically:
- Adds authentication tokens to requests
- Handles base URL configuration
- Manages request/response interceptors

### Error Handling

Handle errors gracefully in repositories:

```dart
try {
  final response = await _apiService.post('/api/areas', data: areaData);
  return AreaModel.fromJson(response.data);
} on DioException catch (e) {
  if (e.response?.statusCode == 401) {
    throw UnauthorizedException('Please log in again');
  }
  throw ApiException('Failed to create area: ${e.message}');
}
```

## OAuth Integration

### Mobile OAuth Flow

The mobile app uses a specialized OAuth flow with deep links:

1. Launch external browser with OAuth URL
2. User authenticates with provider
3. Provider redirects to backend callback
4. Backend redirects to deep link
5. App receives deep link and extracts token

> [!TIP]
> Refer to [OAuth Mobile Flow](./OAuth-Mobile-Flow.md) for detailed implementation guidance.

### Deep Link Configuration

#### Android

Deep links are configured in `android/app/src/main/AndroidManifest.xml`:

```xml
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="area" />
  <data android:host="oauth-callback" />
</intent-filter>
```

## Building for Production

### Android

Build APK:

```bash
docker compose up --build
```

This will build the apk within a shared volume of the frontend
you can then download the apk at [http://localhost:8081/client.apk](http://localhost:8081/client.apk)

## Docker Support

The mobile application includes Docker configurations:

- `Dockerfile.prod`: Production Docker image for building APK

The frontend's `Dockerfile.prod.deploy` also builds the mobile APK as part of the deployment process.

## Common Tasks

### Adding a New Page

1. Create page file in `pages/`
2. Create or reuse ViewModel if needed
3. Add navigation route
4. Implement UI with proper state management
5. Write widget tests

### Adding a New Model

1. Create model file in `models/`
2. Define data class with properties
3. Add `fromJson` and `toJson` methods if needed
4. Write model tests

### Adding a New Service

1. Create service file in `services/`
2. Define service class with methods
3. Inject service in `main.dart` if using Provider
4. Write service tests

## Best Practices

1. **Separation of Concerns**: Keep Views, ViewModels, and Repositories separate
2. **State Management**: Use Provider consistently throughout the app
3. **Error Handling**: Handle errors at the Repository level and display in Views
4. **Async Operations**: Use async/await properly and show loading states
5. **Null Safety**: Leverage Dart's null safety features
6. **Widget Composition**: Break down complex widgets into smaller, reusable components
7. **Performance**: Use const constructors where possible
8. **Testing**: Write tests for business logic and critical UI flows

## Troubleshooting

### Flutter SDK Issues

If encountering Flutter SDK errors:

1. Update Flutter: `flutter upgrade`
2. Clean build: `flutter clean`
3. Get dependencies: `flutter pub get`
4. Check doctor: `flutter doctor`

### Build Failures

> [!WARNING]
> Dart compilation errors will cause build failures. Run `flutter analyze` to identify and fix issues before building.

### Deep Link Not Working

If OAuth deep links aren't working:

1. Verify AndroidManifest.xml / Info.plist configuration
2. Test deep link manually using adb or xcrun
3. Check that app_links package is properly configured
4. Review backend logs for redirect URLs

### API Connection Issues

If unable to connect to the backend:

1. Verify backend is running and accessible
2. Check API URL configuration in the app
3. Ensure device/emulator can reach the backend (use appropriate IP for emulator)
4. Review network permissions in AndroidManifest.xml

## Getting Help

- Review existing code for patterns and conventions
- Check Flutter documentation for framework-specific questions
- Consult Provider documentation for state management
- Review [OAuth Mobile Flow](./OAuth-Mobile-Flow.md) for authentication issues
- Ask questions in your team's communication channel

## Contributing Workflow

1. Create a feature branch from `main`
2. Make your changes following the code standards
3. Write or update tests as needed
4. Run tests and linting locally
5. Commit your changes with clear commit messages
6. Push your branch and create a pull request
7. Address review feedback

> [!IMPORTANT]
> Ensure your code follows established patterns, passes all tests, and includes appropriate documentation before requesting review.

## Related Documentation

- [OAuth Mobile Flow](./OAuth-Mobile-Flow.md) - Mobile-specific OAuth implementation
- [Architecture](./Architecture.md) - Overall system architecture
- [Troubleshooting](./Troubleshooting.md) - Common issues and solutions
- [Frontend Contributing Guide](./Frontend-Contributing-Guide.md) - Web frontend development
- [Server Contributing Guide](./Server-Contributing-Guide.md) - Backend development
