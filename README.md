# AgriCare Hub - Smart Farming Mobile Application

A premium, fully interactive mobile application developed in Flutter for farmers and agricultural officers. This application features a curated design system with dark green gradients, dynamic micro-interactions, local databases, and dual dashboards.

## Features

1. **Splash Screen**: Glowing green design system with leaf and lightning logo and CTA entry.
2. **Language Selection**: Dynamic translation support for English, Sinhala (සිංහල), and Tamil (தமிழ்).
3. **Responsive Home Page**: Localized greetings, real-time weather summaries, and service panels.
4. **Role Selection**: Direct entry to onboarding for Farmers or Agricultural Officers.
5. **Farmer Dashboard**: 
   - Crop registration and detail log views.
   - Disease diagnosis submission system.
   - Dynamic Fertilizer Calculator (NPK compound calculations).
   - District-based agricultural advisory broadcast feed.
   - Real-time chat messaging channels with assigned agricultural officers.
6. **Agri Officer Dashboard**:
   - Manage regional farmer lists and contact coordinates.
   - Process pending registration approvals.
   - Check district crop yield shares charts.
   - Review disease reports and submit recommendations.
   - Broadcast advisories and warnings.
   - Generate stats reports.

---

## Getting Started

### Prerequisites

Make sure you have the [Flutter SDK](https://docs.flutter.dev/get-started/install) installed on your machine.

### Installation & Run

1. Open your terminal or Command Prompt inside this folder:
   ```bash
   cd "c:\Users\lasan\OneDrive\Desktop\Agri care hub  m"
   ```

2. Generate the native Android/iOS platform folders (if you haven't already):
   ```bash
   flutter create .
   ```
   *Note: This command generates the platform-specific runners without overwriting your code in the `lib` folder or the `pubspec.yaml` dependencies.*

3. Get packages:
   ```bash
   flutter pub get
   ```

4. Run the app:
   ```bash
   flutter run
   ```

---

## Backend & Database Connectivity (Firebase Setup)

By default, the app runs in **Offline/Local Database Mode** using `SharedPreferences`. Any crops you register, disease reports you submit, or advisories you publish are saved locally on your device and will be there when you restart the app.

To connect the application to your live cloud **Firebase** instance:

### Step 1: Create a Firebase Project
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Create a new project named `AgriCare Hub`.
3. Enable **Authentication** (Email/Password provider).
4. Enable **Cloud Firestore** Database.

### Step 2: Configure Platforms

#### For Android:
1. Register your Android app inside Firebase with package name (e.g. `com.example.agri_care_hub`).
2. Download `google-services.json` and place it in:
   `android/app/google-services.json`
3. Add the Google services plugin to your build files:
   - In `android/build.gradle` (project level):
     ```gradle
     dependencies {
       classpath 'com.google.gms:google-services:4.4.1'
     }
     ```
   - In `android/app/build.gradle` (app level):
     ```gradle
     apply plugin: 'com.google.gms.google-services'
     ```

#### For iOS:
1. Register your iOS app in Firebase.
2. Download `GoogleService-Info.plist` and place it in the Runner folder using Xcode.

### Step 3: Run Flutter Auto-Configuration (Alternative)
If you have the Firebase CLI installed, you can simply run:
```bash
flutterfire configure
```
This will automatically generate the firebase configurations and create a `firebase_options.dart` file.

Once config files are found, the app's `DatabaseService` will automatically detect them and switch from **Offline Mode** to **Online Firebase Mode** on launch!
