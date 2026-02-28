# Quick Reference Guide

## 🎯 Essential Files Reference

### Start Here
1. **README.md** - Project overview and features
2. **SETUP.md** - Get the project running
3. **ARCHITECTURE.md** - Understand the structure

### For Development
- **[lib/main.dart](lib/main.dart)** - App entry point
- **[pubspec.yaml](pubspec.yaml)** - Dependencies and configuration

---

## 📱 Presentation Layer

### Screens
| File | Purpose | Lines |
|------|---------|-------|
| **[lib/presentation/screens/chat/chat_screen.dart](lib/presentation/screens/chat/chat_screen.dart)** | Real-time chat UI with streaming | 143 |
| **[lib/presentation/screens/knowledge_base/knowledge_base_screen.dart](lib/presentation/screens/knowledge_base/knowledge_base_screen.dart)** | Knowledge base manager & search (admin login required to add/edit) | 146 |

### State Management (Riverpod)
| File | Purpose | Key Classes |
|------|---------|-------------|
| **[lib/presentation/providers/dependency_injection.dart](lib/presentation/providers/dependency_injection.dart)** | DI container setup | Local/Remote/Service/Repository Providers |
| **[lib/presentation/providers/chat_provider.dart](lib/presentation/providers/chat_provider.dart)** | Chat state | ChatStreamNotifier, ChatHistoryNotifier |
| **[lib/presentation/providers/knowledge_base_provider.dart](lib/presentation/providers/knowledge_base_provider.dart)** | KB state | KnowledgeBaseNotifier |

---

## 🧠 Domain Layer

### Entities (Pure Business Objects)
| File | Entity | Properties |
|------|--------|------------|
| **[lib/domain/entities/chat_message.dart](lib/domain/entities/chat_message.dart)** | ChatMessage | id, content, role, timestamp, isStreaming |
| **[lib/domain/entities/knowledge_base_item.dart](lib/domain/entities/knowledge_base_item.dart)** | KnowledgeBaseItem | id, title, content, tags, category, dates, viewCount |

### Repository Abstractions
| File | Repository | Methods |
|------|------------|---------|
| **[lib/domain/repositories/chat_repository.dart](lib/domain/repositories/chat_repository.dart)** | ChatRepository | streamChatResponse, getChatHistory, saveChatMessage, clearChatHistory |
| **[lib/domain/repositories/knowledge_base_repository.dart](lib/domain/repositories/knowledge_base_repository.dart)** | KnowledgeBaseRepository | getAllItems, searchItems, getItemById, addItem, updateItem, deleteItem, getItemsByCategory |

### Use Cases (Business Logic)
| File | UseCase | Purpose |
|------|---------|---------|
| **[lib/domain/usecases/send_chat_message.dart](lib/domain/usecases/send_chat_message.dart)** | SendChatMessageUsecase | Stream AI responses |
| **[lib/domain/usecases/search_knowledge_base.dart](lib/domain/usecases/search_knowledge_base.dart)** | SearchKnowledgeBaseUsecase | Search KB items |

---

## 🔥 Data Layer - AI Engine (CORE)

### AI Engine Services
| File | Class | Key Methods |
|------|-------|------------|
| **[lib/data/ai_engine/services/ai_engine_service.dart](lib/data/ai_engine/services/ai_engine_service.dart)** | AIEngineService | streamChatResponse(), renderTemplate(), _buildPrompt() |
| **[lib/data/ai_engine/services/vertex_ai_service.dart](lib/data/ai_engine/services/vertex_ai_service.dart)** | VertexAIService | generateEmbedding(), semanticSearch(), batchGenerateEmbeddings() |
| **[lib/data/ai_engine/services/conversation_manager.dart](lib/data/ai_engine/services/conversation_manager.dart)** | ConversationManager | addMessage(), getFormattedHistory(), clearHistory(), _trimHistory() |

### AI Engine Models & Templates
| File | Purpose |
|------|---------|
| **[lib/data/ai_engine/models/ai_models.dart](lib/data/ai_engine/models/ai_models.dart)** | AIStreamResponse, PromptContext, AIEngineConfig |
| **[lib/data/ai_engine/templates/prompt_templates.dart](lib/data/ai_engine/templates/prompt_templates.dart)** | systemPromptTemplate, searchPromptTemplate, escalationPromptTemplate |

### Repository Implementations
| File | Repository | Implements |
|------|------------|-----------|
| **[lib/data/repositories/chat_repository_impl.dart](lib/data/repositories/chat_repository_impl.dart)** | ChatRepositoryImpl | ChatRepository (interface) |
| **[lib/data/repositories/knowledge_base_repository_impl.dart](lib/data/repositories/knowledge_base_repository_impl.dart)** | KnowledgeBaseRepositoryImpl | KnowledgeBaseRepository (interface) |

### Data Sources
| File | Class | Purpose |
|------|-------|---------|
| **[lib/data/datasources/datasources.dart](lib/data/datasources/datasources.dart)** | LocalDataSource, RemoteDataSource | Abstract interfaces |
| **[lib/data/datasources/local_data_source_impl.dart](lib/data/datasources/local_data_source_impl.dart)** | LocalDataSourceImpl | SharedPreferences implementation |
| **[lib/data/datasources/remote_data_source_impl.dart](lib/data/datasources/remote_data_source_impl.dart)** | RemoteDataSourceImpl | Firebase/Dio implementation |

### Data Models (DTOs)
| File | Model | Purpose |
|------|-------|---------|
| **[lib/data/models/chat_message_model.dart](lib/data/models/chat_message_model.dart)** | ChatMessageModel | DTO mapper for ChatMessage |
| **[lib/data/models/knowledge_base_item_model.dart](lib/data/models/knowledge_base_item_model.dart)** | KnowledgeBaseItemModel | DTO mapper for KnowledgeBaseItem |

---

## 🎯 Core Layer

### Error Handling
| File | Purpose | Classes |
|------|---------|---------|
| **[lib/core/errors/failures.dart](lib/core/errors/failures.dart)** | Error hierarchy | Failure, ServerFailure, CacheFailure, NetworkFailure, AIProcessingFailure |

### Foundation Classes
| File | Purpose | Classes |
|------|---------|---------|
| **[lib/core/usecases/usecase.dart](lib/core/usecases/usecase.dart)** | Base abstraction | UseCase<Type, Params> |
| **[lib/core/constants/app_constants.dart](lib/core/constants/app_constants.dart)** | Config values | AppConstants |

---

## 📚 Documentation Reference

### Architecture & Design
| Document | Content | Read When |
|----------|---------|-----------|
| **[README.md](README.md)** | Project overview, features, quick start | First! |
| **[ARCHITECTURE.md](ARCHITECTURE.md)** | Complete architecture explanation | Understanding the system |
| **[SETUP.md](SETUP.md)** | Installation, Firebase setup, troubleshooting | Setting up the project |
| **[AI_ENGINE_GUIDE.md](AI_ENGINE_GUIDE.md)** | AI engine flows, prompts, streaming details | Customizing AI behavior |
| **[ARCHITECTURE_DIAGRAMS.md](ARCHITECTURE_DIAGRAMS.md)** | Visual diagrams, sequence flows | Visual learners |
| **[PROJECT_SUMMARY.md](PROJECT_SUMMARY.md)** | Complete project status and summary | Project overview |

---

## 🔗 Key Connections

### How Chat Works
```
ChatScreen 
  → chatStreamNotifierProvider 
    → SendChatMessageUsecase 
      → ChatRepositoryImpl 
        → AIEngineService (stream tokens)
        → ConversationManager (context)
        → PromptTemplates (format prompt)
```

### How Knowledge Base Works
```
KnowledgeBaseScreen
  → knowledgeBaseProvider
    → KnowledgeBaseRepositoryImpl
      → LocalDataSourceImpl (SharedPreferences)
        or
      → VertexAIService (semantic search)
```

### Dependency Injection
```
SharedPreferences
  ↓
LocalDataSource → ChatRepositoryImpl → SendChatMessageUsecase
RemoteDataSource ↗
AIEngineService → ConversationManager
VertexAIService ↗
```

---

## 🚀 Common Tasks

### Change AI Model
Edit: **[lib/core/constants/app_constants.dart](lib/core/constants/app_constants.dart)**
```dart
static const String modelName = 'gemini-1.5-flash'; // Change model
```

### Customize Chat Temperature
Edit: **[lib/core/constants/app_constants.dart](lib/core/constants/app_constants.dart)**
```dart
static const double temperatureDefault = 0.5; // More consistent
```

### Add Prompt Template
Edit: **[lib/data/ai_engine/templates/prompt_templates.dart](lib/data/ai_engine/templates/prompt_templates.dart)**
```dart
const String myCustomTemplate = '''...'''
```

### Change Conversation History Size
Edit: **[lib/data/ai_engine/services/conversation_manager.dart](lib/data/ai_engine/services/conversation_manager.dart)**
```dart
static const int maxHistorySize = 30; // Was 20
```

### Add New Error Type
Edit: **[lib/core/errors/failures.dart](lib/core/errors/failures.dart)**
```dart
class MyCustomFailure extends Failure {
  MyCustomFailure(String message) : super(message);
}
```

---

## 📊 File Statistics

| Category | Files | Total Lines |
|----------|-------|------------|
| Implementation | 24 | ~1,500 |
| Documentation | 6 | ~2,000 |
| Configuration | 3 | ~60 |
| **Total** | **33** | **~3,560** |

---

## 🔍 Search Guide

### Find by Feature
- **Real-time Chat**: Search "ChatScreen", "AIEngineService"
- **Knowledge Base**: Search "KnowledgeBase"
- **State Management**: Search "Provider", "Notifier"
- **AI Integration**: Search "ai_engine"
- **Error Handling**: Search "Failure"

### Find by Layer
- **Presentation**: `lib/presentation/`
- **Domain**: `lib/domain/`
- **Data**: `lib/data/`
- **Core**: `lib/core/`

---

## 💡 Pro Tips

1. **Always check dependency_injection.dart** when adding new services
2. **Models extend entities** - they're DTOs for data transformation
3. **Repositories implement domain interfaces** - they're the bridge
4. **Riverpod providers watch repositories** - for reactive updates
5. **Either<Failure, T> pattern** - all async operations return this

---

## 📞 When You Need Help

- **Architecture questions** → [ARCHITECTURE.md](ARCHITECTURE.md)
- **Setup issues** → [SETUP.md](SETUP.md)  
- **AI behavior** → [AI_ENGINE_GUIDE.md](AI_ENGINE_GUIDE.md)
- **Visual understanding** → [ARCHITECTURE_DIAGRAMS.md](ARCHITECTURE_DIAGRAMS.md)
- **Project status** → [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md)

---

## ✅ Checklist to Get Started

- [ ] Read README.md
- [ ] Run `flutter pub get`
- [ ] Configure Firebase project ID
- [ ] Review ARCHITECTURE.md
- [ ] Check SETUP.md for environment setup
- [ ] Run `flutter run` on device/emulator
- [ ] Customize AI_ENGINE_GUIDE.md prompts
- [ ] Implement RemoteDataSource
- [ ] Add authentication layer
- [ ] Deploy to production

---

**Last Updated**: February 22, 2026  
**Status**: Complete and Ready for Development  
**Next**: Follow SETUP.md to get running! 🚀
