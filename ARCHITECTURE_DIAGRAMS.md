# Architecture Diagram - AI Customer Support Portal

## System Architecture Overview

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                    PRESENTATION LAYER                             ┃
┃  ┌────────────────┐  ┌────────────────┐  ┌─────────────────┐     ┃
┃  │  ChatScreen    │  │  KnowledgeBase │  │  MainScreen     │     ┃
┃  │  (defined in lib/main.dart)                       │     ┃
┃  │  • Real-time   │  │  Manager       │  │  Navigation     │     ┃
┃  │  • Streaming   │  │  • Search      │  │  • Bottom Nav   │     ┃
┃  │  • Markdown    │  │  • CRUD        │  │  • Tab Control  │     ┃
┃  └────────────────┘  └────────────────┘  └─────────────────┘     ┃
┃         ↓                   ↓                      ↓               ┃
┃  ┌────────────────────────────────────────────────────────────┐   ┃
┃  │  RIVERPOD STATE MANAGEMENT                                 │   ┃
┃  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │   ┃
┃  │  │ChatStream    │  │ChatHistory   │  │KnowledgeBase │      │   ┃
┃  │  │Notifier      │  │Notifier      │  │Notifier      │      │   ┃
┃  │  │• sendMessage │  │• addMessage  │  │• search      │      │   ┃
┃  │  │• streaming   │  │• clearHistory│  │• manage items│      │   ┃
┃  │  └──────────────┘  └──────────────┘  └──────────────┘      │   ┃
┃  └────────────────────────────────────────────────────────────┘   ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                             ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                      DOMAIN LAYER                                 ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  ENTITIES (Pure Dart, Framework-Independent)               │  ┃
┃  │  • ChatMessage                • KnowledgeBaseItem           │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  ABSTRACT REPOSITORIES                                      │  ┃
┃  │  • ChatRepository              • KnowledgeBaseRepository    │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  USE CASES (Business Logic)                                │  ┃
┃  │  • SendChatMessageUsecase     • SearchKnowledgeBaseUsecase│  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                             ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                       DATA LAYER                                   ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  🔑 AI ENGINE (Core LLM Integration)                       │  ┃
┃  │  ┌──────────────────────────────────────────────────────┐  │  ┃
┃  │  │ AIEngineService                                      │  │  ┃
┃  │  │ • streamChatResponse() → Stream tokens              │  │  ┃
┃  │  │ • _buildPrompt() → Template rendering               │  │  ┃
┃  │  │ • _performStreaming() → Token delivery              │  │  ┃
┃  │  │ • cancelStreaming() → Lifecycle mgmt                │  │  ┃
┃  │  └──────────────────────────────────────────────────────┘  │  ┃
┃  │  ┌──────────────────────────────────────────────────────┐  │  ┃
┃  │  │ VertexAIService                                      │  │  ┃
┃  │  │ • generateEmbedding() → Document vectorization      │  │  ┃
┃  │  │ • batchGenerateEmbeddings() → Efficiency            │  │  ┃
┃  │  │ • semanticSearch() → Vector similarity search       │  │  ┃
┃  │  │ • _cosineSimilarity() → Vector math                 │  │  ┃
┃  │  │ • getModelInfo() → Model details                    │  │  ┃
┃  │  └──────────────────────────────────────────────────────┘  │  ┃
┃  │  ┌──────────────────────────────────────────────────────┐  │  ┃
┃  │  │ ConversationManager                                  │  │  ┃
┃  │  │ • addMessage() → History tracking                   │  │  ┃
┃  │  │ • getFormattedHistory() → Prompt injection          │  │  ┃
┃  │  │ • _trimHistory() → Token optimization               │  │  ┃
┃  │  │ • clearHistory() → Export & cleanup                 │  │  ┃
┃  │  └──────────────────────────────────────────────────────┘  │  ┃
┃  │  ┌──────────────────────────────────────────────────────┐  │  ┃
┃  │  │ PromptTemplates & AIModels                          │  │  ┃
┃  │  │ • systemPromptTemplate → Main instruction           │  │  ┃
┃  │  │ • searchPromptTemplate → KB routing                 │  │  ┃
┃  │  │ • escalationPromptTemplate → Agent escalation       │  │  ┃
┃  │  │ • sentimentPromptTemplate → Emotion detection       │  │  ┃
┃  │  └──────────────────────────────────────────────────────┘  │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  REPOSITORY IMPLEMENTATIONS                               │  ┃
┃  │  • ChatRepositoryImpl                                     │  ┃
┃  │  • KnowledgeBaseRepositoryImpl                            │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  DATA SOURCES (Abstract + Concrete)                       │  ┃
┃  │  ┌──────────────────┐  ┌──────────────────────────────┐   │  ┃
┃  │  │LocalDataSource   │  │RemoteDataSource             │   │  ┃
┃  │  │  (abstract)      │  │  (abstract)                 │   │  ┃
┃  │  └──────────────────┘  └──────────────────────────────┘   │  ┃
┃  │    ↓                              ↓                        │  ┃
┃  │  ┌──────────────────┐  ┌──────────────────────────────┐   │  ┃
┃  │  │LocalDataSource   │  │RemoteDataSource             │   │  ┃
┃  │  │Impl              │  │Impl                         │   │  ┃
┃  │  │SharedPreferences │  │Dio + Firebase              │   │  ┃
┃  │  └──────────────────┘  └──────────────────────────────┘   │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  MODELS (DTOs - Data Transfer Objects)                    │  ┃
┃  │  • ChatMessageModel                 • KnowledgeBaseItemModel  │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                             ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                      CORE LAYER                                   ┃
┃  ┌────────────────────────────────────────────────────────────┐  ┃
┃  │  • Failures: Domain-level error types                    │  ┃
┃  │  • UseCase: Base abstraction                             │  ┃
┃  │  • AppConstants: Configuration                           │  ┃
┃  │  • Utils: Helpers & extensions                           │  ┃
┃  └────────────────────────────────────────────────────────────┘  ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

## Chat Message Flow Sequence

```
User Input
    │
    ├─→ [ChatScreen] Captures text
    │       │
    │       └─→ messageController.text
    │
    ├─→ [ChatHistoryNotifier] Adds UserMessage
    │       │
    │       └─→ state = [...state, userMessage]
    │
    ├─→ [ChatStreamNotifier] Initiates streaming
    │       │
    │       └─→ sendMessage(message, history)
    │           │
    │           ├─→ SendChatMessageUsecase(params)
    │           │
    │           └─→ [ChatRepositoryImpl.streamChatResponse()]
    │               │
    │               ├─→ [LocalDataSource] Fetch KB
    │               │       └─→ getKnowledgeBase()
    │               │
    │               ├─→ [ConversationManager] Format history
    │               │       └─→ getFormattedHistory()
    │               │
    │               ├─→ [AIEngineService] Stream tokens
    │               │   │
    │               │   ├─→ [PromptTemplates] Build prompt
    │               │   │       └─→ _buildPrompt()
    │               │   │
    │               │   ├─→ [GenerativeModel] LLM call
    │               │   │       └─→ streamGenerateContent()
    │               │   │
    │               │   └─→ Per-token streaming
    │               │       │
    │               │       ├─→ AIStreamResponse(content: "Hello")
    │               │       ├─→ AIStreamResponse(content: " there")
    │               │       ├─→ AIStreamResponse(content: "!")
    │               │       └─→ AIStreamResponse(isDone: true)
    │               │
    │               └─→ Transform to ChatMessage(s)
    │
    ├─→ [ChatStreamNotifier] State accumulation
    │       │
    │       ├─→ state.content += "Hello"
    │       ├─→ state.content += " there"
    │       ├─→ state.content += "!"
    │       └─→ state.isStreaming = false
    │
    └─→ [ChatScreen] Rebuilds UI
            │
            └─→ Text(chatStream.content)
                    "Hello there!"
```

## Data Flow - Knowledge Base Search

```
Search Query
    │
    ├─→ [KnowledgeBaseScreen] Text input
    │       │
    │       └─→ searchController.text = "password reset"
    │
    ├─→ [KnowledgeBaseNotifier] Filter state
    │       │
    │       └─→ watch state and filter locally
    │
    ├─→ [KnowledgeBaseRepositoryImpl.searchItems()]
    │       │
    │       ├─→ [LocalDataSource.getKnowledgeBase()]
    │       │       └─→ SharedPreferences load
    │       │
    │       ├─→ Keyword-based filtering
    │       │   └─→ title.contains() OR content.contains() OR tags.contains()
    │       │
    │       ├─→ Optional: Semantic Search
    │       │   │
    │       │   └─→ [VertexAIService.semanticSearch()]
    │       │       │
    │       │       ├─→ generateEmbedding("password reset")
    │       │       │
    │       │       ├─→ For each KB item:
    │       │       │   └─→ generateEmbedding(item.content)
    │       │       │
    │       │       ├─→ For each item:
    │       │       │   └─→ _cosineSimilarity(queryVec, itemVec)
    │       │       │
    │       │       └─→ Sort by score, return top 3
    │       │
    │       └─→ Return Either<Failure, List<KnowledgeBaseItem>>
    │
    └─→ [KnowledgeBaseScreen] Display results
```

## Error Handling Flow

```
LLM Request
    │
    ├─→ Network Error
    │       │
    │       └─→ AIEngineService throws NetworkException
    │           │
    │           └─→ ChatRepositoryImpl catches
    │               │
    │               └─→ Left(NetworkFailure(message))
    │                   │
    │                   └─→ ChatStreamNotifier.state.error
    │                       │
    │                       └─→ ChatScreen shows error banner
    │
    ├─→ Timeout Error
    │       │
    │       └─→ AIEngineService throws TimeoutException
    │           │
    │           └─→ ChatRepositoryImpl catches
    │               │
    │               └─→ Left(AIProcessingFailure("timeout"))
    │                   │
    │                   └─→ User sees "Request timeout" message
    │
    └─→ Generic Error
            │
            └─→ AIEngineService throws Exception
                │
                └─→ ChatRepositoryImpl catches
                    │
                    └─→ Left(AIProcessingFailure("Unexpected error"))
                        │
                        └─→ User can retry
```

## Dependency Injection Graph

```
                    ┌─────────────────┐
                    │ SharedPreferences│
                    └────────┬────────┘
                             │
         ┌───────────────────┴───────────────────┐
         │                                       │
    ┌────▼──────────────┐          ┌────────────▼──────┐
    │LocalDataSource    │          │RemoteDataSource   │
    │  (interface)      │          │  (interface)      │
    └────┬──────────────┘          └────────┬──────────┘
         │                                  │
    ┌────▼──────────────┐          ┌────────▼──────┐
    │LocalDataSourceImpl │          │RemoteDataSourceImpl
    │ (SharedPrefs)     │          │  (Dio/Firebase)
    └────┬──────────────┘          └────────┬──────┘
         │                                  │
         ├──────────────────┬───────────────┤
         │                  │               │
    ┌────▼──────┐    ┌──────▼──────┐ ┌────▼────────┐
    │General    │    │Conversation │ │AIEngine     │
    │Model*     │    │Manager      │ │Service      │
    └────┬──────┘    └──────┬──────┘ └────┬────────┘
         │                  │             │
         └──────────────┬───┴─────────────┘
                        │
            ┌───────────▼───────────┐
            │ChatRepositoryImpl      │
            └───────────┬───────────┘
                        │
        ┌───────────────▼───────────────┐
        │SendChatMessageUsecase         │
        │SearchKnowledgeBaseUsecase     │
        └───────────────┬───────────────┘
                        │
        ┌───────────────▼───────────────┐
        │Presentation Providers         │
        │(ChatStreamNotifier, etc)      │
        └───────────────┬───────────────┘
                        │
        ┌───────────────▼───────────────┐
        │UI Screens                     │
        │(ChatScreen, KnowledgeBase)    │
        └───────────────────────────────┘

* GenerativeModel: Initialized with API key
```

## Component Responsibility Matrix

| Component | Responsibility | Input | Output |
|-----------|-----------------|-------|--------|
| **ChatScreen** | Render UI, capture user input | User text | ChatMessage entity |
| **ChatStreamNotifier** | Manage chat state, streaming | Message + history | ChatMessage stream |
| **SendChatMessageUsecase** | Execute business logic | SendChatMessageParams | Either<Failure, Stream> |
| **ChatRepositoryImpl** | Coordinate data access | Message + history | Stream<ChatMessage> |
| **AIEngineService** | LLM streaming | Prompt + context | Token stream |
| **ConversationManager** | Manage message history | ChatMessage | Formatted history |
| **LocalDataSource** | Local persistence | Data | Cached objects |
| **VertexAIService** | Embeddings & semantic search | Text/docs | Embeddings, similarities |
| **PromptTemplates** | Format prompts | Variables | Final prompt string |
| **KnowledgeBaseRepository** | KB data access | Query | Filtered items |

---

**For detailed flow explanations, see [AI_ENGINE_GUIDE.md](./AI_ENGINE_GUIDE.md)**
