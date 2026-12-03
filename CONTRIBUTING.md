# Contributing to Spindle

Thank you for contributing to **Spindle**! To maintain long-term code quality, brand consistency, and legal safety across all modules, all contributions must strictly adhere to the following architecture rules and conventions.

---

## 1. Modular Architecture & Package Namespaces

Spindle is partitioned into three discrete layers:

```
:core       -> com.hana.spindle.core.*
               Zero-Android-dependency pure Kotlin library.
               Shared audio DSP constants, AutoEq curves, and canonical glossary constants.

:app-main   -> com.hana.spindle.* (Standard Spindle Flagship)
               Primary modern DAP launcher & player for Android 8.0+ (API 26–35).
               Full Room database, Media3 gapless playback, AudioEffect DSP, skeuomorphic canvas rendering.

:app-lite   -> com.hana.spindle.lite.* (Spindle Lite)
               Ultra-lightweight DAP launcher optimized for vintage/low-RAM hardware (API 19–34).
               Zero-ORM SQLite, raw Stagefright MediaPlayer, zero background allocations.
```

### Module Boundary Rules:
1. **`core` has zero Android SDK dependencies.** Never import `android.*` packages in `:core`.
2. **`app-lite` has strict RAM and API compatibility limits (minSdk 19).** Do not introduce modern AndroidX libraries (Media3, Room, Navigation, Compose) into `app-lite`.
3. **`app-lite` is isolated.** All standard feature requests and improvements default to `app-main` unless `app-lite` is explicitly scoped.

---

## 2. Canonical Class-Naming Rules

1. **Role-First Class Naming:**
   Every class lives in exactly one module and must be named for **what it does**, without gratuitous prefixes or dialect noise.
   - Good: `TrackEntity`, `TrackDao`, `AudioEngine`, `MusicScanner`, `ThemeManager`
   - Bad: `SpindleSongEntity`, `MainAudioEngine`, `SongDbDao`

2. **Skin & Chassis Variant Suffix Pattern:**
   Custom views and renderers tied to a specific hardware chassis or aesthetic skin must follow the `{VariantName}{Role}` convention:
   - Good: `Metal81ChassisView` (`Metal81` variant + `ChassisView` role)
   - Good: `VintageSilverChassisView`, `StudioBlackChassisView`
   - Bad: `Wm2ChassisView` (trademark violation), `RedChassisView` (vague)

3. **`Lite*` Prefix Discipline:**
   Classes within `:app-lite` maintain the explicit `Lite*` prefix (`LiteMainActivity`, `LiteAudioEngine`, `LiteDbHelper`).
   - This convention disambiguates lightweight implementations from full implementations during stack traces and cross-module code reviews.
   - Do **not** mirror this by prefixing flagship classes with `Main*` or `Standard*` — flagship classes reside in the primary package namespace.

---

## 3. Canonical Vocabulary Enforcement

Always consult [docs/GLOSSARY.md](docs/GLOSSARY.md) before naming classes, variables, database columns, or UI string resources.

| Use | Do NOT Use | Context |
|---|---|---|
| `Track` | `Song`, `AudioFile` | Single audio item |
| `Vault` | `Catalog`, `Tape Vault` | Main library browsing screen |
| `Mixtape` | `Playlist` *(in UI)* | User-curated track lists |
| `Favorite` | `Star`, `Rating` (overloaded) | Binary boolean bookmark (`isFavorite`) |
| `Rating` | `Favorite` (overloaded) | 0–5 graded quality score (`rating`) |
| `Chassis` / `Skin` | `Cassette Theme` | Skeuomorphic hardware rendering |

---

## 4. Legal & Trademark Safeguards

Spindle respects third-party intellectual property.
1. **Never use third-party trademarks** (including "Sony", "Walkman", "WM-2", "Walkman Cassette", "SoundAlive", and tape brands or product lines such as "TDK", "Maxell", "BASF", "Denon", "Metal-XR") anywhere in the repository, including code comments, XML layout IDs, drawable assets, test fixtures, and documentation.
2. Pre-commit check:
   ```bash
   git grep -in "walkman" -- . ':!RELEASE_NOTES_*' ':!REMEDIATION_PLAN.md' ':!app-main/lint-baseline.xml'
   git grep -inw "sony" -- . ':!RELEASE_NOTES_*' ':!REMEDIATION_PLAN.md' ':!app-main/lint-baseline.xml'
   git grep -in "wm-2"
   git grep -inwE "tdk|maxell|basf|denon|metal-?xr|extralloy" -- . ':!RELEASE_NOTES_*' ':!REMEDIATION_PLAN.md' ':!app-main/lint-baseline.xml' ':!app-main/src/main/java/com/hana/spindle/util/LegacyPrefsMigration*' ':!app-main/src/test/java/com/hana/spindle/util/LegacyPrefsMigration*'
   ```
   All checks must return zero matches, except:
   - **Historical text:** past release notes, the remediation plan and the lint baseline.
   - **Settings migration:** `util/LegacyPrefsMigration.kt` and its test keep the pre-v1.7.1 preference keys and values so existing users' settings carry over. Never write those strings anywhere new.
   - **Device identification and EQ targets:** naming the maker of a connected USB DAC (`UsbDacManager`), a device's hardware keys, or the headphone model an EQ compensation curve targets (`UserEqPresetManager`) is factual identification, not branding.

---

## 5. Coding Standards & Review Checklist

Before opening a pull request or merging changes:
- [ ] `./gradlew :app-main:testDebugUnitTest` passes.
- [ ] `./gradlew :app-main:lintDebug` passes (no new errors beyond `app-main/lint-baseline.xml`).
- [ ] `./gradlew :app-main:assembleDebug` builds cleanly.
- [ ] For startup, launcher or engine wiring changes: `./gradlew :app-main:connectedDebugAndroidTest` passes on a device or emulator.
- [ ] All new UI strings are externalized in `strings.xml` (no hardcoded English strings in layout XML or Kotlin code).
- [ ] All layout preview placeholders use `tools:text` instead of `android:text`.
- [ ] Any shared constant added is defined in `:core` rather than duplicated across modules.

## 6. CI/CD

- **CI** (`.github/workflows/ci.yml`) runs on every PR and push to `main`:
  - `build-test`: unit tests for `app-main`, `app-lite` and `core`, `app-main` lint (existing findings frozen in `app-main/lint-baseline.xml`, only new errors fail), debug compile of both apps, and a check that no key material is tracked.
  - `startup-smoke`: `:app-main:connectedDebugAndroidTest` on an API 34 emulator (`app-main/src/androidTest/.../StartupSmokeTest.kt`). It boots `SpindleApp.audioEngine` and `MainActivity`, catching startup crashes that unit tests can't see.
- **Merging:** use a merge commit or rebase, not squash, so per-area commits stay readable.
- **Release** (`.github/workflows/release.yml`) runs when a `v*-STUDIO` or `v*-LITE` tag is pushed, or manually (Actions → Release → Run workflow, or `gh workflow run release.yml -f tag=v1.7.2-STUDIO`). Each run releases one edition; push both tags to release both. The tag must match the module's `versionName`:
  - `v<version>-STUDIO` publishes Spindle Standard (signed APK + AAB); `v<version>-LITE` publishes Spindle Lite (signed APK).
  - Notes come from `RELEASE_NOTES_<tag>.md` if present, otherwise they are generated.
  - Artifacts, `SHA256SUMS.txt` and the GitHub Release are produced by the workflow. Never commit binaries.
- **Required repository secrets** (Settings → Secrets and variables → Actions): `SIGNING_KEYSTORE_BASE64` (`base64 -w0 spindle-release.jks`), `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`. The release job refuses to run without them and rejects debug-signed APKs.
  - **Current state:** these secrets are not set, so the workflow can't be used yet. Standard releases since v1.7.0 are built and published from a maintainer machine:
    1. `./gradlew :app-main:assembleRelease :app-main:bundleRelease` with a local `keystore.properties` (never committed).
    2. `apksigner verify --print-certs` must show the HaNa Innovation certificate (SHA-256 `0c16968e…a7dc2`, same as v1.6.0), never "Android Debug".
    3. Smoke-test the minified release APK on a device (launch, play, VU meter).
    4. `gh release create <tag> <apk> <aab> SHA256SUMS.txt --target <full main SHA> --notes-file RELEASE_NOTES_<tag>.md --latest`.
    5. Point `docs/index.html` and `README.md` download links at the new release.
- **Dependabot** opens weekly PRs for Gradle dependencies and GitHub Actions.
- The Studio token **signing private key is not a CI secret** and must stay offline (see `tools/StudioTokenTool.java`).
