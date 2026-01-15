# Best Practices & Code Standards

## Naming Conventions

### Variables & Functions
```dart
// ✅ Good
String userName;
int maxRetries;
bool isLoading;
Future<List<User>> fetchUsers();

// ❌ Avoid
String username;
int Max_Retries;
bool loading;
Future fetchUsers();
```

### Classes & Types
```dart
// ✅ Good
class UserProfile {}
class HomePageState {}
typedef UserCallback = Function(User);

// ❌ Avoid
class userProfile {}
class home_page_state {}
```

### Constants
```dart
// ✅ Good
const String appName = 'My App';
const double defaultPadding = 16.0;
const Duration timeout = Duration(seconds: 30);

// ❌ Avoid
const APP_NAME = 'My App';
const defaultpadding = 16.0;
```

### File Names
```dart
// ✅ Good
lib/pages/home_page.dart
lib/widgets/user_card.dart
lib/services/api_service.dart

// ❌ Avoid
lib/pages/HomePage.dart
lib/widgets/UserCard.dart
lib/services/APIService.dart
```

---

## Code Organization

### File Structure
```dart
1. Imports
2. Constants
3. Class/Widget Definition
4. Constructor
5. Properties/State Variables
6. Getters/Setters
7. Lifecycle Methods (if applicable)
8. Build/Main Method
9. Private Methods
10. Static Methods
```

### Example
```dart
import 'package:flutter/material.dart';

const double _defaultPadding = 16.0;

class ProfileCard extends StatelessWidget {
  final String userName;
  final String email;

  const ProfileCard({
    Key? key,
    required this.userName,
    required this.email,
  }) : super(key: key);

  String get displayName => userName.toUpperCase();

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(_defaultPadding),
        child: _buildContent(),
      ),
    );
  }

  Widget _buildContent() {
    return Column(
      children: [
        Text(displayName),
        Text(email),
      ],
    );
  }

  static String formatEmail(String email) {
    return email.toLowerCase();
  }
}
```

---

## Documentation Standards

### Widget Documentation
```dart
/// A user profile card displaying user information.
///
/// This widget shows the user's name and email in a Material Card.
/// The name is displayed in uppercase.
///
/// Example usage:
/// ```dart
/// ProfileCard(
///   userName: 'John Doe',
///   email: 'john@example.com',
/// )
/// ```
///
/// See also:
///  * [UserProfile], for the data model
///  * [Card], the underlying Material widget
class ProfileCard extends StatelessWidget {
  // ...
}
```

### Function Documentation
```dart
/// Fetches user profile from the API.
///
/// Returns a [User] object if successful.
/// Throws [ApiException] if the request fails.
///
/// Parameters:
///   - [userId]: The unique identifier of the user
///
/// Example:
/// ```dart
/// final user = await getUserProfile('123');
/// ```
Future<User> getUserProfile(String userId) async {
  // Implementation
}
```

### Complex Logic Comments
```dart
// Calculate pagination offset for current page
// Formula: offset = (pageNumber - 1) * pageSize
final offset = (page - 1) * pageSize;

// Retry logic: exponential backoff with max 3 retries
for (int retry = 0; retry < 3; retry++) {
  try {
    return await fetchData();
  } catch (e) {
    await Future.delayed(Duration(seconds: 2 ^ retry));
  }
}
```

---

## Error Handling

### Try-Catch Pattern
```dart
try {
  final data = await fetchData();
  return data;
} on SocketException catch (e) {
  // Handle network errors
  print('Network error: $e');
  rethrow;
} on FormatException catch (e) {
  // Handle parsing errors
  print('Format error: $e');
  rethrow;
} catch (e) {
  // Handle unexpected errors
  print('Unexpected error: $e');
  rethrow;
}
```

### Custom Exceptions
```dart
class ApiException implements Exception {
  final String message;
  final int? statusCode;

  ApiException(this.message, [this.statusCode]);

  @override
  String toString() => 'ApiException: $message';
}

// Usage
if (response.statusCode != 200) {
  throw ApiException(
    'Failed to fetch data',
    response.statusCode,
  );
}
```

---

## Widget Best Practices

### Extract Widgets
```dart
// ❌ Bad: Large build method
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: Text('Home')),
    body: Column(
      children: [
        UserHeader(...),
        UserStats(...),
        UserActions(...),
      ],
    ),
  );
}

// ✅ Good: Extracted widgets
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: _buildAppBar(),
    body: Column(
      children: [
        _UserHeader(),
        _UserStats(),
        _UserActions(),
      ],
    ),
  );
}

Widget _buildAppBar() {
  return AppBar(title: Text('Home'));
}

class _UserHeader extends StatelessWidget {
  @override
  Widget build(BuildContext context) => UserHeader();
}
```

### Use Constants
```dart
// ✅ Good: Extracted constants
class Dimensions {
  static const double defaultPadding = 16.0;
  static const double smallPadding = 8.0;
  static const double cornerRadius = 12.0;
}

class AppColors {
  static const Color primary = Color(0xFF2196F3);
  static const Color error = Color(0xFFE53935);
}

// Usage
Padding(
  padding: EdgeInsets.all(Dimensions.defaultPadding),
  child: Container(
    color: AppColors.primary,
  ),
)
```

---

## Null Safety Best Practices

### Null-Safe Patterns
```dart
// ✅ Good: Explicit null checks
String displayName(String? name) {
  return name ?? 'Unknown';
}

// ✅ Good: Null-coalescing operator
final value = getUserName() ?? 'Guest';

// ✅ Good: Safe navigation
final email = user?.profile?.email;

// ✅ Good: Null assertion (careful!)
final name = userName!;  // Assert not null

// ❌ Avoid: Unchecked access
final email = user.profile.email;  // Null reference error
```

---

## Testing Standards

### Test File Structure
```dart
// test/widgets/user_card_test.dart

import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:your_app/widgets/user_card.dart';

void main() {
  group('UserCard Widget', () {
    testWidgets('displays user information', (WidgetTester tester) async {
      await tester.pumpWidget(
        MaterialApp(
          home: UserCard(
            userName: 'John',
            email: 'john@example.com',
          ),
        ),
      );

      expect(find.text('JOHN'), findsOneWidget);
      expect(find.text('john@example.com'), findsOneWidget);
    });

    testWidgets('shows uppercase name', (WidgetTester tester) async {
      // Test implementation
    });
  });
}
```

---

## State Management Best Practices

### Provider Pattern
```dart
// ✅ Good: Scoped provider
final userProvider = StateNotifierProvider<UserNotifier, User>(
  (ref) => UserNotifier(),
);

// ✅ Good: Use Consumer
Consumer(
  builder: (context, ref, child) {
    final user = ref.watch(userProvider);
    return Text(user.name);
  },
)

// ✅ Good: Selector for performance
Selector<UserProvider, String>(
  selector: (_, provider) => provider.user.name,
  builder: (_, name, __) => Text(name),
)
```

### Avoid Global State
```dart
// ❌ Bad: Global mutable state
User? globalUser;

// ✅ Good: Managed state
final userProvider = StateProvider<User>(...);
```

---

## Performance Best Practices

### Use Const
```dart
// ✅ Good: Const constructor
const SizedBox(height: 16);
const Text('Hello');

// ❌ Bad: Creates new widget each build
SizedBox(height: 16);
Text('Hello');
```

### Optimize Lists
```dart
// ✅ Good: ListView.builder
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ItemTile(items[index]);
  },
)

// ❌ Bad: Loads all items
ListView(
  children: items.map((item) => ItemTile(item)).toList(),
)
```

### Lazy Initialization
```dart
// ✅ Good: Late initialization
late Database _db;

void initialize() {
  _db = Database();
}

// ✅ Good: Lazy computed value
String? _cachedDisplayName;
String get displayName {
  return _cachedDisplayName ??= computeName();
}
```

---

## Git Commit Messages

### Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Examples
```bash
# Feature
git commit -m "feat(auth): add login screen"

# Bug fix
git commit -m "fix(profile): handle null user data"

# Refactoring
git commit -m "refactor(ui): extract reusable widgets"

# Documentation
git commit -m "docs(readme): add setup instructions"

# Detailed commit
git commit -m "feat(profile): add profile page with validation

- Add ProfilePage widget
- Implement form validation
- Add error handling for API calls
- Update navigation routes

Closes #123"
```

### Commit Types
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code reorganization
- `docs`: Documentation
- `style`: Formatting changes
- `test`: Test additions/changes
- `chore`: Build/dependency changes

---

## Code Review Checklist

Before committing:

- [ ] Code is formatted: `dart format lib/`
- [ ] No warnings: `flutter analyze`
- [ ] Tests pass: `flutter test`
- [ ] Null safety: No unsafe access
- [ ] Comments: Complex logic documented
- [ ] Performance: No unnecessary rebuilds
- [ ] Naming: Variables/functions clearly named
- [ ] Imports: Organized and clean
- [ ] Constants: Extracted and reused
- [ ] Error handling: Edge cases covered

---

## Documentation Checklist

Before submitting PR:

- [ ] Functions documented with doc comments
- [ ] Complex logic has inline comments
- [ ] README updated if needed
- [ ] CHANGELOG updated
- [ ] Examples provided
- [ ] Related issues linked

---

**Last Updated:** January 2026  
**Follow these standards for professional-quality code!**