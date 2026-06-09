# 🚀 Quick Start - ADSSU Japanese Learning App

Get up and running in **15 minutes**!

---

## ⚡ Prerequisites Check

Before starting, ensure you have:
- ✅ Flutter SDK installed (`flutter --version`)
- ✅ Android Studio or VS Code
- ✅ Git
- ✅ Internet connection

---

## 📦 Step 1: Navigate to Project

```bash
cd C:\Users\jaymd\OneDrive\Desktop\japanese\japanese_learning_app
```

---

## 🔧 Step 2: Install Dependencies

```bash
flutter pub get
```

**Expected output:**
```
Running "flutter pub get" in japanese_learning_app...
Resolving dependencies...
Got dependencies!
```

---

## 🔥 Step 3: Firebase Setup (Quick Version)

### Option A: Use Demo Mode (For Testing UI Only)

Skip Firebase setup temporarily by using mock data. The app will work with limited functionality.

### Option B: Full Firebase Setup

1. **Create Firebase Project:**
   - Go to https://console.firebase.google.com/
   - Click "Add Project" → Name: `adssu-japanese-learning`
   - Click "Create Project"

2. **Register Android App:**
   - Package name: `com.adssu.abel.japanese_learning_app`
   - Download `google-services.json`
   - Place in: `android/app/google-services.json`

3. **Enable Services:**
   - Authentication → Enable Email/Password
   - Firestore Database → Create database (test mode)
   - Storage → Get started (test mode)

4. **Update Config:**
   Edit `lib/main.dart` lines 17-22 with your Firebase credentials.

---

## 🎨 Step 4: Add Placeholder Assets (Optional)

Create empty folders to avoid asset errors:

```bash
mkdir assets\models
mkdir assets\audio\hiragana
mkdir assets\audio\katakana
mkdir assets\images
mkdir assets\fonts
mkdir assets\certificates
```

**Note:** ML models and audio files can be added later.

---

## ▶️ Step 5: Run the App

### On Android Emulator
```bash
flutter run
```

### On Physical Device
1. Enable USB Debugging on your phone
2. Connect via USB
3. Run: `flutter run`

### Expected Output
```
Launching lib\main.dart on sdk gphone64 x86 64 in debug mode...
Running Gradle task 'assembleDebug'...
✓ Built build\app\outputs\flutter-apk\app-debug.apk
Installing build\app\outputs\flutter-apk\app-debug.apk...
Waiting for sdk gphone64 x86 64 to report its views...
Syncing files to device sdk gphone64 x86 64...
```

---

## 🎯 What You'll See

### 1. Splash Screen (2 seconds)
- ADSSU branding
- Blue-red gradient
- Loading indicator

### 2. Onboarding Flow
- **Step 1:** Welcome screen
- **Step 2:** Language selection (Tagalog/English/Bisaya)
- **Step 3:** Registration form
- **Step 4:** Certificate choice

### 3. Dashboard
- User profile card
- Points & streak counter
- Today's focus characters
- Quick action buttons
- Leaderboard preview
- Badges section

---

## 🧪 Test the App

### Create a Test Account
1. Fill in registration form:
   - Name: `Test Student`
   - Email: `test@adssu.edu.ph`
   - Password: `password123`
   - Section: `ABEL 2-A`
2. Select "Yes" for certificate track
3. Click "Start Learning"

### Explore Features
- ✅ View dashboard with gamification elements
- ✅ Navigate between tabs (Learn, Review, Exam, Profile)
- ✅ Check points and streak counters
- ✅ View profile page

### Limitations (Without Full Setup)
- ❌ Stroke recognition (needs ML models)
- ❌ Audio playback (needs audio files)
- ❌ Real-time sync (needs Firebase)
- ❌ Certificate generation (needs PDF library)

---

## 🐛 Troubleshooting

### Issue: "No devices found"
**Solution:**
```bash
# List available devices
flutter devices

# If none, start an emulator:
# Android Studio → Tools → Device Manager → Create Device
```

### Issue: "Build failed"
**Solution:**
```bash
# Clean and rebuild
flutter clean
flutter pub get
flutter run
```

### Issue: "Firebase initialization error"
**Solution:**
- Temporarily comment out Firebase code in `lib/main.dart`
- Or complete Firebase setup (Step 3, Option B)

### Issue: "Asset not found"
**Solution:**
```bash
# Create missing directories
mkdir assets\models
mkdir assets\audio\hiragana
# etc.

# Rebuild
flutter clean
flutter run
```

---

## 📱 Next Steps

### Immediate (Today)
1. ✅ Get the app running
2. ✅ Test onboarding flow
3. ✅ Explore dashboard UI
4. ✅ Read `README.md` for full documentation

### This Week
1. Set up Firebase properly
2. Train ML models (see `ml_training/train_models.py`)
3. Implement stroke recognition canvas
4. Add audio files

### This Month
1. Complete all learning modules
2. Integrate payment gateways
3. Pilot with 10 ABEL students
4. Collect feedback

---

## 📚 Documentation

| Document | Purpose | Location |
|----------|---------|----------|
| **README.md** | Complete project overview | Root folder |
| **SETUP_GUIDE.md** | Detailed setup instructions | Root folder |
| **PROJECT_SUMMARY.md** | Executive summary & roadmap | Root folder |
| **train_models.py** | ML model training script | `ml_training/` |

---

## 🆘 Need Help?

### Quick Fixes
- **Flutter issues:** `flutter doctor -v`
- **Dependency conflicts:** Delete `pubspec.lock` and run `flutter pub get`
- **Firebase errors:** Check `google-services.json` placement

### Contact
- **ADSSU Dev Team:** dev@adssu.edu.ph
- **Flutter Community:** https://flutter.dev/community
- **Stack Overflow:** Tag your questions with `flutter`

---

## ✅ Success Checklist

After following this guide, you should have:

- [ ] Flutter app running on emulator/device
- [ ] Completed onboarding flow
- [ ] Accessed main dashboard
- [ ] Created test account
- [ ] Navigated all bottom tabs
- [ ] Viewed profile page

If all boxes are checked, **congratulations!** 🎉  
You're ready to start developing!

---

## 🎌 Ready to Build?

The foundation is set. Now it's time to:

1. **Implement stroke recognition** - Custom painter + ML inference
2. **Train ML models** - Collect data, run `train_models.py`
3. **Add content** - Hiragana/katakana data, audio files
4. **Test with users** - Recruit ABEL students for pilot

**Let's empower Filipino learners to master Japanese!** 💪

---

*Built with ❤️ for ADSSU ABEL Program*  
*Agusan del Sur State University*
