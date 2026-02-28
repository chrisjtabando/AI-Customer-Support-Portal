# Contributing Guide

Thank you for your interest in contributing to the AI Customer Support Portal!

## Getting Started

1. **Fork** this repository
2. **Clone** your fork locally
3. **Create** a feature branch: `git checkout -b feature/my-feature`
4. **Make** your changes
5. **Test** thoroughly
6. **Commit** with clear messages
7. **Push** to your fork
8. **Create** a Pull Request

## Code Standards

### Dart/Flutter

- Follow [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines
- Use `flutter analyze` to check for issues
- Format code with `dart format .`
- Keep functions small and focused
- Add documentation comments for public APIs

```dart
/// Streams chat responses from the AI engine.
///
/// Returns an [Either] containing a [Stream] of [ChatMessage] entities
/// or a [Failure] on error.
Future<Either<Failure, Stream<ChatMessage>>> streamChatResponse(
  String userMessage,
  List<ChatMessage> conversationHistory,
) async {
  // Implementation...
}
```

### Architecture

- Respect the **Clean Architecture** layers:
  - **Presentation**: UI, state management (Riverpod)
  - **Domain**: Business logic, entities, repository interfaces
  - **Data**: Repository implementations, data sources, models
  - **Core**: Constants, utilities, error handling

- New features should flow: **Presentation → Domain → Data → Core**
- Use dependency injection via `dependency_injection.dart`
- Add repositories as interfaces in domain, implementations in data

### Testing

- Write unit tests for repositories and use cases
- Test state notifiers for complex logic
- Mock external dependencies

```dart
test('SendChatMessageUsecase returns Either<Failure, void>', () async {
  final usecase = SendChatMessageUsecase(mockRepository);
  final result = await usecase(chatMessage);
  
  expect(result, isA<Right>());
});
```

## Committing Changes

Use clear, descriptive commit messages:

```
feat: add semantic search to knowledge base
fix: resolve stream leak in chat notifier
docs: update LLM integration guide
chore: update dependencies
```

## Documentation

- Update relevant markdown files when changing features
- Ensure comments explain *why*, not just *what*
- Add examples for complex APIs
- Keep README.md and SETUP.md current

## Reporting Issues

- Use GitHub Issues for bugs and feature requests
- Provide:
  - Clear title and description
  - Steps to reproduce (for bugs)
  - Expected vs actual behavior
  - Flutter/Dart versions
  - Platform (iOS, Android, Web, Windows, etc.)

## Security

- **Never** commit API keys, passwords, or secrets
- Use environment variables for sensitive data
- Report security vulnerabilities privately (don't open public issues)

## LLM Integration

If adding LLM support:

1. Implement `AIEngineInterface`
2. Add configuration to `AIEngineConfig`
3. Update `dependency_injection.dart`
4. Document setup steps in README.md
5. Add example in `AI_ENGINE_GUIDE.md`

```dart
class MyLLMEngineService implements AIEngineInterface {
  final MyLLMClient client;
  
  @override
  Stream<AIStreamResponse> streamChatResponse({...}) {
    // Implementation
  }
  
  // Other required methods...
}
```

## Before Submitting PR

- [ ] Code follows Dart style guide
- [ ] `flutter analyze` has no errors/warnings
- [ ] `dart format .` has been run
- [ ] Tests pass
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] No API keys or secrets included

## Questions?

Open an issue or start a discussion. We're here to help!

---

**Thank you for contributing! 🎉**
