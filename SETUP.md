# AI Customer Support Portal - Setup & Configuration

## ⚠️ Demo State

This is a **demo application** with in-memory stubs. It runs out-of-the-box but uses:
- **In-memory AI engine** (not real LLM)
- **SharedPreferences** storage (not database)
- **Hardcoded admin password** `admin123` (demo only, not secure)

**For production**, follow the sections below.

## Prerequisites

- Flutter 3.38+
- Dart 3.0+
- (Optional) Google Account for Gemini API
- (Optional) Firebase project

## ⚡ Quick Start (Demo)

### 1. Install Dependencies

```bash
cd aicsp
flutter pub get
```

### 2. Run the App

```bash
flutter run -d chrome
```

That's it! The app works immediately with:
- ✅ Chat with AI (in-memory echo stub)
- ✅ Knowledge base pre-seeded with samples
- ✅ Admin login with password: `admin123`
- ✅ Full UI and state management
- ✅ Conversation history persisted locally

No API keys needed for demo mode.

## 🔐 Demo Credentials (⚠️ For Dev Only)

- **Admin Password:** `admin123`
- **Location:** `lib/presentation/providers/auth_provider.dart` (line 28)
- **WARNING:** Never use hardcoded passwords in production

To change demo password during development:
```dart
// lib/presentation/providers/auth_provider.dart
if (password == 'your_new_password') {  // Change this
  state = const AuthState(isLoggedIn: true, isAdmin: true);
}
```

## 🚀 For Production: Integrate Real LLM

### Option A: Google Gemini (Easiest)

1. Get free API key: https://aistudio.google.com/app/apikey

2. Update `lib/presentation/providers/dependency_injection.dart`:

```dart
// Replace the demo stub with real Gemini:
final aiEngineServiceProvider = Provider<AIEngineInterface>((ref) {
  const apiKey = String.fromEnvironment('GOOGLE_API_KEY');
  final model = GenerativeModel(
    model: 'gemini-1.5-flash',
    apiKey: apiKey,
  );
  return AIEngineService(
    model: model,
    config: const AIEngineConfig(modelName: 'gemini-1.5-flash'),
  );
});
```

3. Run with your API key:
```bash
flutter run --dart-define=GOOGLE_API_KEY=your_api_key_here -d chrome
```

### Option B: OpenAI

1. Add package:
```bash
flutter pub add openai
```

2. Create `OpenAIEngineService` implementing `AIEngineInterface`

3. Wire into `dependency_injection.dart`

### Option C: Other LLM (Claude, local models, etc.)

Implement `AIEngineInterface` and wire into DI.

## 🔑 For Production: Secure Authentication

**Current code (⚠️ insecure demo):**
```dart
if (password == 'admin123') {  // Bad!
  state = const AuthState(isLoggedIn: true, isAdmin: true);
}
```

**Replace with one of:**

### Option 1: Firebase Authentication

```dart
import 'package:firebase_auth/firebase_auth.dart';

Future<void> signInAsAdmin({required String email, required String password}) async {
  try {
    final userCredential = await FirebaseAuth.instance.signInWithEmailAndPassword(
      email: email,
      password: password,
    );
    final isAdmin = await checkAdminRole(userCredential.user!.uid);
    state = AuthState(isLoggedIn: true, isAdmin: isAdmin);
  } catch (e) {
    state = const AuthState(isLoggedIn: false, isAdmin: false);
  }
}
```

### Option 2: Custom Backend

```dart
Future<void> signInAsAdmin({required String email, required String password}) async {
  try {
    const backendUrl = 'https://your-backend.com/auth/signin';
    final response = await Dio().post(
      backendUrl,
      data: {'email': email, 'password': password},
    );
    final token = response.data['token'];
    final isAdmin = response.data['isAdmin'] ?? false;
    
    // Store token securely
    await _secureStorage.write(key: 'auth_token', value: token);
    
    state = AuthState(isLoggedIn: true, isAdmin: isAdmin);
  } catch (e) {
    state = const AuthState(isLoggedIn: false, isAdmin: false);
  }
}
```

## 💾 For Production: Database

Replace `SharedPreferences` with a proper database:

### Option 1: Isar (Recommended for Flutter)

```bash
flutter pub add isar isar_flutter_libs
dart pub add -d isar_generator build_runner
```

### Option 2: Firebase Firestore

```bash
flutter pub add cloud_firestore firebase_core
```

### Option 3: SQLite

```bash
flutter pub add sqflite
```

## 🔌 Understanding the DI Setup

All production wiring happens in one file: `lib/presentation/providers/dependency_injection.dart`

**Key insight:** To switch from demo to production, update that ONE file with real implementations.

## 📁 Project Structure

```
lib/
├── core/                    # Constants, errors, utils
├── domain/                  # Business logic, entities, abstract repos
├── data/
│   ├── ai_engine/          # AI service implementations
│   │   ├── services/
│   │   │   ├── ai_engine_interface.dart  ← Abstraction
│   │   │   ├── ai_engine_service.dart    ← Real Gemini
│   │   │   ├── ai_engine_stub.dart       ← Demo stub (current)
│   │   │   └── conversation_manager.dart
│   ├── datasources/
│   │   ├── datasources.dart              ← Interfaces
│   │   ├── in_memory_data_source.dart    ← Demo (current)
│   │   └── local_data_source_impl.dart   ← Real (SharedPrefs)
│   └── repositories/
└── presentation/
    ├── providers/
    │   └── dependency_injection.dart     ← Wire it all here!
    ├── screens/
    └── main.dart
```

## 🚀 Running on Different Platforms

```bash
# Web (recommended)
flutter run -d chrome

# Android
flutter run -d android

# iOS
flutter run -d ios

# Desktop
flutter run -d windows  # or macos, linux
```

## ✅ Production Checklist

- [ ] Replace hardcoded `admin123` with secure authentication
- [ ] Integrate real LLM (Gemini, OpenAI, etc.)
- [ ] Use proper database instead of SharedPreferences
- [ ] Store API keys in environment variables
- [ ] Implement error logging and monitoring
- [ ] Add rate limiting on AI API calls
- [ ] Test on all target platforms
- [ ] Set up CI/CD pipeline
- [ ] Deploy any backend services
- [ ] Monitor usage and costs

## 📚 Resources

- **Flutter:** https://flutter.dev/docs
- **Riverpod:** https://riverpod.dev
- **Google Gemini:** https://ai.google.dev/docs
- **Firebase:** https://firebase.google.com/docs
- **Isar DB:** https://isar.dev

## 🆘 Troubleshooting

| Issue | Solution |
|-------|----------|
| Flutter not found | Install: https://flutter.dev/docs/get-started/install |
| Build errors | `flutter clean && flutter pub get` |
| Can't login | Use password: `admin123` |
| KB not persisting | Check `SharedPreferences.getInstance()` |
| Provider errors | Verify `dependency_injection.dart` |

---

See [README.md](README.md) for feature overview and [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
