# AI Engine Interface Guide

## How the AI Engine Interfaces with Repositories

This document provides a detailed explanation of how the AI Engine connects with repositories in the Clean Architecture.

## System Architecture Flow

### 1. **Request Flow (User → Repository → AI Engine)**

```
User Input (ChatScreen)
    │
    └─→ chatStreamNotifierProvider.sendMessage()
            │
            └─→ SendChatMessageUsecase(params)
                    │
                    └─→ ChatRepository.streamChatResponse()
                            │
                            ├─→ LocalDataSource.getKnowledgeBase()
                            │       └─→ AIEngineService.streamChatResponse()
                            │               ├─→ ConversationManager.getFormattedHistory()
                            │               ├─→ PromptTemplates._buildPrompt()
                            │               └─→ GenerativeModel.streamGenerateContent()
                            │
                            └─→ Stream<ChatMessage> (transformed)
                                    │
                                    └─→ ChatStreamNotifier (state update)
                                            │
                                            └─→ UI rebuild with content
```

## Key Components

### AIEngineService - Core LLM Integration

**Location**: `lib/data/ai_engine/services/ai_engine_service.dart`

```dart
class AIEngineService {
  final GenerativeModel model;
  final AIEngineConfig config;

  // Main entry point for streaming
  Stream<AIStreamResponse> streamChatResponse({
    required String userMessage,
    required List<String> conversationHistory,
    required List<String> knowledgeBaseContext,
  })
}
```

**Responsibilities**:
- Receives user message + context from repository
- Builds complete prompt using templates
- Streams LLM tokens in real-time
- Manages streaming lifecycle (cancel, error handling)

### ChatRepositoryImpl - Bridge Between Domain and Data

**Location**: `lib/data/repositories/chat_repository_impl.dart`

```dart
class ChatRepositoryImpl implements ChatRepository {
  final LocalDataSource localDataSource;
  final AIEngineService aiEngineService;
  final ConversationManager conversationManager;

  @override
  Future<Either<Failure, Stream<ChatMessage>>> streamChatResponse(
    String userMessage,
    List<ChatMessage> conversationHistory,
  ) async {
    try {
      // Step 1: Get knowledge base context
      final knowledgeBaseItems = await localDataSource.getKnowledgeBase();
      final knowledgeBaseContext = 
          knowledgeBaseItems.map((item) => item.content).toList();

      // Step 2: Get formatted conversation history
      final formattedHistory = conversationManager.getFormattedHistory();

      // Step 3: Stream from AI Engine
      final stream = aiEngineService.streamChatResponse(
        userMessage: userMessage,
        conversationHistory: formattedHistory,
        knowledgeBaseContext: knowledgeBaseContext,
      );

      // Step 4: Transform stream to domain entities
      final transformedStream = stream.map((response) {
        return ChatMessage(
          id: response.id,
          content: response.content,
          role: MessageRole.assistant,
          timestamp: DateTime.now(),
          isStreaming: !response.isDone,
        );
      });

      return Right(transformedStream);
    } catch (e) {
      return Left(AIProcessingFailure(e.toString()));
    }
  }
}
```

## Prompt Construction Pipeline

### Step 1: Raw User Message
```
"How can I reset my password?"
```

### Step 2: Fetch Context from Knowledge Base
```dart
final knowledgeBaseItems = await localDataSource.getKnowledgeBase();
// Returns: [
//   KnowledgeBaseItem(
//     title: "Password Reset Guide",
//     content: "1. Go to settings... 2. Click reset...",
//     category: "Account Management"
//   ),
//   ...
// ]
```

### Step 3: Get Conversation History
```dart
conversationManager.getFormattedHistory()
// Returns: [
//   "User: What's your hours?",
//   "Assistant: We're open 24/7",
//   ...
// ]
```

### Step 4: Render Template with Context
```dart
String _buildPrompt({...}) {
  return systemPromptTemplate
    .replaceAll('{knowledgeBaseContext}', contextStr)
    .replaceAll('{conversationHistory}', historyStr)
    .replaceAll('{userMessage}', userMessage);
}
```

**Final Prompt Sent to LLM**:
```
You are an expert customer support assistant...

Knowledge Base Context:
1. Password Reset Guide: Go to settings, click reset...
2. Account Recovery: Use your email to recover...

Current Conversation:
User: What's your hours?
Assistant: We're open 24/7
User: How can I reset my password?

Provide a helpful response...
```

## Stream Response Handling

### Real-Time Token Delivery

```dart
// AIEngineService._performStreaming()
await for (final chunk in model.streamGenerateContent(content)) {
  if (streamController.isClosed) break;

  final text = chunk.text ?? '';
  tokenCount += _estimateTokens(text);

  streamController.add(
    AIStreamResponse(
      id: '${DateTime.now().millisecondsSinceEpoch}_$tokenCount',
      content: text,  // ← Single token/chunk
      isDone: false,
      metadata: {'tokenCount': tokenCount},
    ),
  );
}
```

### Stream Transformation in Repository

```dart
// Transform AIStreamResponse → ChatMessage (domain entity)
final transformedStream = stream.map((response) {
  return ChatMessage(
    id: response.id,
    content: response.content,  // Partial message
    role: MessageRole.assistant,
    timestamp: DateTime.now(),
    isStreaming: !response.isDone,
  );
});
```

### State Update in UI Provider

```dart
// ChatStreamNotifier
void _handleStream(Stream<ChatMessage> stream) {
  stream.listen(
    (message) {
      state = state.copyWith(
        content: state.content + message.content,  // Accumulate tokens
        isStreaming: !message.isStreaming,
      );
    },
  );
}
```

### UI Rendering

```dart
// ChatScreen - rebuilds with each token
Text(chatStream.content)  // Progressively appears
```

## Advanced: Semantic Search Integration

### Flow with VertexAIService

```
User searches KB: "password reset"
    │
    └─→ KnowledgeBaseRepositoryImpl.searchItems()
            │
            └─→ LocalDataSource.getKnowledgeBase()
            │
            └─→ Optional: VertexAIService.semanticSearch()
                    │
                    ├─→ generateEmbedding(query)
                    ├─→ generateEmbedding(each document)
                    └─→ _cosineSimilarity() → top 3 results
```

**Code Example**:
```dart
// In VertexAIService
Future<List<String>> semanticSearch(
  String query,
  List<String> documents,
) async {
  final queryEmbedding = await generateEmbedding(query);
  final docEmbeddings = await batchGenerateEmbeddings(documents);

  // Calculate similarity
  final paired = List.generate(
    documents.length,
    (i) => (documents[i], _cosineSimilarity(queryEmbedding, docEmbeddings[i])),
  );

  // Sort by score and return top 3
  paired.sort((a, b) => b.$2.compareTo(a.$2));
  return paired.take(3).map((p) => p.$1).toList();
}
```

## Conversation Memory Management

### ConversationManager Window

```dart
class ConversationManager {
  static const int maxHistorySize = 20;
  final List<ChatMessage> conversation = [];

  void addMessage(ChatMessage message) {
    conversation.add(message);
    _trimHistory();  // Keep last 20 messages only
  }

  List<String> getFormattedHistory() {
    return conversation.map((msg) {
      final role = msg.role == MessageRole.user ? 'User' : 'Assistant';
      return '$role: ${msg.content}';
    }).toList();
  }
}
```

**Benefits**:
- Prevents token overflow (LLMs have max token limits)
- Maintains conversation continuity
- Balances context window and response latency

## Error Handling Pipeline

```
AIEngineService throws Exception
    │
    └─→ ChatRepositoryImpl catches & wraps
            │
            └─→ Left(AIProcessingFailure(message))
                    │
                    └─→ ChatStreamNotifier.state.error
                            │
                            └─→ ChatScreen error display
```

**Example**:
```dart
try {
  final stream = aiEngineService.streamChatResponse(...);
  return Right(transformedStream);
} on NetworkException catch (e) {
  return Left(NetworkFailure('Network error: ${e.message}'));
} on TimeoutException catch (e) {
  return Left(AIProcessingFailure('Request timeout'));
} catch (e) {
  return Left(AIProcessingFailure('Unexpected error'));
}
```

## Configuration & Customization

### AIEngineConfig

```dart
final config = AIEngineConfig(
  modelName: 'gemini-1.5-pro',
  temperature: 0.7,      // 0=deterministic, 1=creative
  maxTokens: 2048,       // Response length limit
  stopSequences: [],
);
```

### Template Customization

```dart
// Change behavior by editing prompt template
const String systemPromptTemplate = '''You are a [ROLE].
Your expertise is [DOMAIN].
When responding:
1. [GUIDELINE 1]
2. [GUIDELINE 2]

{knowledgeBaseContext}
{conversationHistory}
''';
```

### Temperature Control

- **0.1** - Very consistent, factual (good for FAQ)
- **0.7** - Balanced (default, good for general support)
- **1.0** - Creative, varied (good for brainstorming)

## Testing the AI Engine

### Unit Test Example

```dart
test('AIEngineService streams responses correctly', () async {
  final mockModel = MockGenerativeModel();
  final service = AIEngineService(
    model: mockModel,
    config: testConfig,
  );

  final stream = service.streamChatResponse(
    userMessage: 'Hello',
    conversationHistory: [],
    knowledgeBaseContext: [],
  );

  expect(
    stream,
    emits(
      isA<AIStreamResponse>()
          .having((r) => r.content, 'content', 'Hello, ')
          .having((r) => r.isDone, 'isDone', false),
    ),
  );
});
```

## Performance Tips

1. **Reduce Context Size**: Limit KB context to top 3 relevant items
2. **Token Estimation**: Estimate ~1.3 tokens per word for pricing
3. **Stream Latency**: First token typically arrives in 1-3 seconds
4. **History Pruning**: Auto-trim to 20 messages for efficiency
5. **Batch Embeddings**: Generate multiple embeddings in one request

## Production Considerations

- **Rate Limiting**: Implement per-user/IP rate limits
- **Caching**: Cache frequent query embeddings
- **Monitoring**: Log token counts and latency
- **Fallback**: Have response templates if LLM fails
- **Costs**: Monitor Vertex AI API usage and billing

---

**Next Steps**: Implement `LocalDataSourceImpl` with actual Firebase or custom backend integration.
