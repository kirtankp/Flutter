# 🎯 Phase 2: Building Real Apps

Learn how to build multi-screen applications with data, navigation, and state management.

**Back to main guide:** [README.md](README.md)  
**Previous phase:** [PHASE_1.md](PHASE_1.md)  
**What to do after Phase 2:** [PHASE_3.md](PHASE_3.md)

---

## What is Phase 2?

Phase 2 teaches you how to build **real applications** that:
- Have multiple screens/pages
- Navigate between screens
- Fetch data from the internet (APIs)
- Save data on the phone
- Handle loading and error states

This is where Flutter becomes powerful and practical.

---

## 📚 Core Concepts to Learn

### 1. Navigation - Moving Between Screens

**What to Understand:**
- How to navigate from one screen to another
- Push and pop navigation
- Passing data between screens
- Named routes
- Bottom navigation vs stack-based navigation

**Why It Matters:**
Real apps have multiple screens. You must know how to navigate cleanly.

**Examples:**

**Basic Navigation (Push):**
```dart
// Go to a new screen
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => const SecondScreen(),
  ),
);

// Come back from a screen (automatic with back button)
Navigator.pop(context);
```

**Passing Data Between Screens:**
```dart
// Send data to new screen
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailScreen(userId: 123),
  ),
);

// In DetailScreen
class DetailScreen extends StatelessWidget {
  final int userId;
  const DetailScreen({required this.userId});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('User $userId')),
    );
  }
}
```

**Return Data from Screen:**
```dart
// Pop and return data
Navigator.pop(context, 'result_data');

// In caller screen, get result
final result = await Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SecondScreen()),
);
print(result); // 'result_data'
```

---

### 2. Provider State Management

**What to Understand:**
- Why Provider is better than setState
- Creating providers
- Consuming providers
- Rebuilding only widgets that need updates
- Separating data logic from UI

**Why It Matters:**
`setState()` works for small apps but becomes messy quickly. Provider scales to larger apps.

**Installation:**
Add to `pubspec.yaml`:
```yaml
dependencies:
  provider: ^6.0.0
```

**Basic Example:**

**Create a Provider:**
```dart
// counter_provider.dart
import 'package:flutter/material.dart';

class CounterProvider extends ChangeNotifier {
  int _count = 0;

  int get count => _count;

  void increment() {
    _count++;
    notifyListeners(); // Tell UI to rebuild
  }

  void decrement() {
    _count--;
    notifyListeners();
  }
}
```

**Use Provider in App:**
```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => CounterProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

**Use in Widget:**
```dart
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // Listen to provider and rebuild when it changes
    final counter = context.watch<CounterProvider>();

    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Count: ${counter.count}'),
            ElevatedButton(
              onPressed: () => counter.increment(),
              child: const Text('Increment'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

### 3. Fetching Data from APIs

**What to Understand:**
- Making HTTP requests
- Handling JSON responses
- Error handling
- Loading states
- Parsing JSON to objects

**Why It Matters:**
Most real apps get data from servers. You need to know how to fetch and display it.

**Common HTTP Methods:**
- GET - Retrieve data
- POST - Send data
- PUT - Update data
- DELETE - Remove data

**Example - Fetch User Data:**

**Install HTTP package:**
```yaml
dependencies:
  http: ^1.1.0
```

**Create a Service:**
```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

class ApiService {
  static const String baseUrl = 'https://jsonplaceholder.typicode.com';

  static Future<List<Post>> getPosts() async {
    try {
      final response = await http.get(
        Uri.parse('$baseUrl/posts'),
      );

      if (response.statusCode == 200) {
        final json = jsonDecode(response.body) as List;
        return json.map((e) => Post.fromJson(e)).toList();
      } else {
        throw Exception('Failed to load posts');
      }
    } catch (e) {
      throw Exception('Error: $e');
    }
  }
}

class Post {
  final int id;
  final String title;
  final String body;

  Post({required this.id, required this.title, required this.body});

  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      id: json['id'],
      title: json['title'],
      body: json['body'],
    );
  }
}
```

**Use in Widget:**
```dart
class PostsScreen extends StatefulWidget {
  @override
  State<PostsScreen> createState() => _PostsScreenState();
}

class _PostsScreenState extends State<PostsScreen> {
  late Future<List<Post>> _posts;

  @override
  void initState() {
    super.initState();
    _posts = ApiService.getPosts();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Posts')),
      body: FutureBuilder<List<Post>>(
        future: _posts,
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }

          if (snapshot.hasError) {
            return Center(child: Text('Error: ${snapshot.error}'));
          }

          final posts = snapshot.data ?? [];
          return ListView.builder(
            itemCount: posts.length,
            itemBuilder: (context, index) {
              final post = posts[index];
              return ListTile(
                title: Text(post.title),
                subtitle: Text(post.body),
              );
            },
          );
        },
      ),
    );
  }
}
```

---

### 4. Local Data Storage

**What to Understand:**
- Saving data on phone storage
- SharedPreferences (simple key-value)
- Hive (more powerful local database)
- When to use each

**Why It Matters:**
Data should persist after app closes. You need ways to save and load data.

**Using SharedPreferences:**

**Install:**
```yaml
dependencies:
  shared_preferences: ^2.2.0
```

**Save and Load:**
```dart
import 'package:shared_preferences/shared_preferences.dart';

class StorageService {
  static Future<void> saveUsername(String username) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('username', username);
  }

  static Future<String?> getUsername() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getString('username');
  }

  static Future<void> saveFavorites(List<String> favorites) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setStringList('favorites', favorites);
  }

  static Future<List<String>> getFavorites() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getStringList('favorites') ?? [];
  }
}
```

**Using in App:**
```dart
// Save
await StorageService.saveUsername('John');

// Load
final username = await StorageService.getUsername();
print(username); // 'John'
```

---

## 🛠️ Hands-On Projects

Complete these projects in order. Each builds on previous knowledge.

### Project 1: Shopping App

**Goal:** Multi-screen app to browse and save favorite products

**Requirements:**
- List of products from API (use fake API)
- Product detail screen (navigate to it)
- Add to favorites functionality
- Favorites screen
- Save favorites locally (persist after restart)
- Loading indicators while fetching data

**Learning Focus:**
- Navigation between screens
- Fetching data from API
- Displaying lists
- Local storage with SharedPreferences
- Passing data between screens

**Deliverables:**
- Working app with all features
- Screenshots showing product list, detail, and favorites

---

### Project 2: Todo App with Provider

**Goal:** Todo app using Provider state management

**Requirements:**
- Add new todos
- Mark todos as complete/incomplete
- Delete todos
- Todos persist (save/load from storage)
- Use Provider for state management
- Show completion percentage

**Learning Focus:**
- Provider state management
- Complex state updates
- Mixing Provider with local storage
- Building with architecture in mind

**Deliverables:**
- Working todo app
- State management is clean and organized
- Screenshot showing todos and completion stats

---

### Project 3: News App

**Goal:** Fetch and display news articles from API

**Requirements:**
- Fetch news articles from free API (NewsAPI or similar)
- Display articles in a list
- Click article to view full details
- Search functionality
- Filter by category
- Pull-to-refresh
- Loading indicators

**Learning Focus:**
- More complex API integration
- Handling large data lists
- Search and filter operations
- Pull-to-refresh widget
- Better error handling

**Deliverables:**
- Working news app
- Can fetch and display articles
- Screenshot showing news list and article detail

---

### Project 4: Weather App

**Goal:** Show weather for different cities

**Requirements:**
- Fetch weather from API (OpenWeatherMap or similar)
- Search for different cities
- Show current weather and forecast
- Display weather icon and conditions
- Save favorite cities
- Unit conversion (Celsius/Fahrenheit)

**Learning Focus:**
- API with query parameters
- Complex JSON parsing
- Multiple API endpoints
- More challenging data structures
- Favorite management

**Deliverables:**
- Working weather app
- Can search cities and show weather
- Screenshot showing weather for a city

---

### Project 5: Offline Todo App

**Goal:** Todo app that works without internet (advanced storage)

**Requirements:**
- Same as Project 2 (Todo with Provider)
- Works completely offline
- Use Hive for better data storage (optional)
- Sync data when online (future feature)
- Export todos as CSV or JSON
- Import todos from file

**Learning Focus:**
- Advanced local storage patterns
- Working with files
- Data import/export
- Building resilient offline-first apps

**Deliverables:**
- Fully functional offline todo app
- Data persists and can be exported
- Screenshot showing todos and export feature

---

## 📚 Key Patterns to Learn

### The Repository Pattern
Separate data fetching from UI:

```dart
// Repository handles all data operations
class PostRepository {
  final ApiService apiService;
  final StorageService storageService;

  PostRepository({required this.apiService, required this.storageService});

  Future<List<Post>> getPosts() async {
    try {
      final posts = await apiService.getPosts();
      await storageService.savePosts(posts);
      return posts;
    } catch (e) {
      return await storageService.getCachedPosts();
    }
  }
}

// Provider uses repository
class PostProvider extends ChangeNotifier {
  final PostRepository repository;
  List<Post> _posts = [];
  bool _loading = false;

  PostProvider({required this.repository});

  Future<void> loadPosts() async {
    _loading = true;
    notifyListeners();
    _posts = await repository.getPosts();
    _loading = false;
    notifyListeners();
  }
}
```

### The Model/DTO Pattern
Separate data models from UI:

```dart
// API response model
class UserResponse {
  final int id;
  final String name;
  final String email;

  UserResponse({required this.id, required this.name, required this.email});

  factory UserResponse.fromJson(Map<String, dynamic> json) {
    return UserResponse(
      id: json['id'],
      name: json['name'],
      email: json['email'],
    );
  }
}

// Domain model for your app
class User {
  final int id;
  final String displayName;
  final String contact;

  User({required this.id, required this.displayName, required this.contact});

  factory User.fromResponse(UserResponse response) {
    return User(
      id: response.id,
      displayName: response.name,
      contact: response.email,
    );
  }
}
```

---

## 📊 Phase 2 Project Structure

```
lib/
├── main.dart
├── models/
│   ├── user.dart
│   ├── post.dart
│   └── product.dart
├── services/
│   ├── api_service.dart
│   ├── storage_service.dart
│   └── weather_service.dart
├── providers/
│   ├── counter_provider.dart
│   ├── post_provider.dart
│   └── todo_provider.dart
├── screens/
│   ├── home_screen.dart
│   ├── detail_screen.dart
│   ├── favorites_screen.dart
│   └── search_screen.dart
└── widgets/
    ├── product_card.dart
    ├── post_item.dart
    └── loading_widget.dart
```

---

## ✅ Phase 2 Completion Checklist

Before moving to Phase 3, verify you:

- [ ] Understand Navigator and screen pushing/popping
- [ ] Can pass data between screens
- [ ] Know how to use Provider
- [ ] Can fetch data from APIs
- [ ] Handle loading and error states
- [ ] Can save and load data locally
- [ ] Completed Shopping App project
- [ ] Completed Todo App with Provider
- [ ] Completed News App project
- [ ] Completed Weather App project
- [ ] Completed Offline Todo App project
- [ ] Code is organized and clean
- [ ] All projects work on real phone

---

## 🚀 Troubleshooting

**"API returns error 401"**
- Check API key if required
- Check if API endpoint is correct
- Verify internet connection

**"Data isn't saving"**
- Check storage path permissions
- Verify you're calling save method
- On real phone, different from emulator permissions

**"Navigation doesn't work"**
- Ensure you have MaterialApp as root
- Check Navigator context is correct
- Verify screen class is imported

**"Provider not updating UI"**
- Check you called `notifyListeners()`
- Verify you're using `context.watch()`
- Check provider is registered in MultiProvider

---

## 📖 Additional Resources

### Navigation
- [Flutter Navigation Docs](https://flutter.dev/docs/development/ui/navigation)
- [Named Routes](https://flutter.dev/docs/cookbook/navigation/navigate-with-arguments)

### Provider
- [Provider Package](https://pub.dev/packages/provider)
- [Provider Examples](https://github.com/rrousselGit/provider)

### API Integration
- [HTTP Package Docs](https://pub.dev/packages/http)
- [Dio Alternative](https://pub.dev/packages/dio)
- [JSONPlaceholder Test API](https://jsonplaceholder.typicode.com)

### Local Storage
- [SharedPreferences](https://pub.dev/packages/shared_preferences)
- [Hive Package](https://pub.dev/packages/hive)

---

## 🎉 What's Next?

Once you complete all 5 projects and feel comfortable with:
- Navigation and screen management
- Provider state management
- API integration
- Local data storage

Move to [PHASE_3.md](PHASE_3.md) to learn professional architecture patterns and Firebase integration.

---

**Status:** Phase 2 - Real Apps Development 🚀