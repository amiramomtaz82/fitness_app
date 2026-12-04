# fitness_app

[![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%5E3.12.0-teal?logo=dart)](https://dart.dev)

fitness_app is a Flutter fitness application for workout and exercise browsing, meal and nutrition details, and AI-assisted coaching. Users can sign up and log in, go through onboarding, browse exercises and muscle groups, explore meals and nutrition details, chat with the smart coach, and manage their profile.

## Features

- **Authentication** — Email/password login and multi-step registration, plus social sign-in with Google and Facebook. Includes the forgot-password flow (reset code by email, OTP verification, new password, resend). The access token is stored in `flutter_secure_storage` and attached to API requests via the auth interceptor; logout clears the session.

- **Onboarding** — Three onboarding pages with illustrations, titles and descriptions; supports skip, next and back navigation, ending in the login flow.

- **Splash** — Animated app logo screen that transitions to the onboarding screen.

- **Home** — Main screen shown after login, built by `HomeViewModel`: header, categories, recommendations, upcoming workouts, meal categories and popular trainings.

- **Exercise & Workouts** — Exercise catalog browsing (muscle groups, muscles, difficulty levels, random muscles), an exercise details screen with YouTube video playback, popular training groups and training exercises, and the Workouts tab with a muscle-group grid that opens exercise details.

- **Nutrition & Meals** — Browse meal categories and meals served by the MealDB API, open a meal details screen (nutrition info, ingredients, media), and browse food recommendations.

- **Smart Coach** — AI fitness coach chat powered by Gemini, with a welcome screen, chat view, previous conversations, tool-assisted exercise and meal search from the catalog, token usage limit handling and retry.

- **Profile & Settings** — View and edit profile, pick and upload profile photo, change password, logout, language toggle (English/Arabic), and static web pages (security, privacy policy, help) opened in a webview.

## Tech Stack

| Area | Packages |
|---|---|
| Framework | Flutter (Dart SDK `^3.12.2`) |
| State management | `flutter_bloc`, `equatable` |
| Dependency injection | `get_it`, `injectable` (+ `injectable_generator`) |
| Networking | `dio`, `retrofit`, `pretty_dio_logger`, `json_annotation` |
| Local storage | `flutter_secure_storage`, `shared_preferences`, `sqflite`, `path` |
| Routing | `go_router` |
| Code generation | `build_runner`, `retrofit_generator`, `json_serializable`, `injectable_generator` |
| Localization | `easy_localization` (+ generated `locale_keys.g.dart`) |
| Fonts / assets | `flutter_native_splash`, `flutter_launcher_icons`, `flutter_svg`, bundled assets (`assets/images`, `assets/translations`, `assets/database`) |
| Utilities | `flutter_screenutil`, `pinput`, `uuid`, `image_picker`, `url_launcher`, `flutter_dotenv`, `youtube_player_iframe`, `webview_flutter`, `molten_navigationbar_flutter`, `cupertino_icons` |
| Testing | `flutter_test`, `bloc_test`, `mockito`, `mocktail`, `fake_async` |

## Architecture

The app follows a feature-first Clean Architecture layout. Each feature under `lib/features/<feature>` is split into three layers:

- **Data** — Retrofit/Dio API clients (`AuthClient`, `ChatApiClient`, `ExerciseApiClient`, `FoodApiClient`, `ProfileClient`), DTOs generated with `json_serializable`, data sources (remote via Dio/Retrofit, local via secure storage/sqflite/Firestore), mappers and repository implementations. Repository implementations wrap calls in the sealed `BaseResponse<T>` (`SuccessResponse` / `ErrorResponse`) via `safeCall` and map errors to sealed `Failure` types (`ServerFailure`, `NetworkFailure`, `UnauthorizedFailure`, `ValidationFailure`, ...).

- **Domain** — Framework-free entities, repository interfaces and thin use cases (for example `LoginUseCase`, `SendSmartCoachMessageUseCase`).

- **Presentation** — Screens and view models built on `BaseCubit` with sealed intents; states are `Equatable` (some use the shared `Resource<T>` with `ApiStatus`), and UI events (navigation, error/success snackbars) are emitted through the cubit event stream and handled by the `UiEventMixin`.

Shared code lives in `lib/core/` (base, base_response, constants/contants, di, error, interceptors, local, mixin, resource, secure_storage, theme, validation, widgets, youtube) and `lib/app/` (routes, bottom bar).

## Project Structure

```text
lib/
├── main.dart                        # entry point: Firebase init, DI, localization, splash
├── firebase_options.dart            # generated Firebase options
├── app/
│   ├── app_routes.dart              # GoRouter setup (shell routes, food meal redirect)
│   ├── routes_names.dart            # route name constants
│   └── bottom_bar/                  # floating bottom navigation shell
├── core/
│   ├── base/                        # BaseCubit, BaseUiEvent, CubitMessage
│   ├── base_response/               # BaseResponse<T>, Success/ErrorResponse, safeCall
│   ├── constants/                   # catalog database constants
│   ├── contants/                    # app assets, language, prompts, Gemini/Ollama constants, registration options, upload constraints, web pages, endpoints
│   ├── di/                           # get_it + injectable modules (dio, auth, chat, exercise, food, profile, register, storage)
│   ├── error/                        # failures, exceptions, error handler, failure message mapper
│   ├── interceptors/                # auth, Gemini, Ollama, JSON content, locale, mock
│   ├── local/                       # locale state, preferences, local service, DBs asset installer
│   ├── mixin/                        # UI event handler mixin
│   ├── resource/                     # Resource<T> / ApiStatus
│   ├── secure_storage/              # SecureStorage wrapper
│   ├── theme/                        # app theme, colors, text styles, context extension
│   ├── validation/                   # form validators, errors, mapper
│   ├── widgets/                      # shared widgets (scaffolds, buttons, form fields, youtube, webview, ...)
│   └── youtube/                      # YouTube player helpers
├── generated/
│   └── locale_keys.g.dart           # generated by easy_localization
└── features/
    ├── auth/
    │   ├── data/                     # client, data_source, models, mapper, repo_imp
    │   ├── domain/                   # entities, repo, use_cases
    │   └── presentation/             # login, register, forget_password
    ├── chat/
    │   ├── data/                     # client, data_source, models, repo_imp
    │   ├── domain/                   # entities, repo, use_cases
    │   └── presentation/             # smart coach view + view model
    ├── exercise/
    │   ├── data/                     # api, data_source, models, repo_imp
    │   ├── domain/                   # entities, repo, use_cases
    │   └── presentation/             # home, exercise, exercise_video, popular trainings, workouts
    ├── food/
    │   ├── data/                     # api, data_source, mapper, models, repo_imp
    │   ├── domain/                   # entities, repo, use_cases
    │   └── presentation/             # food details, food recommendations
    ├── on_bording/
    │   └── views/                    # onboarding screens
    ├── profile/
    │   ├── data/                     # client, data_source, models, repo_imp
    │   ├── domain/                   # entities, repo, use_cases, services
    │   └── presentation/             # profile, edit profile, change password
    └── splash/
        └── presentation/             # views (splash)
```

## Testing

Tests exist under `test/` and mirror the `lib/` structure — 224 test files in total.

- **Covered** — core utilities (error handler, failures, interceptors, validators, locale, widgets, YouTube helpers, resource), auth (use cases, repositories, data sources, cubits, views), chat, exercise, food, onboarding, profile and splash features, including unit tests for view models with mocked use cases and widget tests for key screens.

- **Not covered** — app bootstrap (`main.dart`), dependency injection setup and GoRouter configuration.

Run the tests:

```bash
flutter test
```

To run a single feature, e.g. profile:

```bash
flutter test test/features/profile
```

Mocks are generated with:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## Getting Started

Prerequisites:

- Flutter SDK (the project targets Dart `^3.12.2`; a recent Flutter 3.x toolchain is required)
- An emulator or device for running the app

Setup:

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

The app loads environment variables from a local `.env` file (see `.env.example`); the Smart Coach requires a `GEMINI_API_KEY`.

## Screenshots

<table>
  <tr>
    <td align="center">
      <img src="screenshots/Chat.png" width="200" height="430"/><br/>
      Chat
    </td>
    <td align="center">
      <img src="screenshots/food.png" width="200" height="430"/><br/>
      Food
    </td>
    <td align="center">
      <img src="screenshots/Home.png" width="200" height="430"/><br/>
      Home
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="screenshots/KG.png" width="200" height="430"/><br/>
      KG
    </td>
    <td align="center">
      <img src="screenshots/Splash.png" width="200" height="430"/><br/>
      Splash
    </td>
  </tr>
</table>
