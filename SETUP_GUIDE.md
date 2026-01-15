# Complete Setup Guide for Flutter Development

## Prerequisites Checklist

- [ ] Windows 10/11 installed
- [ ] Internet connection available
- [ ] 10GB free disk space
- [ ] Android phone with Android 6.0+
- [ ] USB cable for phone connection

---

## Step 1: Flutter SDK Installation

### 1.1 Download Flutter SDK

1. Go to [https://flutter.dev/docs/get-started/install/windows](https://flutter.dev/docs/get-started/install/windows)
2. Download Flutter SDK (Windows zip)
3. Extract to a stable location (recommended: `C:\Flutter`)

### 1.2 Add Flutter to PATH

**For Windows:**

1. Press `Win + X` → "System"
2. Click "Advanced system settings"
3. Click "Environment Variables"
4. Under "User variables", click "New"
5. Variable name: `FLUTTER_PATH`
6. Variable value: `C:\Flutter` (or your extraction path)
7. Under "System variables", find `Path` → Edit
8. Add: `C:\Flutter\bin`
9. Click OK and restart your computer

### 1.3 Verify Installation

```bash
# Open PowerShell or Command Prompt
flutter --version

# Should output:
# Flutter X.X.X • channel stable
```

---

## Step 2: Android SDK Setup

### 2.1 Install Android Studio (Recommended)

1. Download from [https://developer.android.com/studio](https://developer.android.com/studio)
2. Run installer and follow setup wizard
3. During setup, ensure "Android SDK" is checked
4. Complete installation

### 2.2 Install Required SDK Packages

In Android Studio:

1. Click "Tools" → "SDK Manager"
2. Go to "SDK Platforms" tab
3. Check "Android 11.0 (API 30)" or higher
4. Go to "SDK Tools" tab
5. Check:
   - [ ] Android SDK Platform-Tools
   - [ ] Android SDK Build-Tools
   - [ ] Android Emulator
   - [ ] Android SDK Command-line Tools
6. Click "Apply" → Accept licenses → Install

### 2.3 Verify Android Setup

```bash
flutter doctor -v

# Should show:
# ✓ Android SDK version X.X.X
# ✓ Android SDK Command-line Tools
# ✓ Android SDK Build-Tools
```

---

## Step 3: VS Code Setup

### 3.1 Install VS Code

1. Download from [https://code.visualstudio.com](https://code.visualstudio.com)
2. Run installer
3. Check "Add to PATH"
4. Complete installation

### 3.2 Install Required Extensions

In VS Code:

1. Press `Ctrl + Shift + X` (Extensions)
2. Search and install:
   - **Flutter** (by Dart Code) - Required
   - **Dart** (by Dart Code) - Required
   - **Flutter Widget Snippets** (by alexisvt) - Recommended
   - **Pubspec Assist** (by jeroen) - Recommended
   - **Error Lens** (by Alexander) - Recommended
   - **GitLens** (by GitKraken) - Recommended

### 3.3 Configure VS Code Settings

1. Press `Ctrl + ,` (Settings)
2. Search: "Flutter"
3. Set:
   - `Flutter: Dev Log Color`: "Yes"
   - `Flutter: Show Debug Output`: "Yes"
   - `Flutter: DevTools Location`: Default

4. Search: "Format on Save"
5. Check: "Editor: Format On Save"

### 3.4 Verify Flutter Extension

1. Open Command Palette: `Ctrl + Shift + P`
2. Type "Flutter: Doctor"
3. Should show all green checkmarks

---

## Step 4: Android Phone Setup for Debugging

### 4.1 Enable Developer Mode

**On Your Android Phone:**

1. Go to Settings
2. Scroll to "About phone"
3. Find "Build Number"
4. Tap "Build Number" **7 times** until you see "You are now a developer!"
5. Go back to Settings

### 4.2 Enable USB Debugging

1. Go to Settings
2. Search for "Developer options"
3. Toggle "USB Debugging" ON
4. Check "Verify apps over USB" (optional but recommended)

### 4.3 USB Connection Setup

**On Your PC:**

1. Connect Android phone via USB cable
2. On phone, if prompted:
   - Select "Transfer files" or "File Transfer" mode
   - Check "Always allow from this computer"
   - Tap "Allow" for USB debugging authorization
3. Open PowerShell/Command Prompt
4. Run:
   ```bash
   flutter devices
   ```
5. Should see your phone listed

**If device not detected:**

```bash
# Check ADB status
adb devices

# If offline, restart ADB
adb kill-server
adb start-server

# Reconnect phone and try again
flutter devices
```

---

## Step 5: First Run

### 5.1 Get Your Project Ready

```bash
# Navigate to project directory
cd "d:\Projects\Flutter Learning\flutter_application_1"

# Get dependencies
flutter pub get

# (Optional) Clean and rebuild
flutter clean
flutter pub get
```

### 5.2 Run on Android Phone

**Method 1: Terminal**
```bash
# List available devices
flutter devices

# Run on your phone
flutter run

# Or specific device
flutter run -d <device_name>
```

**Method 2: VS Code**
1. Open Command Palette: `Ctrl + Shift + P`
2. Type "Flutter: Select Device"
3. Choose your phone
4. Press `F5` to run

### 5.3 Hot Reload

Once app is running:
- Press `r` → Hot Reload (keeps state)
- Press `R` → Full Restart (resets state)
- Press `q` → Quit

---

## Step 6: Verify Complete Setup

Run this command to verify everything:

```bash
flutter doctor
```

**Expected output:**
```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, X.X.X)
[✓] Android toolchain - develop for Android devices (Android SDK version X.X.X)
[✓] Windows Version (Windows 10/11)
[✓] Android Studio (version X.X.X)
[✓] VS Code (version X.X.X)
[✓] Connected device (1 detected)
```

---

## Troubleshooting

### Issue: Flutter command not found

**Solution:**
```bash
# Check if Flutter is in PATH
echo $env:Path

# If not, add it manually
$env:Path += ";C:\Flutter\bin"

# Make permanent by following Step 1.2 again
```

### Issue: Android SDK not found

**Solution:**
```bash
# Set ANDROID_HOME
$env:ANDROID_HOME = "C:\Users\YourUsername\AppData\Local\Android\Sdk"

# Verify
flutter doctor -v
```

### Issue: Device not detected

**Solution:**
```bash
# Kill and restart ADB
adb kill-server
adb start-server

# Check device status
adb devices

# If device shows "offline", reconnect USB cable
# If device shows "unauthorized", check phone for permission prompt
```

### Issue: Port 5037 already in use

**Solution:**
```bash
# Find process using port
netstat -ano | findstr :5037

# Kill process
taskkill /PID <PID> /F

# Restart ADB
adb kill-server
adb start-server
```

### Issue: USB Debugging option not visible

**Solution:**
1. Tap "Build Number" more times (10-15 times)
2. Restart phone
3. Go back to Developer Options
4. USB Debugging should now appear

### Issue: "Waiting for the Android device to report its views"

**Solution:**
```bash
# This usually means app is loading
# Wait 30-60 seconds

# If persistent, restart:
flutter clean
flutter run
```

---

## Development Workflow

### Daily Setup

```bash
# 1. Ensure device is connected
flutter devices

# 2. Start development
cd "d:\Projects\Flutter Learning\flutter_application_1"
flutter run

# 3. Edit code in VS Code
# Edit any .dart file

# 4. Save file (Ctrl+S)
# Auto-format and Hot Reload

# 5. See changes on phone instantly!
```

### Useful Commands

```bash
# Check for issues
flutter analyze

# Format code
dart format lib/

# Check dependencies
flutter pub outdated

# Update dependencies
flutter pub upgrade

# Add new package
flutter pub add package_name

# Remove package
flutter pub remove package_name

# Run tests
flutter test

# Build APK for distribution
flutter build apk

# View logs
flutter logs
```

---

## Optional: Emulator Setup (Alternative to Phone)

If you prefer using an emulator:

```bash
# List available emulators
flutter emulators

# Create emulator (if none exist)
flutter emulators --create --name nexus_5

# Launch emulator
flutter emulators --launch nexus_5

# Run app on emulator
flutter run
```

---

## Git Setup for Version Control

```bash
# Initialize git repository
git init

# Configure git
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Add all files
git add .

# Initial commit
git commit -m "Initial Flutter project setup"
```

---

## Next Steps

1. ✅ Verify all setup with `flutter doctor`
2. ✅ Connect Android phone
3. ✅ Run the app: `flutter run`
4. ✅ Try Hot Reload: Press `r`
5. ✅ Modify UI and see changes instantly
6. ✅ Go to Phase 1 tasks in README.md

---

## Support Resources

- **Flutter Issues:** https://github.com/flutter/flutter/issues
- **Stack Overflow:** Tag `flutter` on stackoverflow.com
- **Flutter Discord:** https://discord.gg/flutter
- **Flutter Subreddit:** r/Flutter

---

**Setup Complete! You're ready to start learning Flutter! 🚀**