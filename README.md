# 🔥 FuelLog - Nutrition & Fitness Tracking App

<div align="center">

![FuelLog Logo](app/src/main/res/drawable/ic_fuellog_logo.png)

**A comprehensive nutrition and fitness tracking application built with Android (Kotlin) and ASP.NET Core Web API**

[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?&style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

</div>

---

## 📋 Table of Contents

- [Purpose of the App](#-purpose-of-the-app)
- [Design Considerations](#-design-considerations)
- [Key Features](#-key-features)
- [Innovative Features](#-innovative-features)
- [GitHub & GitHub Actions](#-github--github-actions)
- [Release Notes](#-release-notes)
- [Screenshots](#-screenshots)
- [Architecture](#-architecture)
- [Setup Instructions](#-setup-instructions)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)

---

## 🎯 Purpose of the App

**FuelLog** is a comprehensive nutrition and fitness tracking application designed to help users achieve their health and wellness goals. The app provides a seamless experience for tracking daily meals, monitoring calorie intake, accessing workout routines, and managing personal fitness data—all while supporting offline functionality and multi-language accessibility.

### Core Objectives:
- **Nutrition Tracking**: Enable users to log meals with AI-powered calorie estimation
- **Fitness Management**: Provide structured workout routines with detailed instructions
- **Progress Monitoring**: Track daily calorie consumption and fitness goals
- **Accessibility**: Support multiple languages (English, isiZulu, Afrikaans) for broader user reach
- **Offline-First**: Ensure functionality even without internet connectivity
- **Security**: Implement biometric authentication for secure access

---

## 🎨 Design Considerations

### User Experience (UX) Design

1. **Intuitive Navigation**
   - Bottom navigation bar for quick access to main features
   - Clear visual hierarchy with gradient backgrounds (Orange to Green)
   - Consistent Material Design 3 components throughout

2. **Accessibility**
   - Multi-language support with dynamic language switching
   - Biometric authentication for users with disabilities
   - High contrast color scheme for better visibility

3. **Offline-First Architecture**
   - Room database for local data persistence
   - WorkManager for background synchronization
   - Graceful degradation when API is unavailable

4. **Performance Optimization**
   - Lazy loading for meal history and workout lists
   - Image caching with Coil library
   - Efficient database queries with Room

5. **Modern UI/UX**
   - Jetpack Compose for declarative UI
   - Material Design 3 for modern aesthetics
   - Smooth animations and transitions
   - Responsive layouts for various screen sizes

### Technical Design

1. **MVVM Architecture**
   - Separation of concerns with ViewModels
   - Repository pattern for data management
   - Reactive UI updates with StateFlow/LiveData

2. **Security**
   - Biometric authentication integration
   - Encrypted SharedPreferences for sensitive data
   - JWT token-based API authentication
   - Firebase Authentication for secure login

3. **Scalability**
   - Modular code structure
   - Dependency injection ready
   - RESTful API design
   - MongoDB for flexible data storage

---

## ✨ Key Features

### Core Functionality

- ✅ **Google Single Sign-On (SSO)** via Firebase Authentication
- ✅ **Biometric Authentication** (Fingerprint/Face ID) with fallback
- ✅ **Offline Mode** with Room database and WorkManager sync
- ✅ **Push Notifications** via Firebase Cloud Messaging (FCM)
- ✅ **Multi-language Support**: English, isiZulu, Afrikaans
- ✅ **Settings Management** with remote API synchronization
- ✅ **Meal Logging** with calorie tracking
- ✅ **Recipe Ideas** with detailed instructions
- ✅ **Modern UI** with Jetpack Compose and Material Design 3

### Backend Features

- ✅ **MongoDB** (NoSQL) for persistent data storage
- ✅ **Azure Blob Storage** for user images and reports (with local fallback)
- ✅ **JWT Authentication** with Firebase token validation
- ✅ **RESTful API** with comprehensive endpoints
- ✅ **Batch Sync** endpoint for offline-to-online synchronization
- ✅ **Push Notification Service** integrated with FCM

---

## 🚀 Innovative Features

### 1. AI-Powered Calorie Tracker

**FuelLog** features an innovative AI-powered calorie tracking system that analyzes meals from both text descriptions and photos.

#### How It Works:

- **Text-Based Analysis**: Users can describe their meal in natural language, and the AI analyzes the description to estimate:
  - Total calories
  - Protein content (grams)
  - Carbohydrates (grams)
  - Fat content (grams)
  - Confidence score for accuracy

- **Photo-Based Analysis**: Users can take a photo of their meal, and the AI processes the image to:
  - Identify food items
  - Estimate portion sizes
  - Calculate nutritional information
  - Provide meal name suggestions

#### Technical Implementation:

```kotlin
// AI Meal Analyzer Service
object MealAnalyzer {
    suspend fun analyzeMealFromText(mealDescription: String): MealAnalysisResult
    suspend fun analyzeMealFromPhoto(bitmap: Bitmap): MealAnalysisResult
}
```

**Key Benefits:**
- Saves time by eliminating manual calorie entry
- Improves accuracy through AI-powered estimation
- Supports multiple input methods (text and photo)
- Provides confidence scores for transparency

**Future Enhancements:**
- Integration with OpenAI Vision API or Google Vision API
- Machine learning model training on food databases
- Personalized recommendations based on user history

---

### 2. Comprehensive Fitness Workouts

**FuelLog** includes a complete fitness module with structured workout routines designed for all fitness levels.

#### Features:

- **8 Pre-Built Workout Routines**:
  - Full Body HIIT (20 minutes)
  - Core Strength Builder (15 minutes)
  - Upper Body Strength (25 minutes)
  - Lower Body Power (20 minutes)
  - Cardio Blast (30 minutes)
  - Yoga Flow (20 minutes)
  - Pilates Core (15 minutes)
  - Stretch & Flexibility (15 minutes)

- **Detailed Workout Information**:
  - Duration and difficulty level
  - Estimated calories burned
  - Required equipment list
  - Target muscle groups
  - Step-by-step instructions
  - Visual workout images

- **User-Friendly Interface**:
  - Easy-to-browse workout cards
  - Filter by difficulty (Beginner, Intermediate, Advanced)
  - Detailed workout dialogs with full instructions
  - Visual indicators for equipment needs

#### Technical Implementation:

```kotlin
data class Workout(
    val id: String,
    val name: String,
    val duration: String,
    val difficulty: String,
    val calories: Int,
    val equipment: List<String>,
    val targetMuscles: List<String>,
    val instructions: List<String>,
    val imageUrl: String?
)
```

**Key Benefits:**
- No gym membership required (most workouts need minimal equipment)
- Structured routines for consistent progress
- Suitable for all fitness levels
- Clear instructions for proper form
- Calorie burn tracking integration

**Future Enhancements:**
- Custom workout creation
- Workout progress tracking
- Video demonstrations
- Integration with fitness wearables

---

## 🔄 GitHub & GitHub Actions

### GitHub Repository Utilization

**FuelLog** leverages GitHub for comprehensive version control, collaboration, and project management:

1. **Version Control**
   - Git branching strategy for feature development
   - Commit history tracking for all changes
   - Tag management for releases
   - Pull request workflow for code reviews

2. **Project Management**
   - Issues tracking for bugs and feature requests
   - Project boards for task organization
   - Milestones for release planning
   - Labels for categorization

3. **Documentation**
   - README.md for project overview
   - Code comments and documentation
   - API documentation
   - Setup and deployment guides

4. **Collaboration**
   - Code review process
   - Branch protection rules
   - Contributor guidelines
   - Discussion forums

### GitHub Actions CI/CD Pipeline

**FuelLog** implements automated CI/CD workflows using GitHub Actions for continuous integration and deployment:

#### Workflow 1: Android Build & Test

**File**: `.github/workflows/android.yml`

**Purpose**: Automatically build and test the Android application on every push and pull request.

**Features**:
- ✅ Automated Gradle build
- ✅ Unit test execution
- ✅ Instrumented test execution
- ✅ APK generation
- ✅ Artifact upload for download

**Workflow Steps**:
1. Checkout repository code
2. Set up JDK 17
3. Set up Android SDK
4. Cache Gradle dependencies
5. Run unit tests
6. Build debug APK
7. Upload APK as artifact

**Trigger Events**:
- Push to `main` branch
- Pull requests to `main` branch
- Manual workflow dispatch

#### Workflow 2: API Build & Test

**File**: `.github/workflows/api.yml`

**Purpose**: Automatically build and test the ASP.NET Core Web API.

**Features**:
- ✅ .NET SDK setup
- ✅ Dependency restoration
- ✅ Unit test execution
- ✅ API build verification
- ✅ Test coverage reporting

**Workflow Steps**:
1. Checkout repository code
2. Set up .NET 8 SDK
3. Restore NuGet packages
4. Build API project
5. Run unit tests
6. Generate test reports

**Trigger Events**:
- Push to `main` branch
- Pull requests to `main` branch
- Manual workflow dispatch

#### Workflow 3: Release Tag Creation

**File**: `.github/workflows/release-tag.yml`

**Purpose**: Create and push release tags for version management.

**Features**:
- ✅ Manual workflow trigger
- ✅ Tag creation with version number
- ✅ Tag push to repository
- ✅ Release notes generation

**Usage**:
1. Navigate to Actions → Create Release Tag
2. Click "Run workflow"
3. Enter version number
4. Tag is created and pushed

#### Benefits of GitHub Actions

1. **Automated Testing**: Ensures code quality before merging
2. **Early Bug Detection**: Catches issues in development phase
3. **Consistent Builds**: Reproducible build environment
4. **Time Savings**: Eliminates manual build and test processes
5. **Deployment Ready**: Artifacts ready for distribution
6. **Documentation**: Workflow runs serve as build documentation

#### GitHub Actions Best Practices Implemented

- ✅ Caching dependencies for faster builds
- ✅ Matrix builds for multiple Android versions (future)
- ✅ Secure secret management for credentials
- ✅ Conditional job execution
- ✅ Artifact retention policies
- ✅ Workflow status badges in README

---

## 📝 Release Notes

### Version 1.0.0 - Final Release (Current)

**Release Date**: [Current Date]

This is the final production release of FuelLog, featuring all core functionality and innovative features.

#### 🆕 New Features

##### Innovative Features Added

1. **AI-Powered Calorie Tracker** ⭐
   - Text-based meal analysis with automatic calorie estimation
   - Photo-based meal recognition (mock implementation ready for AI API integration)
   - Nutritional breakdown (protein, carbs, fat)
   - Confidence scoring for accuracy
   - Support for 20+ common food items
   - Quantity detection (small, large, double portions)

2. **Comprehensive Fitness Workouts** ⭐
   - 8 pre-built workout routines
   - Difficulty levels: Beginner, Intermediate, Advanced
   - Detailed step-by-step instructions
   - Equipment requirements listing
   - Target muscle group identification
   - Estimated calorie burn per workout
   - Visual workout cards with images

##### Core Features

3. **Multi-Language Support**
   - English (default)
   - isiZulu (isiZulu)
   - Afrikaans (Afrikaans)
   - Dynamic language switching without app restart
   - Language selector on login page
   - All UI strings localized

4. **Biometric Authentication**
   - Fingerprint authentication support
   - Face ID authentication support
   - Secure fallback mechanisms
   - Optional biometric login after Google Sign-In

5. **Offline-First Architecture**
   - Room database for local data storage
   - WorkManager for background synchronization
   - Offline meal logging
   - Automatic sync when connection restored

6. **Push Notifications**
   - Firebase Cloud Messaging integration
   - Welcome notifications
   - Meal logging confirmations
   - Custom notification channel

7. **Modern UI/UX**
   - Jetpack Compose implementation
   - Material Design 3 components
   - Gradient backgrounds (Orange to Green)
   - Smooth animations and transitions
   - Responsive layouts

#### 🔧 Improvements Since Prototype

1. **Language Switching**
   - Fixed language persistence issues
   - Improved language change workflow
   - Added language selector to login page
   - Proper context wrapping for all activities

2. **Database Operations**
   - Fixed SQLite errors in logout and save operations
   - Improved Room database initialization
   - Better error handling for database operations

3. **User Interface**
   - Redesigned home page with profile information
   - Enhanced quick actions grid with gradient cards
   - Improved settings page layout
   - Better visual feedback for user actions

4. **Authentication Flow**
   - Improved Google Sign-In integration
   - Better error handling for authentication failures
   - Enhanced biometric prompt flow

5. **Meal Logging**
   - Added notification on meal log
   - Improved AI analysis feedback
   - Better meal history display

6. **Settings Management**
   - Fixed settings save functionality
   - Improved logout process
   - Better data persistence

#### 🐛 Bug Fixes

- Fixed app crash on launch (WorkManager initialization issue)
- Fixed language not changing after selection
- Fixed logout button not working
- Fixed settings not saving properly
- Fixed SQLite database errors
- Fixed context wrapping issues
- Fixed notification permission handling

#### 🔒 Security Enhancements

- Improved biometric authentication security
- Enhanced encrypted storage for sensitive data
- Better token management
- Secure API communication

#### 📱 Platform Support

- Minimum SDK: Android 7.0 (API 24)
- Target SDK: Android 14 (API 34)
- Compiled with: Android SDK 36

---

## 📸 Screenshots

### Login Screen
![Login Screen](screenshots/login_screen.png)
*Multi-language login with Google Sign-In and biometric authentication*

### Home Dashboard
![Home Dashboard](screenshots/home_dashboard.png)
*Personalized dashboard with calorie tracking and quick actions*

### AI Calorie Tracker
![AI Calorie Tracker](screenshots/ai_calorie_tracker.png)
*AI-powered meal analysis from text or photo*

### Fitness Workouts
![Fitness Workouts](screenshots/fitness_workouts.png)
*Comprehensive workout routines with detailed instructions*

### Meal History
![Meal History](screenshots/meal_history.png)
*Track your meals and nutritional intake*

### Settings
![Settings](screenshots/settings.png)
*Customize your profile and app preferences*

---

## 🏗️ Architecture

### Android App (MVVM)

```
app/
├── ui/
│   ├── auth/          # Login, Registration
│   ├── components/    # Reusable UI components
│   └── theme/         # Material Design theme
├── data/
│   ├── local/         # Room entities, DAOs
│   └── remote/        # Retrofit API service
├── repository/        # Repository pattern
├── util/              # Helpers (Biometric, Locale, MealAnalyzer)
└── worker/            # WorkManager sync worker
```

### Backend API

```
Api/
├── Controllers/       # REST API endpoints
├── Models/           # MongoDB models
├── Services/         # Business logic (Auth, Blob, Push)
└── Data/             # MongoDB context
```

---

## 🚀 Setup Instructions

### Prerequisites

- Android Studio Hedgehog or later
- JDK 17 or later
- Android SDK (API 24+)
- .NET 8 SDK
- MongoDB (local or Atlas)
- Firebase project

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/FuelLog.git
   cd FuelLog
   ```

2. **Configure Firebase**
   - Add `google-services.json` to `app/` directory
   - Update `default_web_client_id` in `strings.xml`

3. **Configure MongoDB**
   - Update connection string in `Api/appsettings.json`

4. **Run the API**
   ```bash
   cd Api
   dotnet restore
   dotnet run
   ```

5. **Run the Android App**
   - Open project in Android Studio
   - Sync Gradle files
   - Run on device/emulator

For detailed setup instructions, see [SETUP.md](SETUP.md)

---

## 🛠️ Technologies Used

### Android
- **Kotlin** - Programming language
- **Jetpack Compose** - Modern UI toolkit
- **Material Design 3** - Design system
- **Room** - Local database
- **WorkManager** - Background sync
- **Retrofit** - HTTP client
- **Firebase Auth** - Authentication
- **Firebase Cloud Messaging** - Push notifications
- **BiometricPrompt** - Biometric authentication
- **Coroutines** - Asynchronous programming

### Backend
- **ASP.NET Core 8** - Web API framework
- **MongoDB** - NoSQL database
- **Azure Blob Storage** - File storage
- **JWT** - Authentication tokens
- **Firebase Admin SDK** - Push notifications
- **Swagger** - API documentation

---

## 📁 Project Structure

```
FuelLog/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/fuellog/
│   │   │   ├── ui/              # Activities, ViewModels
│   │   │   ├── data/            # Room entities, DAOs
│   │   │   ├── repository/      # Repository classes
│   │   │   ├── util/            # Helpers (AI, Biometric, Locale)
│   │   │   └── worker/          # WorkManager
│   │   └── res/
│   │       ├── values/          # English strings
│   │       ├── values-zu/       # isiZulu strings
│   │       └── values-af/       # Afrikaans strings
│   └── google-services.json
├── Api/
│   ├── Controllers/             # API endpoints
│   ├── Models/                  # MongoDB models
│   ├── Services/                # Business logic
│   └── Data/                    # MongoDB context
├── .github/workflows/          # CI/CD workflows
├── playstore/                   # Play Store assets
└── README.md
```

---

## 📄 License

This project is part of a final POE submission.

---

## 👤 Author

**Student Project - Final POE**

---

## 🙏 Acknowledgments

- Firebase for authentication and messaging
- MongoDB for database
- Azure for blob storage
- Jetpack Compose team
- All open-source contributors
- AI/ML community for inspiration on meal analysis

---

<div align="center">

**Built with ❤️ using Kotlin, Jetpack Compose, and ASP.NET Core**

[Report Bug](https://github.com/yourusername/FuelLog/issues) · [Request Feature](https://github.com/yourusername/FuelLog/issues)

</div>
