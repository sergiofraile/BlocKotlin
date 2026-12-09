# Changelog

All notable changes to the `:bloc` library are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.2.0] — 2026-12-09

### Changed

- **Consumers must compile against Android API 37 (`compileSdk = 37`).** The
  library now depends on Compose UI 1.12 (Compose BOM 2026.04.01 → 2026.09.00),
  whose AAR metadata requires it. `minSdk` stays 26.
- Built with Kotlin 2.4.21 (was 2.3.20). Consumers need Kotlin 2.3 or newer to
  read the library's metadata.
- kotlinx-coroutines 1.10.2 → 1.11.0, kotlinx-serialization 1.10.0 → 1.13.0.
- Build toolchain: Android Gradle Plugin 9.2.0 → 9.5.3, Gradle 9.5.0 → 9.9.3,
  binary-compatibility-validator 0.18.1 → 0.18.2, Gradle Maven Publish plugin
  0.30.0 → 0.37.0. CI uses `actions/setup-java` v6.
- Sample app: navigation-compose 2.9.8 → 2.10.2, material 1.12.0 → 1.14.0.

No public API changes.

---

## [1.1.2] — 2026-09-23

### Changed

- Build toolchain: Android Gradle Plugin 9.1.0 → 9.2.0, Gradle 9.3.1 → 9.5.0.
- Compose BOM 2026.03.01 → 2026.04.01 (the library's `compose-runtime` / `compose-ui`
  dependencies follow the BOM).

- Point the published POM `url` at the documentation site
  (`https://blockotlin.thewalkingpuffin.com`) so Maven Central and mvnrepository
  render a project link with a real favicon / icon.

### Added

- Project banner (`assets/banner.png`) and logo mark, shown in the README and on
  the generated API docs landing page.
- Custom Dokka logo / favicon, plus `favicon.ico` and `apple-touch-icon.png`
  served at the docs site root.
- Landing-page content (`bloc/dokka/MODULE.md`) for the generated API documentation.

---

## [1.1.1] — 2026-08-27

### Fixed

- Register blocs before `content()` in `BlocProvider` so child composables can
  resolve them during first composition.

---

## [1.1.0] — 2026-04-17

### Changed

- Bump Kotlin to 2.3.20, AGP to 9.1.0, Gradle wrapper to 9.3.1.
- Bump Compose BOM to 2026.03.01, Activity Compose to 1.13.0, Coroutines to 1.10.2, Serialization to 1.10.0, Dokka to 2.2.0.
- Migrate `ListDetailPaneScaffoldNavigator` calls (`navigateTo`, `navigateBack`) to suspend-based API with `rememberCoroutineScope`.
- Replace deprecated `content` with `contentKey` in scaffold navigator pane lookups.

### Fixed

- Remove redundant `!!` operators flagged by Kotlin 2.3 smart-cast flow analysis in `CalculatorBloc`.

---

## [1.0.0] — 2026-03-10

> First release published to [Maven Central](https://central.sonatype.com/artifact/io.github.sergiofraile/bloc).

### Added

- `Cubit<S>` — lightweight state emitter driven by direct method calls.
- `Bloc<S, E>` — event-driven state machine with typed event handlers registered via `on<EventType>`.
- `HydratedBloc<S, E>` — `Bloc` subclass with automatic state persistence and restoration using `kotlinx.serialization`.
- `HydratedStorage` interface with `InMemoryStorage` (for tests) and `SharedPreferencesStorage` (Android) implementations.
- `BlocObserver` — global singleton for observing `onCreate`, `onEvent`, `onChange`, `onTransition`, `onError`, and `onClose` lifecycle hooks.
- `EventTransformer` — sealed class controlling handler concurrency: `Sequential`, `Concurrent`, `Droppable`, `Restartable`, `Debounce(duration)`, `Throttle(duration)`.
- `BlocRegistry` — type-safe service locator backing `BlocProvider`.
- Compose integration: `BlocBuilder`, `BlocListener`, `BlocSelector`, `BlocConsumer`, `BlocProvider`.
- Full unit test suite covering `Cubit`, `Bloc`, `HydratedBloc`, `BlocObserver`, `BlocRegistry`, and all `EventTransformer` strategies.
- Sample app (`:app`) with 7 interactive examples: Counter, Stopwatch, Calculator, Heartbeat, Score Board, Formula One, Lorcana.
- Apache 2.0 license.

[Unreleased]: https://github.com/sergiofraile/BlocKotlin/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/sergiofraile/BlocKotlin/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/sergiofraile/BlocKotlin/compare/v.1.1.1...v1.1.2
[1.1.1]: https://github.com/sergiofraile/BlocKotlin/compare/v1.1.0...v.1.1.1
[1.1.0]: https://github.com/sergiofraile/BlocKotlin/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/sergiofraile/BlocKotlin/releases/tag/v1.0.0
