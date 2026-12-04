# Tauri 2 Mobile App Skills

Universal, battle-tested skills for building **any type** of cross-platform mobile application with Tauri 2 — Rust backend, React/TypeScript frontend. Works for dashboards, chat apps, CRUD apps, media tools, utilities, API clients. **Shares 90%+ code with desktop apps.**

## Skills

| Skill | Triggers | Purpose |
|-------|----------|---------|
| **[tauri-mobile](skills/tauri-mobile/)** | `mobile`, `tauri mobile`, `android`, `ios` | Complete Tauri 2 mobile reference — Android & iOS with shared desktop codebase |

## What Types of Apps?

| Type | Android | iOS | Key Features |
|------|---------|-----|-------------|
| **Dashboard** | ✅ | ✅ | Swipeable charts, pull-to-refresh, real-time data |
| **Chat / AI** | ✅ | ✅ | SSE streaming, native keyboard, push notifications |
| **CRUD** | ✅ | ✅ | Forms, offline-first SQLite sync, search |
| **Media** | ✅ | ✅ | Camera/microphone via plugins, gallery access |
| **Utility** | ✅ | ✅ | Biometric auth, haptics, local notifications |
| **API Client** | ✅ | ✅ | Certificate pinning, secure storage, background sync |
| **CLI Wrapper** | ⚠️ | ⚠️ | Limited shell access |
| **Dev Tool** | ❌ | ❌ | Not suitable for mobile |

## What's Inside

### Rust Backend (Shared with Desktop)
- Tauri commands with `#[tauri::command]` — **identical to desktop**
- Custom error types and Result propagation
- SQLite database with WAL mode — **works on all platforms**
- Secure config storage: Android Keystore / iOS Keychain / Windows Credential Manager / Linux Secret Service
- Mobile-specific commands: permissions, biometric, haptics, push notifications, device info, safe area

### React Frontend (Mobile-First)
- `usePlatform` / `useSafeArea` / `useHaptics` / `usePermissions` hooks
- Zustand state management (shared with desktop)
- SSE streaming with real-time chunks
- Platform-adaptive components: Button (touch targets), Input (native keyboards), Modal (bottom sheet/dialog)
- Dark theme with Tailwind CSS (mobile-first responsive)

### Security
- CSP configuration, IPC permissions (mobile.json capabilities)
- OS-level secure storage (no plaintext keys)
- Certificate pinning, biometric authentication
- Runtime permission requests with rationale

### Testing
- Rust unit tests with mobile targets
- Vitest + Testing Library
- Real device testing checklist (not just emulators)

### CI/CD — Complete Matrix Build
| Platform | Runner | System Deps | Artifacts |
|----------|--------|-------------|-----------|
| **Android** | `ubuntu-22.04` | Android SDK 34, NDK r26c | Debug APK, Release AAB |
| **iOS** | `macos-14` | Xcode 15, CocoaPods | Debug/Release IPA |
| **Linux** | `ubuntu-22.04` | webkit2gtk + 4 deps | AppImage + deb |
| **macOS** | `macos-14` | None (WebKit native) | DMG |
| **Windows** | `windows-latest` | ffmpeg (if media) | NSIS + MSI |

### Store Publishing (Automated)
- **Google Play**: AAB upload via `r0adkll/upload-google-play`
- **App Store**: IPA upload via `xcrun altool` / App Store Connect API

## Cross-Platform Code Sharing

```
YourApp/
├── src/                          # 100% shared React + TypeScript
│   ├── components/ui/            # Platform-adaptive (Button, Input, Modal, etc.)
│   ├── hooks/                    # usePlatform, useSafeArea, useHaptics, usePermissions
│   ├── store/                    # Zustand (works everywhere)
│   └── lib/                      # API, storage abstraction
├── src-tauri/
│   ├── src/
│   │   ├── lib.rs                # **SHARED** — all Tauri commands here
│   │   ├── mobile.rs             # Mobile-only commands
│   │   └── database.rs           # SQLite (shared)
│   ├── capabilities/
│   │   ├── default.json          # Desktop permissions
│   │   └── mobile.json           # Mobile permissions (camera, mic, location, etc.)
│   ├── gen/android/              # Auto-generated Gradle project
│   ├── gen/ios/                  # Auto-generated Xcode project
│   └── tauri.conf.json           # **UNIFIED** config for all 5 platforms
└── .github/workflows/
    ├── build-mobile.yml          # Android + iOS + Desktop matrix
    └── release.yml               # Auto-release to stores
```

## Quick Start

### Prerequisites
```bash
# Rust targets
rustup target add \
  aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android \
  aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim

# Android: Android Studio + SDK 34 + NDK r26c
# iOS: macOS + Xcode 15+

# Tauri CLI
cargo install tauri-cli --version "^2.0"

# Initialize in existing Tauri project
npm run tauri mobile init
# OR create new:
npm create tauri-app@latest -- --mobile
```

### GitHub Actions Secrets
```bash
# Android
ANDROID_KEYSTORE_BASE64
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_ALIAS
ANDROID_KEY_PASSWORD

# iOS
APPLE_TEAM_ID
APPLE_CERTIFICATE_BASE64
APPLE_CERTIFICATE_PASSWORD
APPLE_PROVISION_PROFILE_BASE64
APP_STORE_CONNECT_API_KEY_ID
APP_STORE_CONNECT_API_ISSUER_ID
APP_STORE_CONNECT_API_KEY_BASE64
```

## Key Differences: Desktop vs Mobile

| Feature | Desktop | Android | iOS |
|---------|---------|---------|-----|
| **Window** | Multiple, resizable | Single Activity | Single Window |
| **Tray/Menu** | ✅ System tray | ❌ (notifications) | ❌ (Control Center) |
| **File System** | Full access | Scoped Storage | Sandbox |
| **Sidecar** | ✅ Python/Rust | ❌ | ❌ |
| **Background** | ✅ Daemon | ⚠️ Foreground Service | ⚠️ Background Modes |
| **Biometric** | ❌ | ✅ Fingerprint/Face | ✅ Face ID/Touch ID |
| **Haptics** | ❌ | ✅ Vibrator | ✅ Taptic Engine |
| **Safe Area** | N/A | Gesture bar | Notch/Dynamic Island |
| **Auto-Update** | ✅ Built-in | ❌ Play Store | ❌ App Store |
| **Push** | ❌ | ✅ FCM | ✅ APNs |

## Reference Files (Coming Soon)

| File | Topic |
|------|-------|
| `mobile-react-patterns.md` | Platform-adaptive components, hooks, safe area |
| `mobile-rust-patterns.md` | Shared commands, secure storage, JNI/Swift bridges |
| `android-build-patterns.md` | Gradle, signing, ProGuard, Hermes |
| `ios-build-patterns.md` | Xcode, CocoaPods, codesign, entitlements |
| `mobile-ci-cd-patterns.md` | Matrix build, store upload, TestFlight/Play Console |
| `mobile-testing-patterns.md` | Real device testing, emulators, E2E |
| `mobile-permissions.md` | Runtime permissions, rationale, biometric |

## Tech Stack

- **Backend**: Rust + Tauri 2
- **Frontend**: React + TypeScript + Vite + Tailwind CSS
- **State**: Zustand
- **Database**: SQLite (rusqlite)
- **CI/CD**: GitHub Actions (5-platform matrix)
- **Platforms**: Android, iOS, Windows, macOS, Linux

## License

Apache-2.0

## Built by

[PeDitX](https://github.com/peditx)

## Related

- [tauri-skills](https://github.com/peditx/tauri-skills) — Desktop skills (tauri-desktop-apps, tauri-desktop-builder, tauri-desktop-client)