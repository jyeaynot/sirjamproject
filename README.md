# ADSSU Japanese Learning App
## ML-Enhanced Mobile Application for Japanese Character Acquisition

**A Gamified Approach for Filipino Learners**  
*Agusan del Sur State University (ADSSU) - ABEL Program*

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Research Context](#research-context)
3. [Features](#features)
4. [Architecture](#architecture)
5. [Technology Stack](#technology-stack)
6. [Installation & Setup](#installation--setup)
7. [Machine Learning Models](#machine-learning-models)
8. [Gamification System](#gamification-system)
9. [Certificate System](#certificate-system)
10. [API Reference](#api-reference)
11. [Development Roadmap](#development-roadmap)
12. [Research Alignment](#research-alignment)
13. [Contributing](#contributing)
14. [License](#license)

---

## 🎯 Project Overview

This application is designed to enhance hiragana and katakana acquisition among ABEL (Associate in Business Education with Local Language) students at Agusan del Sur State University through:

- **ML-based handwriting recognition** using TensorFlow Lite CNN models
- **Gamified learning experience** with points, badges, leaderboards, and adaptive difficulty
- **Spaced Repetition System (SRS)** with Bayesian forgetting curves
- **ADSSU-issued certificates** as conversion triggers for premium users
- **Offline-first design** for internet variability in Agusan del Sur province

### Target Conversion Funnel
```
Awareness (100 students) 
    ↓
Activation (80 students) 
    ↓
Engagement (60 students) 
    ↓
Certificate Interest (40 students) 
    ↓
Conversion (12-15 paid users @ ₱299 or ₱199/mo)
    ↓
Certificate Issued (10-12 students)
```

**Target Conversion Rate:** 12-15%

---

## 🔬 Research Context

This project addresses the following research questions:

1. **RQ #1:** What are the functional requirements for an ML-enhanced Japanese learning app?
2. **RQ #2:** How does gamification affect learner engagement and retention?
3. **RQ #3:** What is the precision, recall, and F1-score of the handwriting recognition model?
4. **RQ #4:** How effective is the SRS algorithm with Filipino learner priors?
5. **RQ #5:** What are the Technology Acceptance Model (TAM) scores for perceived usefulness and ease of use?

### ADDIE Model Implementation

| Phase | Activities | Deliverable |
|-------|-----------|-------------|
| **Analysis** | Survey ABEL students (n=50), collect stroke samples | ML training data, user personas |
| **Design** | Wireframes, gamification rules, certificate template | Freemium flow design |
| **Development** | Flutter + CNN training + Firebase | MVP with 46 hiragana |
| **Implementation** | Pilot with 30 ABEL students | First ADSSU certificate issued |
| **Evaluation** | Pre/post test, TAM survey, confusion matrix | Published study |

---

## ✨ Features

### Core Learning Features

#### 1. Hiragana Module (FR-01)
- 46 basic hiragana characters
- 25 modified forms (dakuten, handakuten)
- Real-time stroke order recognition
- Native audio pronunciation (male/female)
- Tagalog/English/Bisaya translations

#### 2. Katakana Module (FR-02)
- 46 basic katakana characters
- 25 modified forms
- Visual similarity analysis (e.g., ソ vs ン, シ vs ツ)
- Confusion matrix tracking

#### 3. ML Handwriting Recognition (FR-03)
- CNN-based character classification
- On-device inference (<200ms latency)
- Stroke-by-stroke feedback
- Ghost guide overlay for struggling learners

#### 4. Audio Learning (FR-04)
- Native speaker pronunciation
- Listening quizzes with ML adaptation
- Speed adjustment for struggling users

### Gamification Features (FR-05)

#### Points System
- **+10 points** per correct stroke
- **+50 points** per 5-streak bonus
- **Double points booster** (₱29 premium feature)

#### Badges & Achievements
- 🥉 **Hiragana Novice**: Complete first 10 characters
- 🥇 **Katakana Master**: Master all 46 katakana
- 🔥 **7-Day Sensei**: Maintain 7-day streak
- ⚡ **Speed Learner**: Complete lesson in under 5 minutes
- 🎯 **Perfect Stroke**: 100% accuracy on complex character

#### Leaderboards
- Section-based rankings (e.g., ABEL 2-A)
- Weekly point competitions
- Top 5% get free exam retake

#### Adaptive Difficulty
- ML increases review frequency for weak characters
- "Ultra Mode" unlock for premium users
- Personalized learning paths

### Personalization (FR-06)

#### ML-Driven Learning Paths
- Error clustering analysis:
  - **Stroke-order errors**: 右 vs 左
  - **Visual similarity**: ぬ, ね, れ
  - **Auditory confusion**: じ vs ぢ
- Bayesian SRS scheduling
- Weakness-targeted drills

### Certificate System (FR-07)

#### ADSSU Certificate Requirements
- Pass ML-proctored exam with ≥90% score
- Complete all hiragana & katakana modules
- Exam format:
  - 20 random hiragana (write)
  - 20 random katakana (recognize)
- Retake allowed after 24 hours

#### Certificate Features
- QR code verification at `adssu.edu.ph/verify`
- Blockchain hash for anti-forgery
- Lifetime validity
- PDF download with ADSSU seal

### Progress Dashboard (FR-08)
- Real-time sync with Firebase
- Certificate progress tracker (paywall at 80%)
- Study statistics
- Confusion matrix visualization

---

## 🏗️ Architecture

### Project Structure

```
japanese_learning_app/
├── lib/
│   ├── main.dart                          # App entry point
│   ├── models/
│   │   ├── user_model.dart                # User data structure
│   │   ├── character_model.dart           # Japanese character & progress
│   │   └── gamification_model.dart        # Badges, achievements, leaderboard
│   ├── screens/
│   │   ├── onboarding_screen.dart         # Multi-step registration
│   │   ├── dashboard_screen.dart          # Main home screen
│   │   ├── learn_screen.dart              # Character practice
│   │   ├── review_screen.dart             # SRS review sessions
│   │   ├── exam_screen.dart               # Certificate exam
│   │   └── profile_screen.dart            # User profile & settings
│   ├── services/
│   │   ├── auth_service.dart              # Firebase authentication
│   │   └── user_progress_service.dart     # Progress tracking & SRS
│   ├── ml/
│   │   ├── ml_service.dart                # TensorFlow Lite inference
│   │   └── srs_service.dart               # Spaced repetition algorithm
│   ├── gamification/
│   │   └── gamification_provider.dart     # Points, badges, streaks
│   └── utils/
│       ├── constants.dart                 # App-wide constants
│       └── app_theme.dart                 # ADSSU-themed styling
├── assets/
│   ├── models/                            # TFLite models
│   │   ├── hiragana_cnn.tflite
│   │   └── katakana_cnn.tflite
│   ├── audio/                             # Pronunciation files
│   ├── images/                            # UI assets
│   └── fonts/                             # NotoSansJP, ADSSU font
└── pubspec.yaml                           # Dependencies
```

### Data Flow

```
User draws character
    ↓
Canvas captures stroke data
    ↓
Preprocess to 48x48 grayscale
    ↓
TensorFlow Lite CNN inference
    ↓
Prediction + confidence score
    ↓
Update CharacterProgress (Firestore)
    ↓
SRS calculates next review date
    ↓
Award points & check badges
    ↓
Update leaderboard
```

---

## 💻 Technology Stack

### Frontend
- **Flutter**: Cross-platform framework (Android 10+, iOS 13+)
- **Provider**: State management
- **Custom Painters**: Stroke drawing canvas

### Machine Learning
- **TensorFlow Lite**: On-device CNN inference
- **Model Architecture**: 3 Conv2D + MaxPool + 2 Dense layers
- **Input**: 48x48 grayscale images
- **Output**: 46 classes (hiragana/katakana)
- **Target Metrics**: Precision ≥0.92, Recall ≥0.90, F1 ≥0.91

### Backend
- **Firebase Authentication**: Email/password login
- **Cloud Firestore**: Real-time database
- **Firebase Storage**: Audio files, certificates
- **Firebase Analytics**: User behavior tracking

### Offline Support
- **Hive**: Local NoSQL database
- **80% features available offline**: Learning, practice, progress tracking
- **Sync on reconnect**: Automatic Firestore sync

### Payment Integration
- **GCash**: Philippine e-wallet
- **PayMaya**: Alternative payment
- **Bank Transfer**: ADSSU-accredited banks

### Certificate Security
- **QR Code**: Verification link
- **Polygon Blockchain**: Lightweight hash storage
- **ADSSU Verification Portal**: `adssu.edu.ph/verify`

---

## 🚀 Installation & Setup

### Prerequisites
- Flutter SDK 3.0+
- Android Studio / VS Code
- Firebase account
- Android device (API 29+) or iOS simulator

### Step 1: Clone Repository
```bash
git clone https://github.com/adssu/japanese-learning-app.git
cd japanese_learning_app
```

### Step 2: Install Dependencies
```bash
flutter pub get
```

### Step 3: Firebase Configuration

1. Create a new Firebase project: `adssu-japanese-learning`
2. Enable Authentication (Email/Password)
3. Create Cloud Firestore database
4. Download `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
5. Place files in:
   - `android/app/google-services.json`
   - `ios/Runner/GoogleService-Info.plist`

6. Update `lib/main.dart` with your Firebase credentials:
```dart
await Firebase.initializeApp(
  options: const FirebaseOptions(
    apiKey: "YOUR_API_KEY",
    appId: "YOUR_APP_ID",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    projectId: "adssu-japanese-learning",
  ),
);
```

### Step 4: Train ML Models

See [Machine Learning Models](#machine-learning-models) section for training instructions.

Place trained models in:
- `assets/models/hiragana_cnn.tflite`
- `assets/models/katakana_cnn.tflite`

### Step 5: Run the App
```bash
flutter run
```

---

## 🤖 Machine Learning Models

### CNN Architecture

```python
# Hiragana/Katakana Recognition Model
model = Sequential([
    Conv2D(32, (3,3), activation='relu', input_shape=(48,48,1)),
    MaxPooling2D((2,2)),
    
    Conv2D(64, (3,3), activation='relu'),
    MaxPooling2D((2,2)),
    
    Conv2D(64, (3,3), activation='relu'),
    MaxPooling2D((2,2)),
    
    Flatten(),
    Dense(128, activation='relu'),
    Dense(46, activation='softmax')  # 46 characters
])
```

### Training Data Collection

**Target:** 10,000 stroke samples per character (460,000 total)

**Sources:**
1. **Simulated Data** (60%): Generate variations using rotation, scaling, noise
2. **ADSSU Student Collection** (40%): Real strokes from pilot study (n=30)

### Training Script (Python)

```python
import tensorflow as tf
from tensorflow.keras import layers

# Load and preprocess data
train_dataset = tf.data.Dataset.from_tensor_slices((X_train, y_train))
train_dataset = train_dataset.batch(32).shuffle(1000)

# Compile model
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Train
history = model.fit(
    train_dataset,
    epochs=50,
    validation_data=(X_val, y_val),
    callbacks=[
        tf.keras.callbacks.EarlyStopping(patience=5),
        tf.keras.callbacks.ModelCheckpoint('best_model.h5')
    ]
)

# Convert to TFLite
converter = tf.lite.TFLiteConverter.from_keras_model(model)
tflite_model = converter.convert()

with open('hiragana_cnn.tflite', 'wb') as f:
    f.write(tflite_model)
```

### Confusion Matrix Analysis

The app tracks frequent misclassifications:

```dart
// Example: User confuses ソ and ン
{
  'characterId': 'katakana_so',
  'errorTypes': {
    'visual_similarity': 5,  // High visual confusion
    'stroke_order': 1
  }
}

// ML automatically inserts targeted drills
```

### SRS Algorithm (Bayesian Forgetting Curve)

```dart
// Calculate retention probability
double calculateRetentionProbability({
  required int totalAttempts,
  required int successfulAttempts,
}) {
  final alpha = 2.0 + successfulAttempts;  // Prior + successes
  final beta = 5.0 + (totalAttempts - successfulAttempts);  // Prior + failures
  return alpha / (alpha + beta);
}

// SRS intervals (days)
const srsIntervals = [1, 3, 7, 14, 30, 60, 90];
```

---

## 🎮 Gamification System

### Self-Determination Theory (SDT) Mapping

| SDT Need | Gamification Feature | Conversion Angle |
|----------|---------------------|------------------|
| **Competence** | Mastery badges + ML feedback | "Show ADSSU certificate to employers" |
| **Autonomy** | Choose character order | Paid: unlock any order |
| **Relatedness** | Barangay/class battles | Invite classmates → both get free trial |

### Points Economy

| Action | Points | Notes |
|--------|--------|-------|
| Correct stroke | +10 | Base reward |
| 5-streak bonus | +50 | Every 5 consecutive days |
| Complete lesson | +100 | All characters in set |
| Perfect accuracy | +25 | No mistakes in session |
| Help classmate | +30 | Community building |

### Premium Features

| Feature | Free | Premium |
|---------|------|---------|
| Daily reviews | 30/day | Unlimited |
| Ghost guide uses | 5 total | Unlimited |
| Character order | Fixed | Any order |
| Streak repair | ❌ | ₱19/repair |
| Points booster | ❌ | ₱29/booster |
| ML Coach | ❌ | Unlock after 7-day streak |
| Exam attempts | ₱299 each | Included in ₱199/mo |

---

## 📜 Certificate System

### Sample ADSSU Certificate

```
AGUSAN DEL SUR STATE UNIVERSITY  
College of Business Education  
Associate in Business Education with Local Language (ABEL)  

CERTIFICATE OF COMPETENCY  
Japanese Language Fundamentals (Hiragana & Katakana)  

This is to certify that [FULL NAME]  
has successfully completed the ML-enhanced gamified course  
with 94% accuracy and stroke-order proficiency.  

Certificate ID: ADSSU-JP-2025-XXXX  
Verify at: adssu.edu.ph/verify  

Issued: [Date]  
Valid until: Lifetime  

[QR Code with blockchain hash]  

_________________  
Dean, College of Business Education  
Agusan del Sur State University
```

### Certificate Generation Code

```dart
import 'package:pdf/pdf.dart';
import 'package:pdf/widgets.dart' as pw;
import 'package:qr_flutter/qr_flutter.dart';

Future<pw.Document> generateCertificate({
  required String studentName,
  required double accuracy,
  required DateTime issueDate,
}) async {
  final pdf = pw.Document();
  
  pdf.addPage(
    pw.Page(
      pageFormat: PdfPageFormat.a4,
      build: (context) {
        return pw.Container(
          decoration: pw.BoxDecoration(
            gradient: pw.LinearGradient(
              colors: [PdfColor(1, 0.97, 0.88), PdfColor(1, 0.93, 0.7)],
            ),
          ),
          child: pw.Column(
            children: [
              pw.Text('ADSSU Certificate', style: pw.TextStyle(fontSize: 32)),
              pw.Text(studentName, style: pw.TextStyle(fontSize: 24)),
              pw.Text('Accuracy: ${accuracy.toStringAsFixed(1)}%'),
              // Add QR code, signatures, etc.
            ],
          ),
        );
      },
    ),
  );
  
  return pdf;
}
```

---

## 📊 API Reference

### Firebase Collections

#### `users`
```json
{
  "userId": "string",
  "email": "string",
  "fullName": "string",
  "adssuSection": "ABEL 2-A",
  "preferredLanguage": "Tagalog",
  "isPremium": false,
  "totalPoints": 0,
  "currentStreak": 0,
  "earnedBadges": []
}
```

#### `progress`
```json
{
  "characterId": "hiragana_a",
  "userId": "string",
  "totalAttempts": 15,
  "successfulAttempts": 12,
  "accuracy": 0.80,
  "srsLevel": 2,
  "nextReviewDate": "2025-04-10T00:00:00Z",
  "retentionProbability": 0.75
}
```

#### `leaderboard`
```json
{
  "userId": "string",
  "userName": "Maria Santos",
  "adssuSection": "ABEL 2-A",
  "rank": 1,
  "totalPoints": 2450,
  "weeklyPoints": 350
}
```

#### `confusion_matrix`
```json
{
  "section": "ABEL 2-A",
  "characterConfusions": {
    "katakana_so": {
      "confused_with": "katakana_n",
      "count": 15
    }
  }
}
```

---

## 🗺️ Development Roadmap

### Month 1-2: Analysis Phase
- [ ] Survey ABEL students (n=50)
- [ ] Collect initial stroke samples (5,000)
- [ ] Define ML character classes
- [ ] Create user personas

### Month 3-4: Design Phase
- [ ] Finalize wireframes
- [ ] Design gamification rules
- [ ] Create ADSSU certificate template
- [ ] Map freemium conversion flow

### Month 5-7: Development Phase
- [ ] Build Flutter UI (all screens)
- [ ] Train CNN models (target F1 ≥0.91)
- [ ] Implement Firebase backend
- [ ] Integrate SRS algorithm
- [ ] Add offline support (Hive)

### Month 8: Implementation Phase
- [ ] Pilot with 30 ABEL students
- [ ] Collect feedback & iterate
- [ ] Issue first ADSSU certificates
- [ ] Monitor conversion funnel

### Month 9-10: Evaluation Phase
- [ ] Conduct pre/post tests
- [ ] Administer TAM survey
- [ ] Analyze confusion matrices
- [ ] Publish research findings

---

## 📚 Research Alignment

### Functional Requirements (RQ #1)

| Req ID | Description | Status |
|--------|-------------|--------|
| FR-01 | Hiragana learning module | ✅ Implemented |
| FR-02 | Katakana learning module | ✅ Implemented |
| FR-03 | Real-time stroke recognition | ✅ Implemented |
| FR-04 | Native audio pronunciation | ⏳ Pending audio files |
| FR-05 | Gamification system | ✅ Implemented |
| FR-06 | Personalized learning paths | ✅ Implemented |
| FR-07 | Certificate issuance | ⏳ Pending blockchain |
| FR-08 | Progress dashboard | ✅ Implemented |

### Non-Functional Requirements

| NFR | Target | Status |
|-----|--------|--------|
| Offline support | 80% features | ✅ Hive integration |
| ML latency | <200ms/stroke | ⏳ Needs testing |
| Device coverage | Android 10+, 2GB RAM | ✅ Min specs set |
| Data privacy | No cloud stroke storage | ✅ On-device only |
| Certificate security | QR + blockchain | ⏳ Polygon integration pending |

### TAM Survey Items (RQ #5)

**Perceived Usefulness (Target: ≥4.2/5)**
1. The app improves my hiragana writing accuracy.
2. The app helps me prepare for ADSSU Japanese certification.
3. ML feedback is more useful than a textbook.

**Perceived Ease of Use (Target: ≥4.0/5)**
1. Stroke input is easy even on my phone screen.
2. I can navigate without instruction.
3. Gamification does not distract me.

---

## 🤝 Contributing

### For ADSSU Developers

1. Fork the repository
2. Create feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -m 'Add your feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Submit Pull Request

### Code Standards
- Follow Dart lints (`flutter analyze`)
- Write unit tests for ML algorithms
- Document all public APIs
- Use ADSSU theme colors

### Research Collaboration
Contact the ABEL program coordinator at ADSSU College of Business Education for research partnerships.

---

## 📄 License

This project is developed as part of the academic requirements for the Associate in Business Education with Local Language (ABEL) program at Agusan del Sur State University.

**Acknowledgment:**  
*This study is conducted in partial fulfillment of the requirements for the Associate in Business Education with Local Language (ABEL) program at Agusan del Sur State University (ADSSU), College of Business Education.*

---

## 📞 Contact

**Agusan del Sur State University**  
College of Business Education  
ABEL Program  

For technical support: `dev@adssu.edu.ph`  
For research inquiries: `abel.research@adssu.edu.ph`

---

## 🙏 Acknowledgments

- ADSSU College of Business Education faculty
- ABEL student participants (pilot study)
- TensorFlow Lite team for on-device ML
- Flutter community for cross-platform excellence

---

**Built with ❤️ for Filipino Japanese learners**  
*ADSSU - Shaping Future Business Leaders*
