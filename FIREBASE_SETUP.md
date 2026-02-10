# Firebase Setup Guide

This guide walks through connecting Avalin to Firebase.

## Prerequisites
- Google account
- Firebase CLI installed: `npm install -g firebase-tools` 
- Flutter and Android SDK/iOS setup complete

## Steps

### 1. Create Firebase Project

```bash
firebase login
firebase projects:list
firebase projects:create --display-name="Avalin"
```

Or visit [Firebase Console](https://console.firebase.google.com) and create a new project.

### 2. Add Android App

In Firebase Console:
1. Go to **Project Settings → Add App → Android**
2. Fill in:
   - **Package name**: `com.example.avalinn`(matches `android/app/build.gradle.kts`)
   - **App nickname**: `Avalin Android`
   - **Debug signing certificate SHA-1**: Run:
     ```bash
     keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
     ```
     Copy the SHA-1 value
3. Download `google-services.json`
4. Place in: `android/app/google-services.json`

### 3. Add iOS App (Optional)

In Firebase Console:
1. Go to **Project Settings → Add App → iOS**
2. Fill in:
   - **Bundle ID**: `com.example.avalinn`
   - **App nickname**: `Avalin iOS`
3. Download `GoogleService-Info.plist`
4. Place in: `ios/Runner/GoogleService-Info.plist`

### 4. Enable Firebase Services

In Firebase Console under **Build**:
- ✅ **Authentication** → Enable Email/Password
- ✅ **Firestore Database** → Create in production mode (or test mode for development)
  - Location: Choose nearest region (e.g., `us-central1`)
- ✅ **Storage** → Create bucket (default)
- ✅ **Cloud Messaging** → Enable (for push notifications)

### 5. Create Firestore Schema

In Firebase Console → **Firestore Database**, create collections:

**users** collection:
```json
{
  "uid": "firebase_auth_user_id",
  "email": "user@example.com",
  "name": "User Name",
  "userMode": "Normal",
  "age": 25,
  "height": 165,
  "weight": 60,
  "createdAt": "2026-02-10T10:00:00Z",
  "updatedAt": "2026-02-10T10:00:00Z"
}
```

**health_data** sub-collection (under each user):
```json
{
  "userId": "user_id",
  "lastPeriodDate": "2026-01-15",
  "cycleLength": 28,
  "flowLevel": 7,
  "crampLevel": 3,
  "basalTemp": 36.8,
  "notes": "Regular cycle"
}
```

**appointments** collection:
```json
{
  "userId": "user_id",
  "doctorId": "doctor_id",
  "date": "2026-03-01T15:00:00Z",
  "status": "pending",
  "notes": "Regular checkup"
}
```

### 6. Test Connection

Run app:
```bash
cd C:\avalinn
flutter run
```

Check device logs for Firebase initialization. Errors will show in console if config is missing.

### 7. Troubleshooting

**Error: "Failed to load FirebaseOptions"**
- Ensure `google-services.json` is in `android/app/`
- Run: `flutter clean && flutter pub get && flutter run`

**Error: "Missing SHA-1"**
- Re-check Firebase Console has correct debug signing certificate
- Regenerate with `keytool` command above

**iOS: "GoogleService-Info.plist not found"**
- Place in `ios/Runner/GoogleService-Info.plist`
- Run: `cd ios && pod install && cd ..`

## Next: Update AuthService & DatabaseService

Once Firebase is configured, update `lib/services/auth_service.dart` and `lib/services/database_service.dart` to use real Firestore.

See inline TODO comments in those files for integration points.
