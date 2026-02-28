# AI Customer Support Portal

A Flutter application implementing **Clean Architecture** for an AI-powered customer support chatbot. Built with **Riverpod 3.0** for state management and designed for easy LLM integration.

## ⚠️ Demo Status

This is a **demo/reference implementation** with an in-memory AI stub. For production use:
- Integrate a real LLM: **Google Gemini**, OpenAI GPT, Claude, etc.
- Replace in-memory storage with persistent database
- Implement secure authentication (Firebase Auth, custom backend)
- See [Integrating LLMs](#integrating-llms) below

## 🎯 Core Features

✅ **Chat Interface** - Multi-turn conversation with the AI  
✅ **Knowledge Base Manager** - Add/edit/search support articles (admin only)  
✅ **Conversation History** - Persisted locally via SharedPreferences  
✅ **Semantic Search** - Search KB by relevance (implemented, extensible)  
✅ **Conversation Memory** - Intelligent context window management  
✅ **Clean Architecture** - Separates concerns across 4 distinct layers  
✅ **Type-Safe** - Full Dart typing with domain-driven design  
✅ **Streaming Ready** - UI supports token-by-token LLM responses  

## 🏗️ Architecture

### Layered Structure
```
Presentation Layer (UI/UX)
    ↓ (depends on)
Domain Layer (Business Rules)
    ↓ (depends on)
Data Layer (Repositories & AI Engine)
    ↓ (depends on)
Core Layer (Utilities & Errors)
```

### Key Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **AI Engine** | `lib/data/ai_engine/` | LLM streaming, embeddings, prompts |
| **Chat Screen** | `lib/presentation/screens/chat/` | User chat interface |
| **Knowledge Base** | `lib/presentation/screens/knowledge_base/` | KB management UI (Admin login required to edit) |
| **Repositories** | `lib/data/repositories/` | Data access abstraction |
| **Providers** | `lib/presentation/providers/` | Riverpod state management |

## 📦 Tech Stack

- **Flutter 3.38+**
- **Riverpod 3.0** - State management & dependency injection
- **google_generative_ai** - Gemini LLM integration
- **firebase_vertex_ai** - Embeddings & semantic search
- **flutter_markdown** - Render formatted AI responses
- **speech_to_text** - Voice input
- **SharedPreferences** - Local caching
- **Dio** - HTTP networking
- **dartz** - Functional error handling (Either pattern)

## 🚀 Quick Start

### 1. Prerequisites
```bash
flutter --version  # 3.38.0+
dart --version     # 3.0.0+
```

### 2. Install Dependencies
```bash
cd aicsp
flutter pub get
```

### 3. Run Application (Demo Mode)
```bash
flutter run -d chrome  # or -d android, -d ios, etc.
```

**Demo Credentials:**
- Admin Password: `admin123`
- ⚠️ **For production:** Replace with real authentication

### 4. [OPTIONAL] Integrate a Real LLM
See [Integrating LLMs](#integrating-llms) section below

## 💡 How It Works

### Chat Flow
```
1. User types message → ChatScreen
2. Message saved → ChatHistoryProvider  
3. Send message → SendChatMessageUsecase
4. Fetch KB context → LocalDataSource
5. Stream response → AIEngineService
6. Transform to domain entities → ChatMessage stream
7. Update UI → Real-time message display
```

### AI Engine Interface
```
Repository
  ├─→ Fetch knowledge base context
  ├─→ Get conversation history
  ├─→ Render prompt template
  ├─→ Stream from AI Engine
  └─→ Transform to domain entities
      └─→ Return Either<Failure, Stream<ChatMessage>>
```

## 📁 Project Structure

```
lib/
├── core/                          # Cross-cutting concerns
│   ├── constants/app_constants.dart
│   ├── errors/failures.dart       # Domain failure types
│   ├── usecases/usecase.dart      # Base UseCase
│   └── utils/
│
├── domain/                        # Business logic (framework-independent)
│   ├── entities/
│   │   ├── chat_message.dart
│   │   └── knowledge_base_item.dart
│   ├── repositories/              # Abstract interfaces
│   │   ├── chat_repository.dart
│   │   └── knowledge_base_repository.dart
│   └── usecases/
│       ├── send_chat_message.dart
│       └── search_knowledge_base.dart
│
├── data/                          # External API, DB, cache access
│   ├── ai_engine/                 # 🔑 CORE LLM INTEGRATION
│   │   ├── models/ai_models.dart                    # Config & response models
│   │   ├── services/
│   │   │   ├── ai_engine_service.dart              # Streaming LLM
│   │   │   ├── vertex_ai_service.dart              # Embeddings & search
│   │   │   └── conversation_manager.dart           # Memory management
│   │   └── templates/prompt_templates.dart         # Dynamic prompts
│   ├── datasources/
│   │   ├── datasources.dart                        # Abstract interfaces
│   │   ├── local_data_source_impl.dart             # SharedPreferences
│   │   └── remote_data_source_impl.dart            # Vertex AI API
│   ├── models/
│   │   ├── chat_message_model.dart                 # DTO mappers
│   │   └── knowledge_base_item_model.dart
│   └── repositories/               # Concrete implementations
│       ├── chat_repository_impl.dart
│       └── knowledge_base_repository_impl.dart
│
└── presentation/                  # UI Components
    ├── providers/
    │   ├── dependency_injection.dart  # Riverpod DI setup
    │   ├── chat_provider.dart         # Chat state management
    │   └── knowledge_base_provider.dart
    ├── screens/
    │   ├── chat/chat_screen.dart      # Main chat UI
    │   └── knowledge_base/            # KB management UI
    ├── widgets/                       # Reusable UI components (see `widgets/README.md`)
    └── main.dart                      # App entry point
```

## 🔌 Integrating LLMs

The app uses an `AIEngineInterface` abstraction for LLM integration. Currently using an in-memory stub.

### Option 1: Google Gemini (Recommended)

1. Get API key: [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Update `lib/presentation/providers/dependency_injection.dart`:

```dart
final aiEngineServiceProvider = Provider<AIEngineInterface>((ref) {
  const apiKey = String.fromEnvironment('GOOGLE_API_KEY');
  final model = GenerativeModel(
    model: 'gemini-1.5-flash',
    apiKey: apiKey,
  );
  return AIEngineService(
    model: model,
    config: AIEngineConfig(modelName: 'gemini-1.5-flash'),
  );
});
```

3. Run:
```bash
flutter run --dart-define=GOOGLE_API_KEY=your_api_key -d chrome
```

### Option 2: OpenAI
Add package: `flutter pub add openai`  
Create `OpenAIEngineService` implementing `AIEngineInterface`

### Option 3: Other LLM
Wrap your provider in `AIEngineInterface` and wire into DI

### Streaming Architecture
```dart
// Token-by-token delivery
AIEngineService.streamChatResponse()
  → GenerativeModel.generateContentStream()
    → Yields chunks in real-time
      → Transformed to ChatMessage entities
        → UI rebuilds incrementally
```

## 📊 State Management (Riverpod)

### Providers Structure
```dart
// Services
aiEngineServiceProvider
conversationManagerProvider

// Repositories  
chatRepositoryProvider
knowledgeBaseRepositoryProvider

// Use Cases
sendChatMessageUsecaseProvider
searchKnowledgeBaseUsecaseProvider

// UI State
chatHistoryProvider (StateNotifier)
chatStreamNotifierProvider (StateNotifier)
knowledgeBaseProvider (StateNotifier)
```

## 🧪 Testing

```dart
// Unit test example
test('ChatRepository returns Either with Stream', () async {
  final result = await repository.streamChatResponse(
    'Hello',
    [],
  );
  
  expect(result, isA<Right>());
  expect(result.fold((l) => null, (r) => r), isA<Stream>());
});
```

## 📚 Documentation

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - Detailed architecture explanation
- **[SETUP.md](./SETUP.md)** - Installation & configuration guide  
- **[AI_ENGINE_GUIDE.md](./AI_ENGINE_GUIDE.md)** - AI engine interface details
- **[PROJECT_MANIFEST.json](./PROJECT_MANIFEST.json)** - Project metadata

## 🔑 Key Interfaces

### ChatRepository
```dart
Future<Either<Failure, Stream<ChatMessage>>> streamChatResponse(...)
Future<Either<Failure, List<ChatMessage>>> getChatHistory()
Future<Either<Failure, void>> saveChatMessage(ChatMessage message)
Future<Either<Failure, void>> clearChatHistory()
```

### KnowledgeBaseRepository
```dart
Future<Either<Failure, List<KnowledgeBaseItem>>> getAllItems()
Future<Either<Failure, List<KnowledgeBaseItem>>> searchItems(String query)
Future<Either<Failure, void>> addItem(KnowledgeBaseItem item)
Future<Either<Failure, void>> updateItem(KnowledgeBaseItem item)
Future<Either<Failure, void>> deleteItem(String id)
```

## ⚙️ Configuration

**Conversation Settings:**
- Edit `lib/data/ai_engine/models/ai_models.dart` → `AIEngineConfig`
- Max conversation history: 20 messages (configurable in `ConversationManager`)
- Token estimation: ~1.3 tokens per word

**Prompt Templates:**
- Edit `lib/data/ai_engine/templates/prompt_templates.dart`
- Customize system prompt and formatting

**Datasource:**
- Local: `SharedPreferences` (see `LocalDataSourceImpl`)
- Remote: Implement `RemoteDataSource` for cloud sync

## 📈 Performance Tips

- Knowledge base context limited to top 3 items
- Conversation history limited to 20 messages
- Token estimation for cost tracking
- Stream latency optimization (first token in 1-3s)

## 🛡️ Security

**IMPORTANT:** This is a demo app. Before production:

- ✅ **API Keys:** Use environment variables or secrets manager (never commit to git)
- ✅ **Password Auth:** Replace hardcoded `admin123` with:
  - Firebase Authentication
  - Custom OAuth 2.0 backend
  - Secure token storage
- ✅ **Input Validation:** Sanitize user messages before LLM
- ✅ **Rate Limiting:** Implement per-user/IP rate limits
- ✅ **Logging:** Audit all admin KB edits
- ✅ **HTTPS:** Use secure communication for all API calls

## 🤝 Contributing

1. Follow Clean Architecture principles
2. Add tests for new features
3. Document public APIs
4. Update relevant markdown files

## 📝 License

MIT License - Feel free to use for personal or commercial projects

## 🆘 Troubleshooting

| Issue | Solution |
|-------|----------|
| Build errors | `flutter clean && flutter pub get` |
| Provider not found | Check dependency_injection.dart |
| Stream not updating | Verify Riverpod watch statements |
| API key errors | Set GOOGLE_API_KEY environment variable |

## 🎓 Learning Resources

- [Clean Architecture](https://cleancoder.com)
- [Riverpod Docs](https://riverpod.dev)
- [Flutter State Management](https://flutter.dev/docs/development/data-and-backend/state-mgmt)
- [Google Generative AI](https://ai.google.dev)
- [Either Pattern / Functional Error Handling](https://dartz.pub)

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Flutter not found | Install from [flutter.dev](https://flutter.dev) |
| `flutter run` fails | `flutter clean && flutter pub get` |
| Red screen on startup | Demo mode—all features work with stubs |
| KB not persisting | Check `SharedPreferences.getInstance()` |
| Provider not found | Verify `dependency_injection.dart` imports |

## 📄 File Overview

- **README.md** (this file) - Project overview
- **SETUP.md** - Detailed setup & configuration
- **ARCHITECTURE.md** - Architecture deep-dive
- **AI_ENGINE_GUIDE.md** - LLM integration guide
- **CONTRIBUTING.md** - Contribution guidelines
- **LICENSE** - MIT License

---

**Built with ❤️ using Flutter Clean Architecture**
