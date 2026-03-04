# Capabilities & Entitlements Reference

How to configure iOS app capabilities, entitlements files, and permission keys.

---

## Entitlements File (AppName.entitlements)

The entitlements file is an XML plist that declares special capabilities your app uses. Xcode creates it automatically when you add capabilities via the Signing & Capabilities tab, but you can also edit it directly.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- Push Notifications -->
    <key>aps-environment</key>
    <string>development</string>  <!-- or "production" for release -->

    <!-- HealthKit -->
    <key>com.apple.developer.healthkit</key>
    <true/>

    <!-- Sign in with Apple -->
    <key>com.apple.developer.applesignin</key>
    <array>
        <string>Default</string>
    </array>

    <!-- WeatherKit -->
    <key>com.apple.developer.weatherkit</key>
    <true/>

    <!-- iCloud / CloudKit -->
    <key>com.apple.developer.icloud-services</key>
    <array>
        <string>CloudKit</string>
    </array>
    <key>com.apple.developer.icloud-container-identifiers</key>
    <array>
        <string>iCloud.com.example.myapp</string>
    </array>

    <!-- App Groups (for widget/extension data sharing) -->
    <key>com.apple.security.application-groups</key>
    <array>
        <string>group.com.example.myapp</string>
    </array>
</dict>
</plist>
```

---

## project.pbxproj Key Entries

These appear in the build settings when you configure capabilities via Xcode:

```
// Reference the entitlements file in build settings:
CODE_SIGN_ENTITLEMENTS = "AppName/AppName.entitlements";

// Permission usage descriptions (required for App Store review):
INFOPLIST_KEY_NSCameraUsageDescription = "This app uses the camera to scan documents";
INFOPLIST_KEY_NSPhotoLibraryUsageDescription = "This app accesses photos to set profile pictures";
INFOPLIST_KEY_NSMicrophoneUsageDescription = "This app uses the microphone for voice input";
INFOPLIST_KEY_NSLocationWhenInUseUsageDescription = "This app uses your location to show nearby weather";
INFOPLIST_KEY_NSLocationAlwaysAndWhenInUseUsageDescription = "This app tracks location for background updates";
INFOPLIST_KEY_NSHealthShareUsageDescription = "This app reads health data to track workouts";
INFOPLIST_KEY_NSHealthUpdateUsageDescription = "This app writes workout data to Health";
INFOPLIST_KEY_NSBluetoothAlwaysUsageDescription = "This app uses Bluetooth to connect to devices";
INFOPLIST_KEY_NSContactsUsageDescription = "This app accesses contacts to suggest friends";
INFOPLIST_KEY_NSFaceIDUsageDescription = "This app uses Face ID to authenticate";
```

---

## Capability to Key Reference Table

| Capability | Entitlement Key | Info.plist Key | Portal Step? |
|---|---|---|---|
| Push Notifications | `aps-environment` | — | No (auto via Xcode) |
| HealthKit | `com.apple.developer.healthkit` | `NSHealthShareUsageDescription` | No |
| Sign in with Apple | `com.apple.developer.applesignin` | — | No |
| WeatherKit | `com.apple.developer.weatherkit` | — | **YES — required** |
| CloudKit | `com.apple.developer.icloud-services` | — | No |
| App Groups | `com.apple.security.application-groups` | — | No |
| Camera | — | `NSCameraUsageDescription` | No |
| Photo Library | — | `NSPhotoLibraryUsageDescription` | No |
| Microphone | — | `NSMicrophoneUsageDescription` | No |
| Location (when in use) | — | `NSLocationWhenInUseUsageDescription` | No |
| Location (always) | — | `NSLocationAlwaysAndWhenInUseUsageDescription` | No |
| Bluetooth | — | `NSBluetoothAlwaysUsageDescription` | No |
| Contacts | — | `NSContactsUsageDescription` | No |
| Face ID | — | `NSFaceIDUsageDescription` | No |

---

## WeatherKit — The Extra Portal Step

WeatherKit is the only common capability that requires manual activation in the Apple Developer Portal in addition to the Xcode capability:

1. **Xcode:** Target → Signing & Capabilities → + → WeatherKit
   This adds `com.apple.developer.weatherkit = true` to your entitlements.

2. **developer.apple.com:** Certificates, Identifiers & Profiles → Identifiers → [Your App ID] → Edit → WeatherKit → Enable → Save

3. **Regenerate** your provisioning profile after enabling.

Skipping step 2 causes every WeatherKit call to fail with:
```
com.apple.weatherkit.client.error error 1.
```
The entitlement file alone is not sufficient.

---

## App Groups for Widget/Extension Data Sharing

When a widget or app extension needs to share data with the main app, both targets must be in the same App Group:

```swift
// Shared UserDefaults:
let sharedDefaults = UserDefaults(suiteName: "group.com.example.myapp")
sharedDefaults?.set("value", forKey: "key")

// Shared file container:
let containerURL = FileManager.default.containerURL(
    forSecurityApplicationGroupIdentifier: "group.com.example.myapp"
)
let fileURL = containerURL?.appendingPathComponent("shared_data.json")
```

Both the main app target and the widget extension target must have the same App Group identifier in their respective entitlements files.

---

## Requesting Runtime Permissions

Permissions must be requested at runtime before using the protected resource:

```swift
// Camera:
AVCaptureDevice.requestAccess(for: .video) { granted in
    // Handle result on arbitrary thread — dispatch to main if UI update needed
}

// Location (trigger via CLLocationManager):
manager.requestWhenInUseAuthorization()  // or requestAlwaysAuthorization()

// Photo Library (iOS 14+):
let status = await PHPhotoLibrary.requestAuthorization(for: .readWrite)

// Notifications:
let center = UNUserNotificationCenter.current()
let (granted, _) = try await center.requestAuthorization(options: [.alert, .sound, .badge])
```

**Best practice:** Request permissions contextually — at the moment the user tries to use the feature, not on app launch. This improves grant rates significantly.
