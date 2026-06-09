# Setup Guide - ADSSU Japanese Learning App

## Quick Start Guide

This guide will help you set up the development environment and run the ADSSU Japanese Learning application.

---

## Prerequisites

### Required Software
1. **Flutter SDK** (3.0 or higher)
   - Download from: https://flutter.dev/docs/get-started/install
   - Verify installation: `flutter doctor`

2. **Android Studio** or **VS Code**
   - Android Studio: https://developer.android.com/studio
   - VS Code with Flutter extension

3. **Git**
   - Download from: https://git-scm.com/downloads

4. **Python 3.8+** (for ML model training)
   - Download from: https://www.python.org/downloads/

### Hardware Requirements
- **Development Machine**: 
  - RAM: 8GB minimum, 16GB recommended
  - Storage: 10GB free space
  
- **Target Device** (for testing):
  - Android 10+ (API 29+) with 2GB RAM
  - OR iOS 13+ simulator

---

## Step-by-Step Setup

### Step 1: Clone the Repository

```bash
# Navigate to your workspace
cd C:\Users\jaymd\OneDrive\Desktop\japanese

# The project is already created in japanese_learning_app folder
cd japanese_learning_app
```

### Step 2: Install Flutter Dependencies

```bash
# Install all packages from pubspec.yaml
flutter pub get

# Verify no issues
flutter analyze
```

### Step 3: Firebase Setup

#### 3.1 Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add Project"
3. Project name: `adssu-japanese-learning`
4. Disable Google Analytics (optional)
5. Click "Create Project"

#### 3.2 Register Your App

**For Android:**
1. In Firebase Console, click "Add app" → Android
2. Package name: `com.adssu.abel.japanese_learning_app`
3. App nickname: `ADSSU Japanese Learning (Android)`
4. Download `google-services.json`
5. Place file in: `android/app/google-services.json`

**For iOS:**
1. In Firebase Console, click "Add app" → iOS
2. Bundle ID: `com.adssu.abel.japaneseLearningApp`
3. Download `GoogleService-Info.plist`
4. Place file in: `ios/Runner/GoogleService-Info.plist`

#### 3.3 Enable Firebase Services

**Authentication:**
1. Go to Authentication → Sign-in method
2. Enable "Email/Password"

**Cloud Firestore:**
1. Go to Firestore Database
2. Click "Create Database"
3. Start in **test mode** (we'll add security rules later)
4. Choose location: `asia-southeast1` (closest to Philippines)

**Storage:**
1. Go to Storage
2. Click "Get Started"
3. Start in **test mode**

#### 3.4 Update Firebase Config in Code

Edit `lib/main.dart`:

```dart
await Firebase.initializeApp(
  options: const FirebaseOptions(
    apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",  // From Firebase Console
    appId: "1:XXXXXXXXXXXX:android:XXXXXXXXXXXXXXXX",
    messagingSenderId: "XXXXXXXXXXXX",
    projectId: "adssu-japanese-learning",
  ),
);
```

You can find these values in:
- Firebase Console → Project Settings → General → Your apps

### Step 4: Set Up Firestore Security Rules

Go to Firestore Database → Rules and paste:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users collection
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Progress collection
    match /progress/{document=**} {
      allow read, write: if request.auth != null;
    }
    
    // Leaderboard (read-only for users)
    match /leaderboard/{document=**} {
      allow read: if request.auth != null;
      allow write: if false;  // Only via Cloud Functions
    }
    
    // Certificates
    match /certificates/{certificateId} {
      allow read: if true;  // Public verification
      allow write: if false;  // Only via admin
    }
  }
}
```

### Step 5: ML Model Setup

#### Option A: Use Pre-trained Models (Recommended for Testing)

Download pre-trained models from:
[Link to be provided after training]

Place files in:
- `assets/models/hiragana_cnn.tflite`
- `assets/models/katakana_cnn.tflite`

#### Option B: Train Your Own Models

See `TRAINING_GUIDE.md` for detailed instructions.

Quick version:

```bash
# Navigate to training directory
cd ml_training

# Install Python dependencies
pip install tensorflow numpy pandas matplotlib scikit-learn

# Run training script
python train_models.py

# Models will be saved to assets/models/
```

### Step 6: Add Audio Files (Optional)

For full functionality, add pronunciation audio files:

```
assets/audio/hiragana/
├── a.mp3
├── i.mp3
├── u.mp3
... (all 46 hiragana)

assets/audio/katakana/
├── a.mp3
├── i.mp3
├── u.mp3
... (all 46 katakana)
```

**Audio Sources:**
- Record native speakers
- Use TTS APIs (Google Cloud Text-to-Speech)
- Free resources: Forvo, JapanesePod101

### Step 7: Configure Payment Gateways (For Production)

#### GCash Integration
1. Register at [GCash Partner Hub](https://www.gcash.com/partner-with-us/)
2. Get API credentials
3. Add to `.env` file (create one):

```env
GCASH_MERCHANT_ID=your_merchant_id
GCASH_SECRET_KEY=your_secret_key
```

#### PayMaya Integration
1. Register at [PayMaya Business](https://business.paymaya.com/)
2. Get API keys
3. Add to `.env`:

```env
PAYMAYA_API_KEY=your_api_key
PAYMAYA_SECRET_KEY=your_secret_key
```

### Step 8: Run the Application

#### On Android Emulator
```bash
# List available devices
flutter devices

# Run on emulator
flutter run
```

#### On Physical Android Device
1. Enable Developer Options on your phone
2. Enable USB Debugging
3. Connect via USB
4. Run: `flutter run`

#### On iOS Simulator (Mac only)
```bash
flutter run -d ios
```

---

## Troubleshooting

### Issue: "Flutter not recognized"

**Solution:**
1. Add Flutter to PATH
2. Windows: 
   ```powershell
   # Add to system PATH
   [Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\src\flutter\bin", "Machine")
   ```
3. Restart terminal

### Issue: "Firebase initialization failed"

**Solution:**
1. Verify `google-services.json` is in correct location
2. Check package name matches in Firebase Console
3. Ensure internet connection
4. Run: `flutter clean && flutter pub get`

### Issue: "ML model not loading"

**Solution:**
1. Verify models exist in `assets/models/`
2. Check `pubspec.yaml` includes assets path
3. Run: `flutter pub get`
4. Rebuild app: `flutter clean && flutter run`

### Issue: "Hot reload not working"

**Solution:**
1. Save the file (Ctrl+S)
2. Press 'r' in terminal
3. For major changes, press 'R' (restart)

---

## Development Workflow

### Running in Debug Mode
```bash
flutter run --debug
```

### Building Release APK
```bash
flutter build apk --release
```
Output: `build/app/outputs/flutter-apk/app-release.apk`

### Building for iOS (Mac only)
```bash
flutter build ios --release
```

### Running Tests
```bash
flutter test
```

### Code Analysis
```bash
flutter analyze
```

### Formatting Code
```bash
flutter format lib/
```

---

## Environment Variables

Create a `.env` file in project root (add to `.gitignore`):

```env
# Firebase
FIREBASE_API_KEY=your_api_key
FIREBASE_APP_ID=your_app_id
FIREBASE_PROJECT_ID=adssu-japanese-learning

# Payment Gateways
GCASH_MERCHANT_ID=your_merchant_id
GCASH_SECRET_KEY=your_secret_key
PAYMAYA_API_KEY=your_api_key

# Blockchain (for certificates)
POLYGON_RPC_URL=https://polygon-rpc.com
CONTRACT_ADDRESS=your_contract_address

# Analytics
SENTRY_DSN=your_sentry_dsn
```

Load in Dart using `flutter_dotenv` package.

---

## Next Steps

After successful setup:

1. ✅ **Test the onboarding flow**
   - Create a test account
   - Select language preference
   - Complete registration

2. ✅ **Explore the dashboard**
   - Check gamification elements
   - View leaderboard
   - Test navigation

3. ⏳ **Implement remaining features**
   - Stroke recognition canvas
   - Full SRS review system
   - Certificate generation

4. ⏳ **Collect pilot data**
   - Recruit 30 ABEL students
   - Deploy test version
   - Gather feedback

---

## Support

### Documentation
- [Flutter Docs](https://flutter.dev/docs)
- [Firebase Docs](https://firebase.google.com/docs)
- [TensorFlow Lite](https://www.tensorflow.org/lite)

### Community
- ADSSU IT Department
- Flutter Discord
- Stack Overflow (tag: `flutter`)

### Contact
For ADSSU-specific issues:
- Email: `dev@adssu.edu.ph`
- Office: College of Business Education, Room 204

---

## Checklist

Before starting development, ensure:

- [ ] Flutter installed and working
- [ ] Firebase project created
- [ ] `google-services.json` added
- [ ] Firestore database initialized
- [ ] ML models in `assets/models/`
- [ ] App runs without errors
- [ ] Can create user account
- [ ] Dashboard loads correctly

---

**Happy Coding! 🎌📱**  
*ADSSU ABEL Program - Empowering Filipino Learners*
