# Mobile Shop — Android Product Catalog

Mobile Shop is an Android product-catalog application originally developed as a hiring assignment in 2022. It demonstrates traditional Android UI development with XML layouts and Fragments, paginated networking, local favorites, dependency injection and intent-driven UI state.

**Project status:** historical portfolio project. The repository preserves the original implementation and toolchain; it is not a production e-commerce application or a current Android architecture template.

## Features

- Product catalog loaded from a REST API, with page-by-page loading on scroll.
- Product detail screen, displaying API data or a locally saved favorite.
- Adding and removing favorites, persisted in a Room database.
- Favorites list with locally available product details.
- Product images loaded with Glide.
- Loading, error and network-connection status handling in the catalog UI.
- Navigation between catalog, details and favorites screens.

Shopping-cart and purchase-related visual elements do not constitute an implemented checkout or payment flow.

## Architecture

The project uses a single Android application module organized into presentation, ViewModel/state, data and dependency-injection packages. It follows an MVI-inspired intent/state approach rather than a fully separated Clean Architecture implementation.

```mermaid
flowchart TD
    UI[XML layouts and Fragments] -->|UI intents| VM[Screen ViewModels]
    VM -. StateFlow UI state .-> UI
    VM --> NET[API repository]
    VM --> LOCAL[Room repository]
    NET --> RET[Retrofit API service]
    RET --> API[Product catalog API]
    LOCAL --> DAO[Room DAO]
    DAO --> DB[(Local favorites database)]
    HILT[Hilt] -. Provides dependencies .-> VM
```

User interactions are sent through coroutine channels and consumed by the corresponding ViewModel. Mutable state is published to the UI through StateFlow. The data layer separates remote product requests from local favorite persistence.

| Package | Responsibility |
| --- | --- |
| `presentation` | Fragments, activity, list adapters and image-loading abstraction. |
| `domain` | ViewModels, screen intents and UI states. |
| `data/api` | Retrofit interfaces and remote repository. |
| `data/db` | Room entities, DAO, database and local repository. |
| `data/model` | Product API models. |
| `di` | Hilt modules for API, database and image loading. |

### Screen flow

```mermaid
flowchart LR
    A[Product catalog] <--> B[Product details]
    A <--> C[Favorites]
    C <--> B
```

## Technology stack

| Area | Technology |
| --- | --- |
| Language | Kotlin 1.6.21 |
| UI | Android Views, XML, Fragments, View Binding, Material Components |
| State and concurrency | ViewModel, Kotlin Coroutines, Channel, StateFlow |
| Networking | Retrofit 2.9, OkHttp, Gson |
| Local storage | Room 2.4.2 |
| Dependency injection | Dagger Hilt |
| Navigation and images | AndroidX Navigation, Glide |
| Build | Android Gradle Plugin 7.1.3, Gradle 7.2 |

Find dependency versions in the [root Gradle build](build.gradle) and [application Gradle build](app/build.gradle).

## Build and run

The original configuration targets Android SDK 32 and supports Android 6.0 (API 23) and later. For this historical toolchain, use an Android Studio version compatible with AGP 7.1.3, JDK 11 for Gradle and Android SDK platform 32. The project compiles Java/Kotlin bytecode for JVM 1.8.

1. Clone the repository and open its root directory in Android Studio.
2. Configure the Gradle JDK and install Android SDK platform 32.
3. Sync the project using the checked-in wrapper.
4. Build the debug APK:

```bash
./gradlew assembleDebug
```

On Windows, use `gradlew.bat`.

### API configuration

The original catalog API URL is hard-coded in `app/src/main/java/com/stambulo/mobileshop/di/ApiModule.kt`. The original service may no longer be available; its current availability has not been verified. For a reproducible demonstration, provide a compatible mock/test API using synthetic catalog data and configure the URL in a local working copy. The app expects `products` list, pagination and product-detail routes.

The original app enables cleartext traffic and body-level HTTP logging. Use a trusted HTTPS test backend and review the network configuration and logging before running any real-data scenario. No live service is required or recommended as a public demo.

## Testing

The project contains the original template JUnit and instrumented application-context tests. Feature-level automated test coverage and a CI workflow are not currently included.

```bash
./gradlew testDebugUnitTest
./gradlew connectedDebugAndroidTest
```

The second command requires a connected emulator or Android device.

## Engineering retrospective

If this project is modernized, the highest-value improvements would be:

- Externalize the API configuration, use HTTPS and provide a deterministic mock backend.
- Update Gradle, Android Gradle Plugin and dependencies; remove obsolete and duplicated libraries.
- Strengthen error handling, lifecycle-aware state collection and cancellation handling.
- Separate one-time navigation events from durable screen state and simplify pagination.
- Add ViewModel, repository and database tests, then establish reproducible CI checks.

These are planned improvement opportunities, not features already implemented in this snapshot.

## About

An early Android development project by Anatolie Stambulo, documenting practical experience with View-based UI, networking, reactive state and local persistence.

No open-source license is currently specified in this repository.
