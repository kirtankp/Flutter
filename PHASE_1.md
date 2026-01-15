# 🎯 Phase 1: Flutter Fundamentals

Learn the core concepts that form the foundation of all Flutter development.

**Back to main guide:** [README.md](README.md)  
**What to do after Phase 1:** [PHASE_2.md](PHASE_2.md)

---

## What is Phase 1?

Phase 1 teaches you **how Flutter actually works**. It's about understanding:
- What are widgets and how do they combine?
- How does Flutter manage screen updates?
- How do you build UIs programmatically?
- How does state management work at the basic level?

This phase is **essential**. Master these concepts and everything else becomes much easier.

---

## 📚 Core Concepts to Learn

### 1. Flutter and Dart Basics

**What to Understand:**
- Flutter is a UI framework (not a programming language)
- Dart is the programming language Flutter uses
- Everything in Flutter is a Widget
- Widgets are like Lego blocks - combine them to build UIs

**Why It Matters:**
You need to think in terms of widgets. This mental model is fundamental to Flutter.

**Resources:**
- [Flutter Official Documentation](https://flutter.dev/docs)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Widget Catalog](https://flutter.dev/docs/development/ui/widgets)

**Practice:**
```dart
// This is your first widget - understand what each part does
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('My First App')),
        body: const Center(
          child: Text('Hello Flutter!'),
        ),
      ),
    );
  }
}
```

---

### 2. Stateless Widgets

**What to Understand:**
- A widget that doesn't change
- Used for static content
- Fast and simple
- Cannot update itself

**When to Use:**
- Headers, titles, static text
- Icons, images
- Buttons (basic)
- Anything that doesn't need to remember state

**Example:**
```dart
class WelcomeScreen extends StatelessWidget {
  const WelcomeScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Welcome')),
      body: const Center(
        child: Text('Welcome to Flutter!'),
      ),
    );
  }
}
```

---

### 3. Stateful Widgets

**What to Understand:**
- A widget that can change
- Remembers information (state)
- Updates when state changes
- Core to interactive apps

**When to Use:**
- Anything that needs to remember data
- Forms, buttons that do something
- Counters, toggles, animations
- Most interactive widgets

**Example:**
```dart
class CounterApp extends StatefulWidget {
  const CounterApp({Key? key}) : super(key: key);

  @override
  State<CounterApp> createState() => _CounterAppState();
}

class _CounterAppState extends State<CounterApp> {
  int counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Count: $counter'),
            ElevatedButton(
              onPressed: () {
                setState(() {
                  counter++;
                });
              },
              child: const Text('Increment'),
            ),
          ],
        ),
      ),
    );
  }
}
```

**Key Concept - setState():**
When you call `setState()`, Flutter:
1. Runs the code inside setState()
2. Updates your state variables
3. Rebuilds the widget with new values
4. Screen updates to show new data

---

### 4. Layouts (Row, Column, Stack)

**What to Understand:**
- How to arrange widgets on screen
- Row = horizontal arrangement
- Column = vertical arrangement
- Stack = layering widgets

**Examples:**

**Column (vertical):**
```dart
Column(
  children: [
    const Text('First'),
    const Text('Second'),
    const Text('Third'),
  ],
)
```

**Row (horizontal):**
```dart
Row(
  children: [
    const Text('Left'),
    const Text('Middle'),
    const Text('Right'),
  ],
)
```

**Stack (layers):**
```dart
Stack(
  children: [
    // Background
    Container(color: Colors.blue, width: 100, height: 100),
    // Overlay
    Positioned(
      top: 20,
      left: 20,
      child: Container(color: Colors.red, width: 60, height: 60),
    ),
  ],
)
```

---

### 5. Essential Widgets You'll Use

**Text** - Display text
```dart
Text(
  'Hello World',
  style: TextStyle(fontSize: 24, color: Colors.blue),
)
```

**Container** - Box with styling (padding, margin, color)
```dart
Container(
  padding: const EdgeInsets.all(16),
  margin: const EdgeInsets.all(8),
  color: Colors.grey[200],
  child: const Text('Box content'),
)
```

**ElevatedButton** - Button that does something
```dart
ElevatedButton(
  onPressed: () {
    print('Button pressed!');
  },
  child: const Text('Press Me'),
)
```

**TextField** - Get text input from user
```dart
TextField(
  decoration: InputDecoration(
    labelText: 'Enter your name',
    hintText: 'Your name here',
  ),
)
```

**Image** - Display images
```dart
Image.network('https://example.com/image.png')
// or
Image.asset('assets/images/my_image.png')
```

**ListView** - Scrollable list of items
```dart
ListView(
  children: const [
    Text('Item 1'),
    Text('Item 2'),
    Text('Item 3'),
  ],
)
```

---

## 🛠️ Hands-On Tasks

Complete these tasks in order. Each builds on previous knowledge.

### Task 1: Counter App (Your First Stateful Widget)

**Goal:** Create a simple counter that increments when you tap a button

**Requirements:**
- Display a number
- Button to increment the number
- Button to decrement the number
- Reset button to go back to 0
- Clean UI with proper spacing

**Learning Focus:**
- setState() and how state works
- Stateful widgets
- Basic layout with Column and Row

**Deliverables:**
- Working app on your phone
- Screenshot showing all 3 buttons working

---

### Task 2: Profile Screen

**Goal:** Display a user profile with multiple widgets

**Requirements:**
- Profile picture (use any image)
- User name
- User bio/description
- Email, phone number displayed
- Buttons: Edit, Message, Follow
- Use proper spacing and alignment

**Learning Focus:**
- Complex layouts
- Container and padding
- Combining multiple widgets
- Reusable widget patterns

**Deliverables:**
- Polished profile screen
- Screenshot on your phone

---

### Task 3: Login Screen

**Goal:** Create a realistic login interface

**Requirements:**
- Email input field
- Password input field
- "Login" button
- "Forgot Password?" link
- "Sign Up" link
- Proper form validation (optional but recommended)
- Nice visual design

**Learning Focus:**
- TextField widgets
- Form handling
- Managing multiple form fields
- Button callbacks
- Text validation

**Deliverables:**
- Working login screen
- Should accept input and validate (print to console)
- Screenshot on your phone

---

## 💻 Phase 1 Project Structure

After Phase 1, your project should have this structure:

```
lib/
├── main.dart                 # App entry point
├── screens/
│   ├── counter_screen.dart
│   ├── profile_screen.dart
│   └── login_screen.dart
└── widgets/
    └── (reusable widgets here)
```

---

## 🎓 Key Principles to Remember

### The Widget Tree
Every Flutter app is a tree of widgets:
```
MyApp (root)
├── MaterialApp
├── Scaffold
├── Column
├── Text
├── ElevatedButton
└── ...
```

### Rebuild Understanding
When state changes, Flutter rebuilds that widget and all its children. The more you understand this, the better you'll code.

### Hot Reload
Press 'R' in terminal or hot reload button in VS Code. Changes appear instantly (in most cases). This is your best friend.

### Code Organization
- Put each screen in its own file
- Use descriptive names
- Comment complex logic
- Keep files focused (don't mix multiple concepts)

---

## ✅ Phase 1 Completion Checklist

Before moving to Phase 2, verify you:

- [ ] Understand what a Widget is
- [ ] Can create StatelessWidget without looking at example
- [ ] Can create StatefulWidget without looking at example
- [ ] Know difference between StatelessWidget and StatefulWidget
- [ ] Understand setState() and how it triggers rebuilds
- [ ] Can build layouts with Row and Column
- [ ] Completed and tested Counter App on your phone
- [ ] Completed and tested Profile Screen on your phone
- [ ] Completed and tested Login Screen on your phone
- [ ] Can run apps with hot reload
- [ ] Understand the widget tree concept
- [ ] Comfortable with basic widgets (Text, Button, TextField, Container, etc.)

---

## 🚀 Troubleshooting

**"My app won't run"**
- Check for syntax errors (red squiggles in VS Code)
- Try `flutter clean` and `flutter pub get` in terminal
- Rebuild: `flutter run`

**"Hot reload doesn't work"**
- Make sure you saved the file
- In terminal, press 'R' to hot reload
- If still doesn't work: press 'r' for full restart

**"Widget looks different on phone than my laptop"**
- Different screen sizes render differently
- Use `MediaQuery` to adapt to screen size (advanced topic)
- Test on both emulator and real phone

**"My button doesn't do anything"**
- Check if `onPressed` callback is set
- Verify `setState()` is called for state changes
- Check the console for errors

---

## 📖 Additional Resources

### Learning Materials
- [Flutter Codelabs - Write Your First Flutter App](https://codelabs.developers.google.com/codelabs/first-flutter-app-pt1)
- [Flutter for Android Developers](https://flutter.dev/docs/get-started/flutter-for/android-devs) (good context)
- [Flutter Widget of the Week](https://www.youtube.com/playlist?list=PLjxrf2q8roU23XGwZ3Hx8ZxsbmxJKMurV) (YouTube series)

### Practice Resources
- [DartPad](https://dartpad.dev) - Practice Dart online
- [Flutter Documentation Samples](https://flutter.dev/docs/cookbook)
- [GitHub Flutter Examples](https://github.com/flutter/samples)

---

## 🎉 What's Next?

Once you complete all three tasks and feel comfortable with Phase 1 concepts:

1. Review your code - make sure it's clean
2. Take screenshots of all three apps
3. Move to [PHASE_2.md](PHASE_2.md)
4. In Phase 2, you'll learn navigation (moving between screens) and better state management

---

**Status:** Ready to start Phase 1? Begin with Task 1: Counter App! 💪