# Flutter Application 1 - Counter App

A simple Flutter counter application that demonstrates core Flutter concepts including state management, widgets, and device deployment.

## Project Overview

This is a beginner-level Flutter project that implements a basic counter application. The app features:
- A counter that starts at 0
- A floating action button to increment the counter
- Counter increments by 2 on each button click
- Material Design theme with deep purple color scheme
- Hot reload support for rapid development

## Features

- **Counter Display**: Shows the current counter value in large, readable text
- **Increment Button**: Floating action button (FAB) to increment the counter
- **Custom Increment**: Counter increments by 2 with each click (not the default 1)
- **State Management**: Uses `setState()` for simple state management
- **Responsive UI**: Centered layout that works on various screen sizes
- **Material Design**: Built with Flutter's Material Design components

## Project Structure

```
lib/
├── main.dart          # Entry point and all UI components
```

## Getting Started

### Prerequisites

- Flutter SDK installed and configured
- Android SDK and tools (for Android deployment)
- Android phone with USB debugging enabled (for device testing)

### Installation

1. Clone or navigate to the project directory:
   ```
   cd flutter_application_1
   ```

2. Get dependencies:
   ```
   flutter pub get
   ```

## Running the App

### On Physical Android Device

1. Connect your Android phone to your computer via USB
2. Enable USB Debugging on your phone:
   - Go to **Settings** → **Developer Options** → Enable **USB Debugging**
3. Run the app:
   ```
   flutter run
   ```
4. When prompted, select your physical device from the available options
5. The app will be built and installed on your phone

### Hot Reload

After making code changes, press `r` in the terminal to hot reload the app without losing application state.

### Hot Restart

Press `R` in the terminal to hot restart the app (this resets the application state).

## Code Structure

### Main Components

- **MyApp**: Root widget that configures the application theme and home page
- **MyHomePage**: Stateful widget that serves as the home page
- **_MyHomePageState**: State class that manages the counter value and increment logic

### Key Methods

- `_incrementCounter()`: Called when the FAB is pressed, increments counter by 2 and triggers UI rebuild via `setState()`

## Theme Configuration

The app uses a custom Material theme with:
- **Seed Color**: `Colors.deepPurple`
- **AppBar**: Uses the inverse primary color scheme
- **Typography**: Uses theme's `headlineMedium` style for the counter display

## Development Notes

- The counter increments by 2 (`_counter = _counter + 2`) instead of the default 1
- State is preserved during hot reload but reset on hot restart
- The app demonstrates basic state management without additional state management packages (Provider, Bloc, etc.)

## Future Enhancements

- Add reset button to reset counter to 0
- Add decrement button to decrease counter
- Implement persistent storage using `shared_preferences`
- Add animations for counter increment
- Create separate widget files for better code organization

## Testing

To run tests:
```
flutter test
```

## Troubleshooting

### Device Not Detected

If your phone is not detected:
1. Verify USB debugging is enabled on your phone
2. Check USB cable connection
3. Run `flutter devices` to see connected devices
4. If needed, run `adb kill-server` and then `adb start-server`

### Build Issues

If you encounter build issues:
1. Run `flutter clean`
2. Run `flutter pub get`
3. Try `flutter run` again

## Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Flutter Hot Reload](https://flutter.dev/docs/development/tools/hot-reload)
- [Material Design](https://material.io)

---

**Created**: January 2026  
**Status**: Learning Project
