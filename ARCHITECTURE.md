# AI Customer Support Portal - Clean Architecture Implementation

## Architecture Overview

This project implements a comprehensive **Clean Architecture** pattern for an AI-powered Customer Support Portal using Flutter, Riverpod, and Firebase Vertex AI.

```
┌─────────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Chat Screen │  │ KB Manager   │  │  Widgets     │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│         ↓                  ↓                  ↓              │
│  ┌──────────────────────────────────────────────────┐       │
│  │         Riverpod Providers & State Notifiers     │       │
│  │  (chat_provider.dart, knowledge_base_provider)   │       │
│  └──────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                     DOMAIN LAYER                             │
│  ┌──────────────────────────────────────────────────┐       │
│  │  Entities: ChatMessage, KnowledgeBaseItem        │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │  Repository Abstractions (Abstract interfaces)   │       │
│  │  - ChatRepository                                │       │
│  │  - KnowledgeBaseRepository                       │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │  Use Cases (Business Logic)                      │       │
│  │  - SendChatMessageUsecase                        │       │
│  │  - SearchKnowledgeBaseUsecase                    │       │
│  └──────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                     DATA LAYER                               │
│  ┌──────────────────────────────────────────────────┐       │
│  │     AI ENGINE (Core LLM Integration)             │       │
│  │  ┌────────────────────────────────────────────┐  │       │
│  │  │ AIEngineService: Stream generation, prompts  │       │
│  │  │ VertexAIService: Embeddings & semantic search│       │
│  │  │ ConversationManager: History & context mgmt  │       │
│  │  │ PromptTemplates: System, search, escalation  │       │
│  │  │ AIModels: Config, response models            │       │
│  │  └────────────────────────────────────────────┘  │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │     Repository Implementations                   │       │
│  │  - ChatRepositoryImpl                            │       │
│  │  - KnowledgeBaseRepositoryImpl                   │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │     Data Sources (Abstract + Concrete)          │       │
│  │  ┌─────────────────────────────────────────┐    │       │
│  │  │  LocalDataSourceImpl (SharedPreferences)  │    │       │
│  │  │  RemoteDataSourceImpl (Dio + Firebase)    │    │       │
│  │  └─────────────────────────────────────────┘    │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │     Models (Domain Entity Mappers)              │       │
│  │  - ChatMessageModel                            │       │
│  │  - KnowledgeBaseItemModel                       │       │
│  └──────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    CORE LAYER                                │
│  ┌──────────────────────────────────────────────────┐       │
│  │  • Failures: Domain-level error definitions      │       │
│  │  • UseCases: Base, abstract use case interface   │       │
│  │  • Constants: App-wide configuration             │       │
│  │  • Utils: Helpers & extensions                   │       │
│  └──────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

## AI Engine Architecture

### Data Layer - AI Engine Directory Structure

```
lib/data/ai_engine/
├── models/
│   └── ai_models.dart
│       - AIStreamResponse: Response chunk from LLM
│       - PromptContext: Input context for prompts
│       - AIEngineConfig: LLM configuration
├── services/
│   ├── ai_engine_service.dart
│   │   - AIEngineService: Core LLM streaming
│   │   - streamChatResponse(): Real-time token delivery
│   │   - renderTemplate(): Dynamic prompt rendering
│   │   - cancelStreaming(): Streaming lifecycle
│   ├── vertex_ai_service.dart
│   │   - VertexAIService: Firebase integration
│   │   - generateEmbedding(): Document vectorization
│   │   - semanticSearch(): Vector-based document search
│   │   - _cosineSimilarity(): Vector similarity metric
│   └── conversation_manager.dart
│       - ConversationManager: History & context management
│       - addMessage(): Context window management
│       - getFormattedHistory(): Prompt injection
│       - exportAsJson(): Conversation export
└── templates/
    └── prompt_templates.dart
        - systemPromptTemplate: Main instruction set
        - searchPromptTemplate: Knowledge base routing
        - escalationPromptTemplate: Agent escalation
        - sentimentPromptTemplate: User emotion tracking
```

### AI Engine Interface with Repositories

#### Flow Diagram

```
User Input (Chat Screen)
        ↓
ChatHistoryProvider (Riverpod State)
        ↓
SendChatMessageUsecase
        ↓
ChatRepositoryImpl
        ├─→ LocalDataSource (fetch history)
        ├─→ AIEngineService
        │   ├─→ PromptTemplates (format prompt)
        │   ├─→ ConversationManager (context mgmt)
        │   └─→ GenerativeModel (Google AI)
        ├─→ VertexAIService (embedding & search)
        └─→ LocalDataSource (store results)
        ↓
Stream<ChatMessage> (to UI)
```

## Key Components Explanation

### 1. **AIEngineService**
```dart
// Core streaming handler
Stream<AIStreamResponse> streamChatResponse({
  required String userMessage,
  required List<String> conversationHistory,
  required List<String> knowledgeBaseContext,
})
```
- Integrates with `google_generative_ai` for LLM access
- Streams responses token-by-token for real-time UI updates
- Manages prompt construction with context injection
- Handles error and timeout scenarios

### 2. **PromptTemplates**
Dynamic prompt templates with variable interpolation:
```dart
String _buildPrompt({
  required String userMessage,
  required List<String> conversationHistory,
  required List<String> knowledgeBaseContext,
}) {
  return systemPromptTemplate
      .replaceAll('{knowledgeBaseContext}', contextStr)
      .replaceAll('{conversationHistory}', historyStr)
      .replaceAll('{userMessage}', userMessage);
}
```

### 3. **ConversationManager**
Implements conversation sliding window:
- Maintains max history size (20 messages)
- Provides formatted history for LLM prompts
- Auto-trims old messages to reduce token overhead
- Exports conversation as JSON for storage

### 4. **VertexAIService**
Advanced AI features:
- Embedding generation for knowledge base documents
- Semantic similarity search using cosine distance
- Batch processing for efficiency
- Integration with Firebase Project

### 5. **Repository Pattern Implementation**

#### ChatRepositoryImpl
```dart
@override
Future<Either<Failure, Stream<ChatMessage>>> streamChatResponse(
  String userMessage,
  List<ChatMessage> conversationHistory,
) async {
  // 1. Fetch context from LocalDataSource
  final knowledgeBaseItems = await localDataSource.getKnowledgeBase();
  
  // 2. Stream response from AIEngineService
  final stream = aiEngineService.streamChatResponse(...);
  
  // 3. Transform stream to domain entities
  final transformedStream = stream.map((response) => ChatMessage(...));
  
  // 4. Return Either<Failure, Stream>
  return Right(transformedStream);
}
```

#### KnowledgeBaseRepositoryImpl
```dart
@override
Future<Either<Failure, List<KnowledgeBaseItem>>> searchItems(
  String query,
) async {
  // Hybrid search: keyword + semantic
  final filtered = allItems.where((item) {
    return item.title.contains(query) ||
           item.content.contains(query) ||
           item.tags.any((tag) => tag.contains(query));
  });
  
  return Right(filtered);
}
```

## Data Flow

### Chat Message Flow
```
1. User types message in StateNotifier
2. ChatHistoryProvider registers user ChatMessage
3. SendChatMessageUsecase called with params
4. ChatRepositoryImpl.streamChatResponse():
   - Fetch KB context from LocalDataSource
   - Build prompt with templates
   - Stream from AIEngineService
   - Map responses to ChatMessage domain entities
5. Stream emitted to ChatStreamNotifier
6. UI rebuilds with state.content
7. Final message saved to LocalDataSource
```

### Knowledge Base Management Flow
```
1. User adds/searches in KnowledgeBaseScreen
2. KnowledgeBaseNotifier manages local state
3. KnowledgeBaseRepositoryImpl:
   - Loads from LocalDataSource
   - Performs filtering/search
   - Optional: Semantic search via VertexAIService
4. Results transformed to domain entities
5. UI displays filtered knowledge base
```

## Dependency Injection (Riverpod)

The `dependency_injection.dart` provider file orchestrates:
```dart
// DataSources
localDataSourceProvider → LocalDataSourceImpl
remoteDataSourceProvider → RemoteDataSourceImpl

// Services
aiEngineServiceProvider → AIEngineService (configured)
conversationManagerProvider → ConversationManager

// Repositories
chatRepositoryProvider → ChatRepositoryImpl
knowledgeBaseRepositoryProvider → KnowledgeBaseRepositoryImpl

// UseCases
sendChatMessageUsecaseProvider → SendChatMessageUsecase
searchKnowledgeBaseUsecaseProvider → SearchKnowledgeBaseUsecase
```

## Tech Stack Details

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Presentation | Flutter 3.38+ | UI framework |
| State Mgmt | Riverpod 3.0 | Reactive state, DI |
| AI/LLM | google_generative_ai | Token streaming |
| AI Backend | firebase_vertex_ai | Embeddings, semantic search |
| Storage | SharedPreferences | Local chat/KB cache |
| Markdown | flutter_markdown | Format AI responses |
| Speech | speech_to_text | Voice input support |
| HTTP | Dio | Networking |
| Error Handling | dartz | Either<Failure, T> pattern |

## Configuration Steps

### 1. Setup Firebase
```bash
flutter pub add firebase_core firebase_vertex_ai google_generative_ai
flutter pub run build_runner build
```

### 2. Initialize Services in main.dart
```dart
void main() {
  runApp(const ProviderScope(child: MyApp()));
  // Firebase initialization needs to be added
}
```

### 3. Implement Data Sources
- `LocalDataSourceImpl`: Uses SharedPreferences for caching
- `RemoteDataSourceImpl`: Calls Firebase/Vertex AI endpoints

### 4. Configure AI Engine
```dart
final model = GenerativeModel(
  model: 'gemini-1.5-pro',
  apiKey: 'YOUR_API_KEY',
);
```

## Benefits of This Architecture

✅ **Separation of Concerns**: Each layer has clear responsibilities  
✅ **Testability**: Mock repositories, services independently  
✅ **Reusability**: AI engine usable by multiple features  
✅ **Scalability**: Easy to add new features without breaking existing code  
✅ **Maintainability**: Clear data flow, centralized business logic  
✅ **Stream-based**: Real-time updates for better UX  
✅ **Reactive**: Riverpod providers auto-update UI  
✅ **Type Safety**: Strong typing with domain entities  
