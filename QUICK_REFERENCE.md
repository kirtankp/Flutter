# Flutter Quick Reference Guide

## Essential Shortcuts (VS Code)

| Shortcut | Action |
|----------|--------|
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+/` | Toggle comment |
| `Alt+Shift+F` | Format document |
| `F5` | Start debugging |
| `Ctrl+F5` | Debug without stopping |
| `Ctrl+Shift+D` | Open debug panel |
| `Ctrl+B` | Toggle sidebar |

---

## Flutter Commands

### Project Management
```bash
flutter create <project_name>           # Create new project
flutter pub get                         # Install dependencies
flutter pub upgrade                     # Upgrade dependencies
flutter pub add <package>              # Add package
flutter pub remove <package>           # Remove package
```

### Running
```bash
flutter run                            # Run on connected device
flutter run -d <device_id>            # Run on specific device
flutter run --release                 # Release build
flutter devices                        # List connected devices
```

### Development
```bash
flutter hot-reload                     # Hot reload (press 'r')
flutter hot-restart                    # Full restart (press 'R')
flutter logs                           # View logs
flutter analyze                        # Check code issues
dart format lib/                       # Format code
flutter doctor                         # Verify setup
```

### Building
```bash
flutter build apk                      # Build APK for Android
flutter build aab                      # Build App Bundle
flutter build web                      # Build for web
flutter clean                          # Clean build artifacts
```

---

## Widget Cheat Sheet

### Layout Widgets
```dart
Row()           // Horizontal layout
Column()        // Vertical layout
Stack()         // Layered widgets
Padding()       // Add space around widget
Align()         // Position within space
Container()     // Box with styling
SizedBox()      // Fixed size container
Expanded()      // Fill available space
Flexible()      // Flexible sizing
Wrap()          // Flow layout
GridView()      // Grid layout
ListView()      // Scrollable list
```

### Text & Input
```dart
Text()              // Display text
TextField()         // Input field
TextFormField()     // Form field with validation
Button()            // Clickable button
ElevatedButton()    // Material button
```

### UI Elements
```dart
AppBar()           // Top app bar
Scaffold()         // Basic layout
FloatingActionButton()  // FAB button
Card()             // Material card
Drawer()           // Navigation drawer
```

### State Management
```dart
StatelessWidget    // Immutable widget
StatefulWidget     // Mutable widget
Consumer()         // Provider consumer
```

---

## Common Patterns

### Stateless Widget Template
```dart
class MyWidget extends StatelessWidget {
  const MyWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Text('Hello'),
    );
  }
}
```

### Stateful Widget Template
```dart
class MyWidget extends StatefulWidget {
  const MyWidget({Key? key}) : super(key: key);

  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  int counter = 0;

  @override
  Widget build(BuildContext context) {
    return FloatingActionButton(
      onPressed: () {
        setState(() {
          counter++;
        });
      },
      child: Text('$counter'),
    );
  }
}
```

### Safe Null Check
```dart
String? name;

// Safe access
print(name ?? 'Unknown');  // Print Unknown if null

// Safe call
name?.toUpperCase();       // Only call if not null
```

---

## Material Design Colors

```dart
Colors.red           // Red
Colors.blue          // Blue
Colors.green         // Green
Colors.amber         // Amber
Colors.grey          // Grey
Colors.transparent   // Transparent
Colors.white         // White
Colors.black         // Black

// With opacity
Colors.red.withOpacity(0.5)
```

---

## Common Modifiers

```dart
// Padding
Padding(
  padding: EdgeInsets.all(16),
  child: widget,
)

// With rounded corners
ClipRRect(
  borderRadius: BorderRadius.circular(12),
  child: widget,
)

// Shadow
Container(
  decoration: BoxDecoration(
    boxShadow: [
      BoxShadow(
        color: Colors.grey.withOpacity(0.5),
        blurRadius: 5,
      )
    ],
  ),
)

// Border
Container(
  decoration: BoxDecoration(
    border: Border.all(color: Colors.black),
  ),
)
```

---

## Debugging Tips

### Print Statements
```dart
print('Value: $value');
print('Object: ${object.toString()}');
```

### Using Flutter DevTools
```bash
# Start app with DevTools
flutter run --devtools

# Or open manually
flutter devtools
```

### Check Widget Info
```dart
// Right-click widget in DevTools
// Select "Inspect Widget"
```

---

## Performance Tips

### Memory Optimization
```dart
// Good: Const
const SizedBox(height: 16)

// Bad: Creates new object
SizedBox(height: 16)

// Good: ListView.builder for long lists
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => Text(items[index]),
)

// Bad: ListView with Column (loads all items)
ListView(
  children: [
    for (var item in items)
      Text(item)
  ],
)
```

### Build Performance
```dart
// RepaintBoundary for expensive widgets
RepaintBoundary(
  child: ExpensiveWidget(),
)

// Avoid rebuilds
Consumer(
  builder: (context, ref, child) {
    // Only rebuilds when needed
    return widget;
  },
)
```

---

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Hot reload not working | Try full restart with `R` |
| Device not detected | Check `flutter devices` |
| Build fails | Run `flutter clean` and retry |
| Package not found | Run `flutter pub get` |
| Emulator too slow | Use physical Android phone |
| Port in use | Kill ADB: `adb kill-server` |

---

## Resources

### Official Documentation
- Flutter Docs: https://flutter.dev
- Dart Docs: https://dart.dev
- Pub.dev: https://pub.dev

### Learning
- Flutter Codelabs: https://flutter.dev/learn
- Flutter YouTube Channel: https://youtube.com/flutterdev
- FreeCodeCamp Flutter Detailed Video: https://www.youtube.com/watch?v=VPvVD8t02U8
- Clean Architecture Flutter: https://www.youtube.com/@ResoCoder
- State Management: https://www.youtube.com/@CodeWithAndrea

### Community
- Stack Overflow: Tag `flutter`
- GitHub Issues: flutter/flutter
- Reddit: r/Flutter
- Discord: Flutter Community

---

## Next Phase Tips

### Before Moving to Phase 2
- Comfortable with basic widgets? ✓
- Can create layouts without docs? ✓
- Understand Stateless vs Stateful? ✓
- Hot Reload workflow natural? ✓

### Review Checklist
- [ ] Review Phase 1 README
- [ ] Complete all 3 tasks
- [ ] Refactor code for reusability
- [ ] Document your learnings
- [ ] Commit to git with clear messages

---

**Last Updated:** January 2026  
**Keep this handy while developing!**