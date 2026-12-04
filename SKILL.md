---
name: tauri-mobile
description: "Tauri 2 universal mobile app development - Android & iOS with Rust backend, React frontend, shared codebase with desktop. Complete CI/CD for Play Store & App Store."
version: 1.0.0
author: PeDitXOS
license: Apache-2.0
platforms: [android, ios, linux, macos, windows]
---

# Tauri 2 Mobile Apps — Universal Reference (Android + iOS)

**Scope:** Complete Tauri 2 mobile app development reference for Android & iOS. Share Rust backend & React frontend with desktop apps. Build APK/AAB for Google Play Store and IPA for Apple App Store.

## Architecture

- **Rust backend** (Tauri 2): Shared `lib.rs` with desktop — same commands, same logic
- **React/TypeScript frontend** (Vite, Tailwind, Zustand) — responsive UI for mobile
- **Platform-specific**: Android (Gradle, Kotlin), iOS (Xcode, Swift)
- **No Python sidecar** — not supported on mobile (use Rust async instead)

## Design Principle

> **Single codebase, platform-adaptive UI.** Share 90%+ logic (Rust + React hooks). Only adapt UI components for touch/screen size.

## Supported App Types (Mobile-Optimized)

| Type | Android | iOS | Notes |
|------|---------|-----|-------|
| **Dashboard** | ✅ | ✅ | Swipeable charts, pull-to-refresh |
| **Chat / AI Client** | ✅ | ✅ | Native keyboard handling, push notifications |
| **CRUD App** | ✅ | ✅ | Offline-first with SQLite sync |
| **Media Tool** | ✅ | ✅ | Camera/microphone access via plugins |
| **Utility** | ✅ | ✅ | Background tasks limited (see Caveats) |
| **API Client** | ✅ | ✅ | Certificate pinning, biometric auth |
| **CLI Wrapper** | ⚠️ | ⚠️ | Limited shell access |
| **Dev Tool** | ❌ | ❌ | Not suitable for mobile |

---

## Project Structure (Mobile + Desktop Shared)

```
YourApp/
├── src/                          # Shared React + TypeScript
│   ├── components/
│   │   ├── ui/                   # Platform-adaptive components
│   │   │   ├── Button.tsx        # Touch-friendly, haptic feedback
│   │   │   ├── Input.tsx         # Native keyboard types
│   │   │   ├── List.tsx          # Virtualized, pull-to-refresh
│   │   │   ├── Modal.tsx         # Bottom sheet (mobile) / dialog (desktop)
│   │   │   └── Navigation.tsx    # Tabs (mobile) / sidebar (desktop)
│   │   └── ...
│   ├── hooks/
│   │   ├── usePlatform.ts        # Detect mobile/desktop
│   │   ├── useTauriCommand.ts    # Shared command hook
│   │   ├── useSafeArea.ts        # iOS notch/Android gesture bar
│   │   ├── useHaptics.ts         # Haptic feedback (mobile only)
│   │   └── usePermissions.ts     # Runtime permissions
│   ├── lib/
│   │   ├── api.ts                # Shared API calls
│   │   ├── storage.ts            # SQLite/Keychain/Keystore abstraction
│   │   └── platform.ts           # Platform-specific constants
│   ├── store/                    # Zustand (shared)
│   └── styles.css                # Tailwind + mobile-first responsive
├── src-tauri/
│   ├── src/
│   │   ├── main.rs               # Desktop entry (unchanged)
│   │   ├── lib.rs                # **SHARED** — all Tauri commands here
│   │   ├── mobile.rs             # Mobile-specific commands (permissions, etc.)
│   │   ├── database.rs           # SQLite (shared logic)
│   │   └── ...
│   ├── capabilities/
│   │   ├── default.json          # Desktop permissions
│   │   └── mobile.json           # Mobile permissions (camera, mic, location, etc.)
│   ├── gen/
│   │   ├── android/              # Auto-generated Android project
│   │   │   ├── app/
│   │   │   │   ├── src/main/
│   │   │   │   │   ├── AndroidManifest.xml
│   │   │   │   │   ├── java/.../MainActivity.kt
│   │   │   │   │   └── res/
│   │   │   │   └── build.gradle.kts
│   │   │   ├── gradle/
│   │   │   │   └── libs.versions.toml
│   │   │   ├── build.gradle.kts
│   │   │   └── settings.gradle.kts
│   │   └── ios/                  # Auto-generated iOS project
│   │       ├── YourApp.xcodeproj/
│   │       ├── YourApp/
│   │       │   ├── Info.plist
│   │       │   ├── AppDelegate.swift
│   │       │   └── Resources/
│   │       └── Podfile
│   ├── Cargo.toml
│   ├── tauri.conf.json           # **UNIFIED** config for all platforms
│   └── build.rs                  # Build-time config (icons, versions)
├── .github/workflows/
│   ├── build-mobile.yml          # Android APK/AAB + iOS IPA
│   └── release.yml               # Auto-release to stores
└── README.md
```

---

## Tauri Mobile Setup (One-Time)

### Prerequisites

```bash
# 1. Install Rust targets for mobile
rustup target add \
  aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android \
  aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim

# 2. Android: Install Android Studio + SDK + NDK
#    - Android SDK: cmdline-tools, platform-tools, build-tools 34.0.0
#    - NDK: 26.x (via SDK Manager)
#    - Set ANDROID_HOME, ANDROID_NDK_HOME

# 3. iOS: macOS only — Xcode 15+, iOS 17+ SDK
#    - xcode-select --install
#    - rustup toolchain install stable-aarch64-apple-ios

# 4. Tauri CLI
cargo install tauri-cli --version "^2.0"

# 5. Initialize mobile in existing Tauri project
cd YourApp
npm run tauri mobile init
# OR create new:
npm create tauri-app@latest -- --mobile
```

### Environment Variables (CI/CD)

```bash
# GitHub Actions secrets needed:
ANDROID_KEYSTORE_BASE64          # Base64-encoded .jks/.keystore
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_ALIAS
ANDROID_KEY_PASSWORD
APPLE_TEAM_ID                    # e.g., ABC123XYZ
APPLE_CERTIFICATE_BASE64         # Base64-encoded .p12
APPLE_CERTIFICATE_PASSWORD
APPLE_PROVISION_PROFILE_BASE64   # Base64-encoded .mobileprovision
APP_STORE_CONNECT_API_KEY_ID     # App Store Connect API key
APP_STORE_CONNECT_API_ISSUER_ID
APP_STORE_CONNECT_API_KEY_BASE64
```

---

## Unified `tauri.conf.json` (All Platforms)

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "YourApp",
  "version": "1.0.0",
  "identifier": "com.peditx.yourapp",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:1420",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [
      {
        "title": "YourApp",
        "width": 1200,
        "height": 800,
        "minWidth": 800,
        "minHeight": 600
      }
    ],
    "security": {
      "csp": "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https: wss:;"
    }
  },
  "bundle": {
    "active": true,
    "targets": "all",
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/128x128@2x.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ],
    "android": {
      "minSdkVersion": 24,
      "compileSdkVersion": 34,
      "targetSdkVersion": 34,
      "versionCode": 1,
      "versionName": "1.0.0",
      "signingConfig": {
        "keystorePath": "../keystore/release.keystore",
        "keyAlias": "release",
        "storePassword": "env:ANDROID_KEYSTORE_PASSWORD",
        "keyPassword": "env:ANDROID_KEY_PASSWORD"
      },
      "permissions": [
        "INTERNET",
        "ACCESS_NETWORK_STATE",
        "CAMERA",
        "RECORD_AUDIO",
        "READ_EXTERNAL_STORAGE",
        "WRITE_EXTERNAL_STORAGE",
        "VIBRATE",
        "WAKE_LOCK",
        "FOREGROUND_SERVICE",
        "POST_NOTIFICATIONS"
      ],
      "features": [
        { "name": "android.hardware.camera", "required": false },
        { "name": "android.hardware.microphone", "required": false }
      ]
    },
    "ios": {
      "minimumSystemVersion": "17.0",
      "deploymentTarget": "17.0",
      "signingIdentity": "Apple Development",
      "provisioningProfile": "env:APPLE_PROVISION_PROFILE_PATH",
      "teamId": "env:APPLE_TEAM_ID",
      "infoPlist": {
        "NSCameraUsageDescription": "This app needs camera access for ...",
        "NSMicrophoneUsageDescription": "This app needs microphone access for ...",
        "NSLocationWhenInUseUsageDescription": "This app needs location for ...",
        "NSPhotoLibraryUsageDescription": "This app needs photo library access for ...",
        "UIBackgroundModes": ["remote-notification"],
        "ITSAppUsesNonExemptEncryption": false
      }
    },
    "macOS": {
      "minimumSystemVersion": "13.0",
      "entitlements": "entitlements.plist"
    },
    "windows": {
      "certificateThumbprint": "env:WINDOWS_CERT_THUMBPRINT",
      "digestAlgorithm": "sha256",
      "timestampUrl": "http://timestamp.digicert.com"
    }
  },
  "plugins": {
    "fs": { "scope": { "allowed": ["$APPDATA/*", "$DOWNLOAD/*"] } },
    "http": { "scope": { "allowed": ["https://api.yourapp.com/*"] } },
    "notification": { "enabled": true },
    "local-notification": { "enabled": true },
    "biometric": { "enabled": true },
    "geolocation": { "enabled": true },
    "camera": { "enabled": true },
    "clipboard": { "enabled": true },
    "share": { "enabled": true },
    "deep-link": { "enabled": true, "schemes": ["yourapp"] }
  }
}
```

---

## Shared Rust Commands (`src-tauri/src/lib.rs`)

```rust
// src-tauri/src/lib.rs — SHARED between desktop & mobile

use tauri::{
    command, AppHandle, Manager, Runtime, State, Emitter,
    plugin::{Builder, TauriPlugin},
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;

// ──────────────────────────────────────────────
// Shared Types
// ──────────────────────────────────────────────

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct ApiConfig {
    pub base_url: String,
    pub api_key: String,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ChatMessage {
    pub role: String,
    pub content: String,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ChatResponse {
    pub content: String,
    pub model: String,
    pub usage: Option<Usage>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct Usage {
    pub prompt_tokens: u32,
    pub completion_tokens: u32,
    pub total_tokens: u32,
}

// ──────────────────────────────────────────────
// Database (SQLite — works on all platforms)
// ──────────────────────────────────────────────

pub struct Database {
    conn: Arc<Mutex<rusqlite::Connection>>,
}

impl Database {
    pub fn new(app: &AppHandle) -> Result<Self, String> {
        let path = app.path().app_data_dir()
            .map_err(|e| e.to_string())?
            .join("app.db");
        
        let conn = rusqlite::Connection::open(&path)
            .map_err(|e| e.to_string())?;
        
        conn.execute_batch(
            "PRAGMA journal_mode=WAL;
             CREATE TABLE IF NOT EXISTS messages (
                 id INTEGER PRIMARY KEY,
                 role TEXT NOT NULL,
                 content TEXT NOT NULL,
                 created_at DATETIME DEFAULT CURRENT_TIMESTAMP
             );
             CREATE TABLE IF NOT EXISTS settings (
                 key TEXT PRIMARY KEY,
                 value TEXT NOT NULL
             );"
        ).map_err(|e| e.to_string())?;

        Ok(Self { conn: Arc::new(Mutex::new(conn)) })
    }

    pub async fn save_message(&self, role: &str, content: &str) -> Result<(), String> {
        let conn = self.conn.lock().await;
        conn.execute(
            "INSERT INTO messages (role, content) VALUES (?1, ?2)",
            rusqlite::params![role, content]
        ).map_err(|e| e.to_string())?;
        Ok(())
    }

    pub async fn get_messages(&self, limit: u32) -> Result<Vec<ChatMessage>, String> {
        let conn = self.conn.lock().await;
        let mut stmt = conn.prepare(
            "SELECT role, content FROM messages ORDER BY created_at DESC LIMIT ?1"
        ).map_err(|e| e.to_string())?;
        
        let rows = stmt.query_map(rusqlite::params![limit], |row| {
            Ok(ChatMessage {
                role: row.get(0)?,
                content: row.get(1)?,
            })
        }).map_err(|e| e.to_string())?;

        let mut msgs = Vec::new();
        for row in rows {
            msgs.push(row.map_err(|e| e.to_string())?);
        }
        msgs.reverse();
        Ok(msgs)
    }
}

// ──────────────────────────────────────────────
// HTTP Client (reqwest — works on all platforms)
// ──────────────────────────────────────────────

pub struct ApiClient {
    client: reqwest::Client,
    config: ApiConfig,
}

impl ApiClient {
    pub fn new(config: ApiConfig) -> Result<Self, String> {
        let client = reqwest::Client::builder()
            .timeout(std::time::Duration::from_secs(30))
            .build()
            .map_err(|e| e.to_string())?;
        Ok(Self { client, config })
    }

    pub async fn health_check(&self) -> Result<bool, String> {
        let resp = self.client
            .get(format!("{}/health", self.config.base_url.trim_end_matches('/')))
            .send()
            .await
            .map_err(|e| e.to_string())?;
        Ok(resp.status().is_success())
    }

    pub async fn chat(&self, messages: Vec<ChatMessage>) -> Result<ChatResponse, String> {
        let url = format!("{}/v1/chat/completions", self.config.base_url.trim_end_matches('/'));
        
        let resp = self.client
            .post(&url)
            .header("Authorization", format!("Bearer {}", self.config.api_key))
            .header("Content-Type", "application/json")
            .json(&serde_json::json!({
                "model": "default",
                "messages": messages,
                "stream": false
            }))
            .send()
            .await
            .map_err(|e| e.to_string())?;

        if !resp.status().is_success() {
            return Err(format!("HTTP {}", resp.status()));
        }

        let data: serde_json::Value = resp.json().await.map_err(|e| e.to_string())?;
        
        Ok(ChatResponse {
            content: data["choices"][0]["message"]["content"]
                .as_str()
                .unwrap_or("")
                .to_string(),
            model: data["model"].as_str().unwrap_or("default").to_string(),
            usage: data["usage"].as_ref().and_then(|u| serde_json::from_value(u.clone()).ok()),
        })
    }

    /// Streaming — emits `chat-chunk` events via Tauri
    pub async fn stream_chat(
        &self,
        messages: Vec<ChatMessage>,
        app: &AppHandle,
    ) -> Result<String, String> {
        let url = format!("{}/v1/chat/completions", self.config.base_url.trim_end_matches('/'));
        
        let resp = self.client
            .post(&url)
            .header("Authorization", format!("Bearer {}", self.config.api_key))
            .header("Content-Type", "application/json")
            .json(&serde_json::json!({
                "model": "default",
                "messages": messages,
                "stream": true
            }))
            .send()
            .await
            .map_err(|e| e.to_string())?;

        let mut full = String::new();
        let mut buf = String::new();
        let mut stream = resp.bytes_stream();

        use futures_util::StreamExt;
        while let Some(chunk) = stream.next().await {
            let chunk = chunk.map_err(|e| e.to_string())?;
            buf.push_str(&String::from_utf8_lossy(&chunk));
            
            while let Some(pos) = buf.find('\n') {
                let line = buf[..pos].to_string();
                buf = buf[pos + 1..].to_string();
                
                if line.starts_with("data: ") {
                    let data = &line[6..];
                    if data == "[DONE]" {
                        return Ok(full);
                    }
                    if let Ok(p) = serde_json::from_str::<serde_json::Value>(data) {
                        if let Some(c) = p["choices"][0]["delta"]["content"].as_str() {
                            full.push_str(c);
                            app.emit("chat-chunk", c).ok();
                        }
                    }
                }
            }
        }
        Ok(full)
    }
}

// ──────────────────────────────────────────────
// Tauri Commands (SHARED)
// ──────────────────────────────────────────────

#[command]
async fn greet(name: String) -> Result<String, String> {
    Ok(format!("Hello, {name}!"))
}

#[command]
async fn get_config(state: State<'_, Arc<Mutex<Option<ApiConfig>>>>) -> Result<Option<ApiConfig>, String> {
    Ok(state.lock().await.clone())
}

#[command]
async fn set_config(
    config: ApiConfig,
    state: State<'_, Arc<Mutex<Option<ApiConfig>>>>,
    app: AppHandle,
) -> Result<(), String> {
    // Validate connection
    let client = ApiClient::new(config.clone())?;
    client.health_check().await.map_err(|_| "Cannot reach API".to_string())?;
    
    // Save to secure storage
    save_config_secure(&app, &config).await?;
    *state.lock().await = Some(config);
    Ok(())
}

#[command]
async fn chat(
    messages: Vec<ChatMessage>,
    state: State<'_, Arc<Mutex<Option<ApiConfig>>>>,
    app: AppHandle,
) -> Result<ChatResponse, String> {
    let config = state.lock().await.clone()
        .ok_or("Not configured")?;
    let client = ApiClient::new(config)?;
    let response = client.chat(messages).await?;
    
    // Save to local DB
    if let Some(db) = app.try_state::<Database>() {
        db.save_message("assistant", &response.content).await.ok();
    }
    
    Ok(response)
}

#[command]
async fn stream_chat(
    messages: Vec<ChatMessage>,
    state: State<'_, Arc<Mutex<Option<ApiConfig>>>>,
    app: AppHandle,
) -> Result<String, String> {
    let config = state.lock().await.clone()
        .ok_or("Not configured")?;
    let client = ApiClient::new(config)?;
    client.stream_chat(messages, &app).await
}

#[command]
async fn get_history(
    limit: u32,
    app: AppHandle,
) -> Result<Vec<ChatMessage>, String> {
    let db = app.state::<Database>();
    db.get_messages(limit).await
}

// ──────────────────────────────────────────────
// Secure Config Storage (Keychain/Keystore/Windows Credential Manager)
// ──────────────────────────────────────────────

async fn save_config_secure(app: &AppHandle, config: &ApiConfig) -> Result<(), String> {
    #[cfg(target_os = "android")]
    {
        use tauri_plugin_android_keystore::AndroidKeystore;
        let keystore = AndroidKeystore::new(app)?;
        keystore.set("api_config", &serde_json::to_string(config).unwrap())?;
    }
    
    #[cfg(target_os = "ios")]
    {
        use tauri_plugin_ios_keychain::IosKeychain;
        let keychain = IosKeychain::new(app)?;
        keychain.set("api_config", &serde_json::to_string(config).unwrap())?;
    }
    
    #[cfg(not(any(target_os = "android", target_os = "ios")))]
    {
        use keyring::Entry;
        let entry = Entry::new("your-app", "api_config").unwrap();
        entry.set_password(&serde_json::to_string(config).unwrap())?;
    }
    Ok(())
}

async fn load_config_secure(app: &AppHandle) -> Result<Option<ApiConfig>, String> {
    #[cfg(target_os = "android")]
    {
        use tauri_plugin_android_keystore::AndroidKeystore;
        let keystore = AndroidKeystore::new(app)?;
        if let Ok(json) = keystore.get("api_config") {
            return Ok(serde_json::from_str(&json).ok());
        }
    }
    
    #[cfg(target_os = "ios")]
    {
        use tauri_plugin_ios_keychain::IosKeychain;
        let keychain = IosKeychain::new(app)?;
        if let Ok(json) = keychain.get("api_config") {
            return Ok(serde_json::from_str(&json).ok());
        }
    }
    
    #[cfg(not(any(target_os = "android", target_os = "ios")))]
    {
        use keyring::Entry;
        let entry = Entry::new("your-app", "api_config").unwrap();
        if let Ok(json) = entry.get_password() {
            return Ok(serde_json::from_str(&json).ok());
        }
    }
    Ok(None)
}

// ──────────────────────────────────────────────
// Plugin Builder
// ──────────────────────────────────────────────

pub fn init<R: Runtime>() -> TauriPlugin<R> {
    Builder::new("core")
        .invoke_handler(tauri::generate_handler![
            greet,
            get_config,
            set_config,
            chat,
            stream_chat,
            get_history,
        ])
        .setup(|app, _api| {
            // Initialize database
            let db = Database::new(app)?;
            app.manage(db);
            
            // Load secure config
            let config = tauri::async_runtime::block_on(load_config_secure(app))?;
            app.manage(Arc::new(Mutex::new(config)));
            
            Ok(())
        })
        .build()
}
```

---

## Mobile-Specific Commands (`src-tauri/src/mobile.rs`)

```rust
// src-tauri/src/mobile.rs — Mobile-only commands

use tauri::{command, AppHandle, Manager, Runtime};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct PermissionStatus {
    pub granted: bool,
    pub can_request: bool,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct DeviceInfo {
    pub platform: String,
    pub model: String,
    pub os_version: String,
    pub app_version: String,
    pub is_tablet: bool,
    pub has_notch: bool,
    pub safe_area: SafeArea,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct SafeArea {
    pub top: f64,
    pub bottom: f64,
    pub left: f64,
    pub right: f64,
}

// ──────────────────────────────────────────────
// Permissions (Runtime)
// ──────────────────────────────────────────────

#[command]
async fn request_permission(
    permission: String,
    app: AppHandle,
) -> Result<PermissionStatus, String> {
    use tauri::plugin::{PermissionState, PermissionsPluginExt};
    
    let plugin = app.permissions();
    let state = plugin.check_permission(&permission).await
        .map_err(|e| e.to_string())?;
    
    match state {
        PermissionState::Granted => Ok(PermissionStatus { granted: true, can_request: false }),
        PermissionState::Denied => Ok(PermissionStatus { granted: false, can_request: false }),
        PermissionState::Prompt => {
            let result = plugin.request_permission(&permission).await
                .map_err(|e| e.to_string())?;
            Ok(PermissionStatus { 
                granted: matches!(result, PermissionState::Granted), 
                can_request: true 
            })
        }
        PermissionState::PromptWithRationale => {
            // Show rationale UI first, then request
            Ok(PermissionStatus { granted: false, can_request: true })
        }
    }
}

#[command]
async fn check_permission(
    permission: String,
    app: AppHandle,
) -> Result<PermissionStatus, String> {
    use tauri::plugin::{PermissionState, PermissionsPluginExt};
    
    let plugin = app.permissions();
    let state = plugin.check_permission(&permission).await
        .map_err(|e| e.to_string())?;
    
    Ok(PermissionStatus {
        granted: matches!(state, PermissionState::Granted),
        can_request: matches!(state, PermissionState::Prompt | PermissionState::PromptWithRationale),
    })
}

// ──────────────────────────────────────────────
// Device Info & Safe Area
// ──────────────────────────────────────────────

#[command]
async fn get_device_info(app: AppHandle) -> Result<DeviceInfo, String> {
    #[cfg(target_os = "android")]
    {
        use tauri_plugin_android::AndroidExt;
        let activity = app.activity();
        // Get device info via JNI
        Ok(DeviceInfo {
            platform: "android".to_string(),
            model: "Unknown".to_string(), // Get via Build.MODEL
            os_version: "Unknown".to_string(), // Get via Build.VERSION.RELEASE
            app_version: app.package_info().version.to_string(),
            is_tablet: false, // Check via configuration
            has_notch: false,
            safe_area: SafeArea { top: 0., bottom: 0., left: 0., right: 0. },
        })
    }
    
    #[cfg(target_os = "ios")]
    {
        use tauri_plugin_ios::IosExt;
        // Get device info via Swift
        Ok(DeviceInfo {
            platform: "ios".to_string(),
            model: "Unknown".to_string(), // UIDevice.current.model
            os_version: "Unknown".to_string(), // UIDevice.current.systemVersion
            app_version: app.package_info().version.to_string(),
            is_tablet: false, // UIDevice.current.userInterfaceIdiom == .pad
            has_notch: false, // Check safe area insets
            safe_area: SafeArea { top: 44., bottom: 34., left: 0., right: 0. },
        })
    }
    
    #[cfg(not(any(target_os = "android", target_os = "ios")))]
    {
        Ok(DeviceInfo {
            platform: "desktop".to_string(),
            model: "Desktop".to_string(),
            os_version: std::env::consts::OS.to_string(),
            app_version: app.package_info().version.to_string(),
            is_tablet: false,
            has_notch: false,
            safe_area: SafeArea { top: 0., bottom: 0., left: 0., right: 0. },
        })
    }
}

// ──────────────────────────────────────────────
// Haptics (Mobile Only)
// ──────────────────────────────────────────────

#[command]
async fn haptic_feedback(style: String) -> Result<(), String> {
    #[cfg(target_os = "android")]
    {
        // Use Vibrator API
    }
    
    #[cfg(target_os = "ios")]
    {
        // Use UIImpactFeedbackGenerator
    }
    Ok(())
}

// ──────────────────────────────────────────────
// Biometric Auth (Mobile Only)
// ──────────────────────────────────────────────

#[command]
async fn authenticate_biometric(
    reason: String,
    app: AppHandle,
) -> Result<bool, String> {
    #[cfg(target_os = "android")]
    {
        // Use BiometricPrompt
    }
    
    #[cfg(target_os = "ios")]
    {
        // Use LAContext (Face ID / Touch ID)
    }
    
    #[cfg(not(any(target_os = "android", target_os = "ios")))]
    {
        return Err("Biometric auth only available on mobile".to_string());
    }
    Ok(false)
}

// ──────────────────────────────────────────────
// Push Notifications (Mobile Only)
// ──────────────────────────────────────────────

#[command]
async fn register_push_token(app: AppHandle) -> Result<String, String> {
    #[cfg(target_os = "android")]
    {
        // Firebase FCM token
    }
    
    #[cfg(target_os = "ios")]
    {
        // APNs token
    }
    Ok("".to_string())
}

#[command]
async fn setup_push_channel(
    channel_id: String,
    name: String,
    importance: u32,
) -> Result<(), String> {
    #[cfg(target_os = "android")]
    {
        // Create notification channel
    }
    Ok(())
}
```

---

## Mobile Capabilities (`src-tauri/capabilities/mobile.json`)

```json
{
  "$schema": "https://schema.tauri.app/capability",
  "identifier": "mobile-capabilities",
  "description": "Mobile-specific permissions",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "core:window:allow-close",
    "core:window:allow-set-title",
    "fs:default",
    "fs:allow-app-data-read",
    "fs:allow-app-data-write",
    "http:default",
    "http:allow-https",
    "notification:default",
    "notification:allow-send",
    "local-notification:default",
    "local-notification:allow-schedule",
    "biometric:default",
    "biometric:allow-authenticate",
    "geolocation:default",
    "geolocation:allow-get-current-position",
    "geolocation:allow-watch-position",
    "camera:default",
    "camera:allow-capture",
    "clipboard:default",
    "clipboard:allow-read-text",
    "clipboard:allow-write-text",
    "share:default",
    "share:allow-share",
    "deep-link:default",
    "deep-link:allow-open"
  ]
}
```

---

## React Mobile-First Components

### Platform Detection Hook (`src/hooks/usePlatform.ts`)

```typescript
import { useState, useEffect } from 'react';
import { invoke } from '@tauri-apps/api/core';

export type Platform = 'android' | 'ios' | 'desktop';

export interface DeviceInfo {
  platform: Platform;
  model: string;
  osVersion: string;
  appVersion: string;
  isTablet: boolean;
  hasNotch: boolean;
  safeArea: { top: number; bottom: number; left: number; right: number };
}

export function usePlatform() {
  const [deviceInfo, setDeviceInfo] = useState<DeviceInfo | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    invoke<DeviceInfo>('get_device_info')
      .then(setDeviceInfo)
      .catch(console.error)
      .finally(() => setLoading(false));
  }, []);

  const isMobile = deviceInfo?.platform === 'android' || deviceInfo?.platform === 'ios';
  const isAndroid = deviceInfo?.platform === 'android';
  const isIOS = deviceInfo?.platform === 'ios';
  const isTablet = deviceInfo?.isTablet ?? false;

  return { deviceInfo, loading, isMobile, isAndroid, isIOS, isTablet };
}
```

### Safe Area Hook (`src/hooks/useSafeArea.ts`)

```typescript
import { useEffect, useState } from 'react';
import { usePlatform } from './usePlatform';

export function useSafeArea() {
  const { deviceInfo } = usePlatform();
  const [insets, setInsets] = useState({ top: 0, bottom: 0, left: 0, right: 0 });

  useEffect(() => {
    if (deviceInfo) {
      setInsets(deviceInfo.safeArea);
    }
  }, [deviceInfo]);

  // CSS variables for Tailwind
  useEffect(() => {
    const root = document.documentElement;
    root.style.setProperty('--safe-top', `${insets.top}px`);
    root.style.setProperty('--safe-bottom', `${insets.bottom}px`);
    root.style.setProperty('--safe-left', `${insets.left}px`);
    root.style.setProperty('--safe-right', `${insets.right}px`);
  }, [insets]);

  return insets;
}
```

### Haptics Hook (`src/hooks/useHaptics.ts`)

```typescript
import { invoke } from '@tauri-apps/api/core';
import { usePlatform } from './usePlatform';

export type HapticStyle = 'light' | 'medium' | 'heavy' | 'success' | 'warning' | 'error' | 'selection';

export function useHaptics() {
  const { isMobile } = usePlatform();

  const trigger = async (style: HapticStyle = 'light') => {
    if (!isMobile) return;
    try {
      await invoke('haptic_feedback', { style });
    } catch (e) {
      console.warn('Haptics not available:', e);
    }
  };

  return { trigger };
}
```

### Permissions Hook (`src/hooks/usePermissions.ts`)

```typescript
import { useState, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';

export type Permission = 
  | 'camera' | 'microphone' | 'location' | 'photos' 
  | 'contacts' | 'calendar' | 'notifications' | 'biometric';

interface PermissionState {
  granted: boolean;
  canRequest: boolean;
}

export function usePermissions() {
  const [states, setStates] = useState<Record<Permission, PermissionState>>({} as any);

  const check = useCallback(async (permission: Permission) => {
    try {
      const state = await invoke<PermissionState>('check_permission', { permission });
      setStates(prev => ({ ...prev, [permission]: state }));
      return state;
    } catch (e) {
      console.error(`Permission check failed: ${permission}`, e);
      return { granted: false, canRequest: false };
    }
  }, []);

  const request = useCallback(async (permission: Permission) => {
    try {
      const state = await invoke<PermissionState>('request_permission', { permission });
      setStates(prev => ({ ...prev, [permission]: state }));
      return state;
    } catch (e) {
      console.error(`Permission request failed: ${permission}`, e);
      return { granted: false, canRequest: false };
    }
  }, []);

  const ensure = useCallback(async (permission: Permission) => {
    const state = await check(permission);
    if (!state.granted && state.canRequest) {
      return request(permission);
    }
    return state;
  }, [check, request]);

  return { check, request, ensure, states };
}
```

### Platform-Adaptive Components

#### Button (`src/components/ui/Button.tsx`)

```tsx
import { forwardRef, ButtonHTMLAttributes } from 'react';
import { useHaptics } from '../../hooks/useHaptics';
import { usePlatform } from '../../hooks/usePlatform';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg' | 'xl'; // xl = full-width touch target
  haptic?: boolean;
  loading?: boolean;
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ 
    children, 
    variant = 'primary', 
    size = 'md', 
    haptic = true, 
    loading = false,
    className = '', 
    disabled, 
    onClick,
    ...props 
  }, ref) => {
    const { trigger } = useHaptics();
    const { isMobile } = usePlatform();

    const baseStyles = `
      inline-flex items-center justify-center font-medium rounded-xl
      transition-all duration-150 active:scale-[0.98]
      disabled:opacity-50 disabled:cursor-not-allowed
      focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2
    `;

    const variants = {
      primary: 'bg-accent text-white hover:bg-accent/90 focus-visible:ring-accent',
      secondary: 'bg-bg2 text-ink hover:bg-bg3 focus-visible:ring-ink/20',
      outline: 'border border-line bg-transparent hover:bg-bg2 focus-visible:ring-ink/20',
      ghost: 'bg-transparent hover:bg-bg2 focus-visible:ring-ink/20',
      danger: 'bg-red-500 text-white hover:bg-red-600 focus-visible:ring-red-500',
    };

    const sizes = {
      sm: 'px-3 py-1.5 text-sm gap-1.5',
      md: 'px-4 py-2 text-base gap-2',
      lg: 'px-6 py-3 text-lg gap-2.5',
      xl: 'w-full px-6 py-4 text-lg gap-2.5', // Mobile-friendly full-width
    };

    // Mobile: larger touch targets (min 48x48dp)
    const mobileAdjust = isMobile ? 'min-h-[48px] min-w-[48px]' : '';

    const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
      if (haptic && isMobile && !loading && !disabled) {
        trigger('light');
      }
      onClick?.(e);
    };

    return (
      <button
        ref={ref}
        className={`${baseStyles} ${variants[variant]} ${sizes[size]} ${mobileAdjust} ${className}`}
        disabled={disabled || loading}
        onClick={handleClick}
        {...props}
      >
        {loading && (
          <svg className="animate-spin h-4 w-4" viewBox="0 0 24 24">
            <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4" fill="none" />
            <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" />
          </svg>
        )}
        {children}
      </button>
    );
  }
);

Button.displayName = 'Button';
```

#### Input (`src/components/ui/Input.tsx`)

```tsx
import { forwardRef, InputHTMLAttributes, useId } from 'react';
import { usePlatform } from '../../hooks/usePlatform';

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  helperText?: string;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
}

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ 
    label, 
    error, 
    helperText, 
    leftIcon, 
    rightIcon, 
    className = '',
    type = 'text',
    inputMode,
    autoComplete,
    ...props 
  }, ref) => {
    const { isMobile, isIOS } = usePlatform();
    const id = useId();
    const errorId = `${id}-error`;
    const helperId = `${id}-helper`;

    // Mobile-optimized input modes
    const mobileInputMode = isMobile ? (() => {
      switch (type) {
        case 'email': return 'email';
        case 'tel': return 'tel';
        case 'number': return 'numeric';
        case 'password': return 'text'; // Let OS handle password
        default: return inputMode || 'text';
      }
    })() : inputMode;

    // iOS: prevent zoom on focus (font-size >= 16px)
    const preventZoom = isIOS && type !== 'password' ? 'text-[16px]' : '';

    return (
      <div className="w-full space-y-1.5">
        {label && (
          <label htmlFor={id} className="block text-sm font-medium text-ink">
            {label}
          </label>
        )}
        <div className="relative">
          {leftIcon && (
            <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-ink/40">
              {leftIcon}
            </div>
          )}
          <input
            ref={ref}
            id={id}
            type={type}
            inputMode={mobileInputMode}
            autoComplete={autoComplete}
            className={`
              w-full rounded-xl border bg-bg0 text-ink placeholder:text-ink/30
              transition-colors duration-150
              focus:outline-none focus:ring-2 focus:ring-accent focus:border-transparent
              disabled:bg-bg2 disabled:cursor-not-allowed
              ${error ? 'border-red-500 focus:ring-red-500' : 'border-line hover:border-ink/30'}
              ${leftIcon ? 'pl-10' : 'pl-4'}
              ${rightIcon ? 'pr-10' : 'pr-4'}
              py-3 ${preventZoom} ${className}
            `}
            aria-invalid={error ? 'true' : 'false'}
            aria-describedby={error ? errorId : helperText ? helperId : undefined}
            {...props}
          />
          {rightIcon && (
            <div className="absolute inset-y-0 right-0 pr-3 flex items-center text-ink/40">
              {rightIcon}
            </div>
          )}
        </div>
        {error && (
          <p id={errorId} className="text-sm text-red-500" role="alert">{error}</p>
        )}
        {helperText && !error && (
          <p id={helperId} className="text-sm text-ink/50">{helperText}</p>
        )}
      </div>
    );
  }
);

Input.displayName = 'Input';
```

#### Modal / Bottom Sheet (`src/components/ui/Modal.tsx`)

```tsx
import { Fragment, ReactNode, useEffect, useRef } from 'react';
import { createPortal } from 'react-dom';
import { usePlatform, useSafeArea } from '../../hooks';
import { X } from 'lucide-react';

interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  title?: string;
  children: ReactNode;
  size?: 'sm' | 'md' | 'lg' | 'full';
  variant?: 'sheet' | 'dialog' | 'fullscreen';
  showHandle?: boolean;
}

export function Modal({ 
  isOpen, 
  onClose, 
  title, 
  children, 
  size = 'md',
  variant = 'auto',
  showHandle = true,
}: ModalProps) {
  const { isMobile, isIOS } = usePlatform();
  const { bottom } = useSafeArea();
  const contentRef = useRef<HTMLDivElement>(null);
  const previousActiveElement = useRef<HTMLElement | null>(null);

  // Auto-select variant based on platform
  const effectiveVariant = variant === 'auto' 
    ? (isMobile ? 'sheet' : 'dialog') 
    : variant;

  const isSheet = effectiveVariant === 'sheet';
  const isFullscreen = effectiveVariant === 'fullscreen';

  useEffect(() => {
    if (isOpen) {
      previousActiveElement.current = document.activeElement as HTMLElement;
      document.body.style.overflow = 'hidden';
      contentRef.current?.focus();
    } else {
      document.body.style.overflow = '';
      previousActiveElement.current?.focus();
    }
    return () => { document.body.style.overflow = ''; };
  }, [isOpen]);

  useEffect(() => {
    const handleEscape = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    document.addEventListener('keydown', handleEscape);
    return () => document.removeEventListener('keydown', handleEscape);
  }, [onClose]);

  if (!isOpen) return null;

  const overlayClass = `
    fixed inset-0 z-50 flex items-end justify-center bg-black/50
    transition-opacity duration-200
    ${isSheet ? 'pb-0' : 'items-center'}
  `;

  const sheetClass = `
    w-full max-w-lg rounded-t-3xl bg-bg0 shadow-2xl
    transform transition-transform duration-300 ease-out
    animate-slide-up
    ${isMobile ? `pb-[${bottom}px]` : ''}
    ${size === 'full' ? 'max-h-[90vh] flex flex-col' : ''}
    ${size === 'sm' ? 'max-h-[40vh]' : ''}
    ${size === 'lg' ? 'max-h-[80vh]' : ''}
  `;

  const dialogClass = `
    w-full max-w-${size === 'sm' ? 'sm' : size === 'lg' ? '2xl' : 'lg'} 
    mx-4 rounded-2xl bg-bg0 shadow-2xl
    transform transition-all duration-200
    animate-fade-in scale-100
    max-h-[90vh] flex flex-col
  `;

  const fullscreenClass = `
    fixed inset-0 z-50 bg-bg0 flex flex-col
    animate-slide-up
  `;

  const handleDrag = (e: React.TouchEvent | React.MouseEvent) => {
    // Swipe down to dismiss (sheet only)
  };

  const content = (
    <Fragment>
      <div className={overlayClass} onClick={onClose} aria-hidden="true" />
      
      {isFullscreen ? (
        <div className={fullscreenClass} role="dialog" aria-modal="true" aria-labelledby={title ? 'modal-title' : undefined}>
          <div className="flex items-center justify-between p-4 border-b border-line sticky top-0 bg-bg0 z-10">
            <h2 id="modal-title" className="text-lg font-semibold text-ink">{title}</h2>
            <button onClick={onClose} className="p-2 rounded-xl hover:bg-bg2 transition-colors">
              <X className="w-5 h-5 text-ink/60" />
            </button>
          </div>
          <div className="flex-1 overflow-auto p-4">{children}</div>
        </div>
      ) : isSheet ? (
        <div 
          className={sheetClass} 
          role="dialog" 
          aria-modal="true" 
          aria-labelledby={title ? 'modal-title' : undefined}
          tabIndex={-1}
          ref={contentRef}
          onTouchMove={handleDrag}
          onMouseMove={handleDrag}
        >
          {showHandle && (
            <div className="flex items-center justify-center pt-3 pb-2 border-b border-line">
              <div className="w-10 h-1 rounded-full bg-line" />
            </div>
          )}
          {title && (
            <div className="flex items-center justify-between px-4 py-3 border-b border-line sticky top-0 bg-bg0 z-10">
              <h2 id="modal-title" className="text-lg font-semibold text-ink">{title}</h2>
              <button onClick={onClose} className="p-2 rounded-xl hover:bg-bg2 transition-colors">
                <X className="w-5 h-5 text-ink/60" />
              </button>
            </div>
          )}
          <div className="flex-1 overflow-auto p-4">{children}</div>
        </div>
      ) : (
        <div className={dialogClass} role="dialog" aria-modal="true" aria-labelledby={title ? 'modal-title' : undefined} tabIndex={-1} ref={contentRef}>
          {title && (
            <div className="flex items-center justify-between px-6 py-4 border-b border-line sticky top-0 bg-bg0 z-10">
              <h2 id="modal-title" className="text-lg font-semibold text-ink">{title}</h2>
              <button onClick={onClose} className="p-2 rounded-xl hover:bg-bg2 transition-colors">
                <X className="w-5 h-5 text-ink/60" />
              </button>
            </div>
          )}
          <div className="flex-1 overflow-auto p-6">{children}</div>
        </div>
      )}
    </Fragment>
  );

  return createPortal(content, document.body);
}
```

---

## Shared Zustand Store (`src/store/appStore.ts`)

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { invoke } from '@tauri-apps/api/core';
import { listen } from '@tauri-apps/api/event';
import { ChatMessage, ChatResponse } from '../lib/api';

interface AppState {
  // Config
  config: { baseUrl: string; apiKey: string } | null;
  isConnected: boolean;
  
  // Chat
  messages: ChatMessage[];
  streamingContent: string;
  isLoading: boolean;
  
  // Actions
  connect: (baseUrl: string, apiKey: string) => Promise<void>;
  disconnect: () => Promise<void>;
  sendMessage: (content: string) => Promise<void>;
  loadHistory: () => Promise<void>;
  clearHistory: () => Promise<void>;
  setStreaming: (content: string) => void;
}

export const useAppStore = create<AppState>()(
  persist(
    (set, get) => ({
      config: null,
      isConnected: false,
      messages: [],
      streamingContent: '',
      isLoading: false,

      connect: async (baseUrl, apiKey) => {
        try {
          await invoke('set_config', { config: { base_url: baseUrl, api_key: apiKey } });
          set({ config: { baseUrl, apiKey }, isConnected: true });
          get().loadHistory();
          
          // Listen for streaming chunks
          const unlisten = await listen<string>('chat-chunk', (e) => {
            set(state => ({ streamingContent: state.streamingContent + e.payload }));
          });
          // Store unlisten for cleanup
          (window as any).__unlisten_chat = unlisten;
        } catch (e) {
          throw new Error(String(e));
        }
      },

      disconnect: async () => {
        await invoke('set_config', { config: { base_url: '', api_key: '' } });
        set({ config: null, isConnected: false, messages: [] });
        (window as any).__unlisten_chat?.();
      },

      sendMessage: async (content) => {
        const { messages, isLoading } = get();
        if (!content.trim() || isLoading) return;

        const userMsg: ChatMessage = { role: 'user', content: content.trim() };
        set(state => ({ 
          messages: [...state.messages, userMsg], 
          isLoading: true,
          streamingContent: '',
        }));

        try {
          const response = await invoke<ChatResponse>('stream_chat', {
            messages: [...messages, userMsg],
          });
          set(state => ({
            messages: [...state.messages, userMsg, { role: 'assistant', content: response }],
            isLoading: false,
            streamingContent: '',
          }));
        } catch (e) {
          set({ isLoading: false, streamingContent: '' });
          throw e;
        }
      },

      loadHistory: async () => {
        try {
          const history = await invoke<ChatMessage[]>('get_history', { limit: 100 });
          set({ messages: history });
        } catch (e) {
          console.error('Failed to load history:', e);
        }
      },

      clearHistory: async () => {
        // Implement clear_history command if needed
        set({ messages: [] });
      },

      setStreaming: (content) => set({ streamingContent: content }),
    }),
    {
      name: 'app-storage',
      storage: createJSONStorage(() => localStorage),
      partialize: (state) => ({ config: state.config }),
    }
  )
);
```

---

## GitHub Actions CI/CD — Android + iOS + Desktop

### `.github/workflows/build-mobile.yml`

```yaml
name: Build Mobile + Desktop

on:
  push:
    branches: [main]
    tags: ['v*']
  workflow_dispatch:

permissions:
  contents: write

env:
  NODE_VERSION: 20
  RUST_VERSION: stable

jobs:
  # ──────────────────────────────────────────────
  # ANDROID
  # ──────────────────────────────────────────────
  android:
    name: Android (APK + AAB)
    runs-on: ubuntu-22.04
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: npm }
      
      - name: Setup Rust
        uses: dtolnay/rust-toolchain@stable
        with: 
          targets: aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
      
      - name: Cache Rust
        uses: Swatinem/rust-cache@v2
      
      - name: Setup Android SDK
        uses: android-actions/setup-android@v3
        with:
          api-level: 34
          ndk-version: r26c
          cmdline-tools-version: latest
      
      - name: Install Linux deps
        run: |
          sudo apt-get update && sudo apt-get install -y \
            libwebkit2gtk-4.1-dev libgtk-3-dev libappindicator3-dev \
            librsvg2-dev patchelf clang lld
      
      - name: Install npm deps
        run: npm ci
      
      - name: Build frontend
        run: npm run build
      
      - name: Decode Keystore
        if: env.ANDROID_KEYSTORE_BASE64 != ''
        run: |
          echo "${ANDROID_KEYSTORE_BASE64}" | base64 -d > src-tauri/gen/android/app/keystore/release.keystore
        env:
          ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      
      - name: Build Android (Debug)
        if: github.event_name != 'push' || !startsWith(github.ref, 'refs/tags/')
        run: |
          npm run tauri android build -- --debug
        env:
          ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
      
      - name: Build Android (Release AAB)
        if: startsWith(github.ref, 'refs/tags/')
        run: |
          npm run tauri android build -- --release --bundles appbundle
        env:
          ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
      
      - name: Upload Android Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: android-build
          path: |
            src-tauri/gen/android/app/build/outputs/apk/**/*.apk
            src-tauri/gen/android/app/build/outputs/bundle/**/*.aab
          retention-days: 30

  # ──────────────────────────────────────────────
  # iOS (macOS only)
  # ──────────────────────────────────────────────
  ios:
    name: iOS (IPA)
    runs-on: macos-14
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: npm }
      
      - name: Setup Rust
        uses: dtolnay/rust-toolchain@stable
        with:
          targets: aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim
      
      - name: Cache Rust
        uses: Swatinem/rust-cache@v2
      
      - name: Install CocoaPods
        run: |
          sudo gem install cocoapods -N
          cd src-tauri/gen/ios && pod install --repo-update
      
      - name: Import Apple Certificate
        if: env.APPLE_CERTIFICATE_BASE64 != ''
        run: |
          echo "${APPLE_CERTIFICATE_BASE64}" | base64 -d > certificate.p12
          security create-keychain -p "" build.keychain
          security default-keychain -s build.keychain
          security unlock-keychain -p "" build.keychain
          security import certificate.p12 -k build.keychain -P "${APPLE_CERTIFICATE_PASSWORD}" -T /usr/bin/codesign
          security set-key-partition-list -S apple-tool:,apple: -s -k "" build.keychain
        env:
          APPLE_CERTIFICATE_BASE64: ${{ secrets.APPLE_CERTIFICATE_BASE64 }}
          APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
      
      - name: Import Provisioning Profile
        if: env.APPLE_PROVISION_PROFILE_BASE64 != ''
        run: |
          echo "${APPLE_PROVISION_PROFILE_BASE64}" | base64 -d > profile.mobileprovision
          mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
          cp profile.mobileprovision ~/Library/MobileDevice/Provisioning\ Profiles/
        env:
          APPLE_PROVISION_PROFILE_BASE64: ${{ secrets.APPLE_PROVISION_PROFILE_BASE64 }}
      
      - name: Install npm deps
        run: npm ci
      
      - name: Build frontend
        run: npm run build
      
      - name: Build iOS (Debug)
        if: github.event_name != 'push' || !startsWith(github.ref, 'refs/tags/')
        run: |
          npm run tauri ios build -- --debug
      
      - name: Build iOS (Release)
        if: startsWith(github.ref, 'refs/tags/')
        run: |
          npm run tauri ios build -- --release
      
      - name: Export IPA
        if: startsWith(github.ref, 'refs/tags/')
        run: |
          cd src-tauri/gen/ios
          xcodebuild -workspace YourApp.xcworkspace -scheme YourApp -configuration Release \
            -archivePath build/YourApp.xcarchive archive \
            CODE_SIGN_STYLE=Manual \
            CODE_SIGN_IDENTITY="Apple Distribution" \
            PROVISIONING_PROFILE_SPECIFIER="YourApp Distribution" \
            DEVELOPMENT_TEAM="${APPLE_TEAM_ID}"
          
          xcodebuild -exportArchive \
            -archivePath build/YourApp.xcarchive \
            -exportPath build/ipa \
            -exportOptionsPlist exportOptions.plist
        env:
          APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
      
      - name: Upload iOS Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: ios-build
          path: src-tauri/gen/ios/build/ipa/**/*.ipa
          retention-days: 30

  # ──────────────────────────────────────────────
  # DESKTOP (Linux, macOS, Windows)
  # ──────────────────────────────────────────────
  desktop-linux:
    name: Desktop Linux (AppImage + deb)
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: npm }
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - name: Install deps
        run: sudo apt-get update && sudo apt-get install -y libwebkit2gtk-4.1-dev libgtk-3-dev libappindicator3-dev librsvg2-dev patchelf
      - run: npm ci && npm run build
      - uses: tauri-apps/tauri-action@v1
        with:
          tagName: ${{ github.ref_name }}
          releaseDraft: false
          args: '--bundles appimage,deb'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  desktop-macos:
    name: Desktop macOS (DMG)
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: npm }
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: npm ci && npm run build
      - uses: tauri-apps/tauri-action@v1
        with:
          tagName: ${{ github.ref_name }}
          releaseDraft: false
          args: '--bundles dmg'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  desktop-windows:
    name: Desktop Windows (NSIS + MSI)
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: npm }
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: npm ci && npm run build
      - uses: tauri-apps/tauri-action@v1
        with:
          tagName: ${{ github.ref_name }}
          releaseDraft: false
          args: '--bundles nsis,msi'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # ──────────────────────────────────────────────
  # RELEASE (All platforms)
  # ──────────────────────────────────────────────
  release:
    name: Create Release
    needs: [android, ios, desktop-linux, desktop-macos, desktop-windows]
    if: startsWith(github.ref, 'refs/tags/')
    runs-on: ubuntu-latest
    steps:
      - name: Download all artifacts
        uses: actions/download-artifact@v4
        with:
          path: artifacts
          merge-multiple: true
      
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: |
            artifacts/**/*.apk
            artifacts/**/*.aab
            artifacts/**/*.ipa
            artifacts/**/*.AppImage
            artifacts/**/*.deb
            artifacts/**/*.dmg
            artifacts/**/*.exe
            artifacts/**/*.msi
          generate_release_notes: true
          draft: false
          prerelease: false
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Upload to Google Play (AAB)
        if: env.GOOGLE_PLAY_SERVICE_ACCOUNT != ''
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
          packageName: com.peditx.yourapp
          releaseFiles: artifacts/**/*.aab
          track: production
          status: completed
      
      - name: Upload to App Store (IPA)
        if: env.APP_STORE_CONNECT_API_KEY_BASE64 != ''
        run: |
          echo "${APP_STORE_CONNECT_API_KEY_BASE64}" | base64 -d > AuthKey.p8
          xcrun altool --upload-app -f artifacts/**/*.ipa -t ios \
            --apiKey ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }} \
            --apiIssuer ${{ secrets.APP_STORE_CONNECT_API_ISSUER_ID }} \
            --apiKeyPath AuthKey.p8
        env:
          APP_STORE_CONNECT_API_KEY_BASE64: ${{ secrets.APP_STORE_CONNECT_API_KEY_BASE64 }}
          APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }}
          APP_STORE_CONNECT_API_ISSUER_ID: ${{ secrets.APP_STORE_CONNECT_API_ISSUER_ID }}
```

---

## Key Differences: Desktop vs Mobile

| Feature | Desktop | Android | iOS |
|---------|---------|---------|-----|
| **Window** | Multiple, resizable | Single Activity | Single Window |
| **Tray/Menu** | ✅ System tray | ❌ (use notifications) | ❌ (use Control Center) |
| **File System** | Full access | Scoped Storage | Sandbox |
| **Sidecar** | ✅ Python/Rust | ❌ | ❌ |
| **Background** | ✅ Daemon | ⚠️ Foreground Service | ⚠️ Background Modes |
| **Notifications** | ✅ Native | ✅ FCM + Local | ✅ APNs + Local |
| **Biometric** | ❌ | ✅ Fingerprint/Face | ✅ Face ID/Touch ID |
| **Haptics** | ❌ | ✅ Vibrator | ✅ Taptic Engine |
| **Safe Area** | N/A | Gesture bar | Notch/Dynamic Island |
| **Keyboard** | Physical | Virtual (adjusts layout) | Virtual |
| **Deep Links** | Custom protocol | App Links | Universal Links |
| **Auto-Update** | ✅ Built-in | ❌ Play Store | ❌ App Store |
| **Push** | ❌ | ✅ FCM | ✅ APNs |

---

## Common Mobile Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **White screen** | CSP blocks inline scripts | Add `'unsafe-inline'` to CSP for dev |
| **Keyboard covers input** | No safe area handling | Use `useSafeArea` + `keyboard-avoiding-view` pattern |
| **Touch not working** | Missing `touch-action` CSS | Add `touch-action: manipulation` to buttons |
| **Slow startup** | Large bundle | Code-split, lazy load, enable Hermes (Android) |
| **Memory crash** | Large images | Use `tauri-plugin-image` with downsampling |
| **Network fails** | Cleartext HTTP | Use HTTPS only; `android:usesCleartextTraffic="false"` |
| **Permission denied** | Not requested at runtime | Use `usePermissions` hook before feature |
| **Build fails** | NDK version mismatch | Pin NDK in `gradle/libs.versions.toml` |
| **iOS codesign fails** | Missing profile | Import `.mobileprovision` in CI |
| **Android keystore fails** | Wrong password | Verify all 4 keystore secrets |

---

## Testing Checklist

### Pre-Release
- [ ] `npm run typecheck` passes
- [ ] `cargo check --target aarch64-linux-android` passes
- [ ] `cargo check --target aarch64-apple-ios` passes
- [ ] Unit tests: `cargo test` + `npm run test`
- [ ] E2E tests on real devices (not just emulators)

### Android
- [ ] Install debug APK on 3+ devices (different API levels)
- [ ] Test permissions flow (grant/deny/revoke)
- [ ] Test offline mode + sync
- [ ] Test deep links
- [ ] Test push notifications (FCM)
- [ ] Test biometric auth
- [ ] Test haptics
- [ ] Test landscape/portrait rotation
- [ ] Test split screen
- [ ] Verify AAB installs via Play Store internal testing

### iOS
- [ ] Install on 3+ devices (different iOS versions)
- [ ] Test permissions flow
- [ ] Test Face ID / Touch ID
- [ ] Test haptics
- [ ] Test safe area (notch, Dynamic Island, home indicator)
- [ ] Test universal links
- [ ] Test push notifications (APNs)
- [ ] Test background app refresh
- [ ] Verify TestFlight install

### Desktop (Regression)
- [ ] Linux: AppImage + deb
- [ ] macOS: DMG (Apple Silicon + Intel)
- [ ] Windows: NSIS + MSI
- [ ] Shared commands work identically
- [ ] Database migrations work

---

## Publishing to Stores

### Google Play Store
1. Create app in Play Console
2. Upload AAB via CI/CD or manually
3. Complete store listing (screenshots, descriptions, privacy policy)
4. Configure signing: Play App Signing (recommended) or manage own key
5. Submit for review → Production

### Apple App Store
1. Create app in App Store Connect
2. Upload IPA via CI/CD (altool) or Transporter
3. Complete store listing (screenshots for all device sizes, descriptions, privacy policy)
4. Submit for review → App Store
5. Handle guideline rejections (common: 4.2, 4.3, 5.1.1)

---

## Resources & References

- **Tauri Mobile Docs**: https://tauri.app/start/mobile/
- **Android Setup**: https://tauri.app/start/prerequisites/#android
- **iOS Setup**: https://tauri.app/start/prerequisites/#ios
- **Plugin API**: https://tauri.app/plugin/
- **Capability Schema**: https://tauri.app/reference/capabilities/
- **CI/CD Examples**: https://github.com/tauri-apps/tauri-action
- **Mobile Plugins**: https://github.com/tauri-apps/plugins-workspace

---

## Related Skills

- `tauri-desktop-apps` — Desktop reference (shared Rust/React patterns)
- `tauri-desktop-builder` — Building desktop apps
- `tauri-desktop-client` — API client patterns (shared with mobile)
- [[skills-index]]