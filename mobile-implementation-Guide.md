# 📱 AREA Mobile Project Documentation

## 🗺️ Architecture Overview (Flutter)

The AREA mobile application is built with **Flutter** and follows the **MVVM (Model-View-ViewModel)** architectural pattern combined with the **Repository Pattern**.

This structure ensures a **clear separation of concerns**:

* **View (Pages/Widgets)**: The pure UI layer, responsible for displaying information and capturing user interactions.
* **ViewModel**: Acts as a bridge between the View and the Repositories. It manages the UI state and executes presentation logic.
* **Repository**: Abstracts the data source. It centralizes **business logic** and decides whether to fetch data from the API or a local cache.
* **Service**: A low-level layer responsible for a specific task (e.g., performing HTTP calls, managing secure storage).
* **Model**: Simple Dart objects representing data structures (e.g., `AppletModel`, `UserModel`).

State management is primarily handled by the **`provider`** package, which injects ViewModels and Repositories into the widget tree.

---

## 🏛️ Core Components

### 1. Entry Point (`main.dart`)
The application's entry point initializes and injects all major dependencies using `MultiProvider`.

* **Injected Services and Repositories**: `ApiService`, `OAuthService`, `AuthRepository`, `ServiceRepository`, and all `ViewModels` (e.g., `LoginViewModel`, `CreateViewModel`).

### 2. Services Layer (`services/`)
This layer handles the raw data received from the backend:

* **`ApiService`**: The core of network communication. It uses **`Dio`**, manages the base URL, and automatically injects the **`session_cookie`** (authentication token) via an interceptor.
* **`OAuthService`**: Manages the mobile-specific OAuth flow (using **`url_launcher`** and **`app_links`** for deep links) and securely stores tokens in **`FlutterSecureStorage`**.
* **`ApiUrlService`**: A utility service used to store and retrieve the custom API URL.

### 3. Repositories Layer (`repositories/`)
This layer contains the business logic and acts as the intermediary:

> All server errors, such as **404** or **500**, are caught here.

* **`AuthRepository`**: Manages the logic for signing in (`loginWithEmailPassword`) and signing up (`register`).
* **`ServiceRepository`**: Handles the majority of "business" API interactions (fetching, creating, updating Applets, services, etc.).

### 4. ViewModels Layer (`viewmodels/`)
ViewModels extend `ChangeNotifier` and manage the user interface state:

* `LoginViewModel`: Manages the state of the login page.
* `MyAppletViewModel`: Manages the state of the user's areas ("My Areas").
* `CreateViewModel`: Manages the state for creating/editing an Applet.
* `ProfileViewModel`: Manages user information and the linking of OAuth accounts.

### 5. Views (Pages) (`pages/`)
These are the visual components of the application, utilizing `Consumer` or `context.watch<MyViewModel>()` to react to state changes.

> **Crucially, the View layer should never contain business logic; its sole purpose is to display information.**

---

## 💡 Login Feature Example

Here is how the architecture layers collaborate during a user login process:

| Layer | Component | Responsibility / Action Flow |
| :--- | :--- | :--- |
| **View** | `LoginPage` | 1. Captures user input (email/password). 2. Calls `viewModel.signIn(...)` when the login button is pressed. 3. Observes `viewModel.isLoading` to show a loading spinner. 4. Observes `viewModel.errorMessage` to display error messages. |
| **ViewModel** | `LoginViewModel` | 5. Sets `isLoading = true` and calls `notifyListeners()`. 6. Calls `authRepository.login(...)`. 7. Receives the result (success or error). 8. Sets `isLoading = false` and updates `errorMessage` if needed, then calls `notifyListeners()`. |
| **Repository** | `AuthRepository` | 9. Centralizes business logic (e.g., validation, decision to use API or cache). 10. Calls `apiService.post('/auth/login')`. 11. **Catches API errors** (e.g., 401 Unauthorized) and transforms them into application-specific exceptions. |
| **Service** | `ApiService` | 12. Executes the raw HTTP POST request to the backend. 13. On success, extracts and handles the authentication token (`session_cookie`). |

---

### 🚀 Prerequisite: Local API Setup

To develop features, you must have the **AREA backend** running on your local machine (e.g., at `http://localhost:8080`).

#### 1. Start the Application
Launch the application on your emulator or physical device.

#### 2. Launch the Backend
Start the Docker containers using the following command:

```bash
docker compose -f docker-compose.dev.yml up --build