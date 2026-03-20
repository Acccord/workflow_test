# Android AI Coding Standards (Jetpack Compose)

## 1. Core Tech Stack

- **Language:** 100% Kotlin (Strictly no Java)
- **UI Framework:** Jetpack Compose (Material 3)
- **Architecture:** MVVM (Model-View-ViewModel) + Clean Architecture principles
- **Dependency Injection:** Hilt (Dagger-Hilt)
- **Concurrency:** Kotlin Coroutines & Flow
- **Networking:** Retrofit + OkHttp + Serialization (Kotlinx Serialization)
- **Database:** Room Persistence Library
- **Navigation:** Navigation Compose
- **Dependency Management:** Version Catalog (`libs.versions.toml`)

## 2. Project Structure & Organization

AI must follow this directory structure for all new files（包名以 `workflow_android/project_config.md` 中的配置为准）：

```
app/src/main/java/{包名路径}/
├── data/
│   ├── remote/          # API Interfaces, DTOs
│   ├── local/           # Room Database, DAOs, Entities
│   └── repository/      # Repository Implementations
├── di/                  # Hilt Modules
├── domain/
│   ├── model/           # Domain Models (POJO)
│   └── repository/      # Repository Interfaces
├── ui/
│   ├── theme/           # Color.kt, Type.kt, Theme.kt
│   ├── components/      # Reusable UI Widgets
│   └── screens/         # Feature-based UI (e.g., login/, home/)
│       ├── LoginScreen.kt
│       └── LoginViewModel.kt
└── util/                # Extensions, Helpers
```

## 3. UI & Design Rules (Figma Alignment)

- **Immersive Status Bar:** Use edge-to-edge display globally with a transparent status bar. Apply `enableEdgeToEdge()` and handle content safe areas via `WindowInsets`. Do not use legacy status bar coloring approaches
- **No Hardcoded Values:**
  - Colors must use `MaterialTheme.colorScheme`
  - Dimensions must use `dp` or `sp` via a central `Dimens.kt` or standard Material tokens
- **Strings:** All user-facing text must be defined in `res/values/strings.xml`. Do not hardcode strings in `@Composable` functions
- **Preview:** Every `@Composable` screen/component must include a `@Preview` function with Theme wrapping
- **State Hoisting:** Keep Composables stateless where possible. Pass state down and events (lambdas) up

## 4. Coding Style & Patterns

### ViewModel

- Use `StateFlow` for UI state
- Initialize logic in `init {}` or via explicit `load()` calls
- Never pass a `Context` into a ViewModel

### Result Pattern

Use a `Result<T>` or a custom `Resource<T>` sealed class for API and Database responses to handle `Loading`, `Success`, and `Error` states.

### Naming

| Type | Rule | Example |
|------|------|---------|
| Composables | PascalCase | `PrimaryButton` |
| Functions | camelCase | `onLoginClick` |
| Variables | camelCase | `userName` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |

## 5. Error Handling & Logging

- **Logging:** Use `Log.d("AI_DEBUG", "message")` for critical flow tracking
- **Exception Handling:** Wrap repository calls in `try-catch` blocks and return error states to the UI
- **User Feedback:** Ensure every long-running task has a `CircularProgressIndicator` or similar loading state

## 6. Build & Gradle

- **Compatibility:** 以 `workflow_android/project_config.md` 中的 SDK 配置为准
- **Stability:** When adding dependencies, prefer stable versions from `libs.versions.toml`
- **Incremental Build:** Do not modify `build.gradle` unless necessary for new library integration
