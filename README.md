# QueueLess — Flutter Android UI Demo

**Tagline:** Skip the Wait. Own Your Time.

QueueLess is a frontend-only academic SIP project demonstrating a digital queue and token-management experience. It uses local sample data and in-memory state; it does not connect to a backend, Firebase, or external APIs.

## Features
- Splash and 3-page onboarding
- Simulated login and guest access
- Home dashboard with search and service categories
- Service provider details and counter selection
- Token confirmation and session token generation
- Live-style queue tracking with manual demo advancement
- Active/previous tokens and history filters
- Editable local profile, notification info, help and about panels

## Requirements
- Flutter stable (Dart 3.4+)
- Android Studio with an Android SDK and emulator/device

## Run
1. Extract the ZIP.
2. Open a terminal in the `queueless_flutter` folder.
3. Run:
   ```bash
   flutter pub get
   flutter analyze
   flutter run
   ```
4. Select an Android emulator or connected Android device.

## Project structure
- `lib/main.dart`: app entry point
- `lib/theme/`: shared colors and Material theme
- `lib/models/`: service, token, and user models
- `lib/data/`: local sample service data
- `lib/widgets/`: reusable buttons, section titles, status pills, logo
- `lib/screens/app_flow.dart`: screen flow, navigation, and local demo interactions

## Viva preparation: Flutter concepts used
- `StatelessWidget` and `StatefulWidget`
- `setState()` for local state updates
- `MaterialApp`, `ThemeData`, and `ColorScheme`
- Layout widgets: `Column`, `Row`, `Stack`, `ListView`, `SafeArea`
- Navigation with `Navigator.push`, `pushReplacement`, and `popUntil`
- Forms and input with `TextField` and `TextEditingController`
- Reusable custom widgets and model classes
- `ListView`, `ListTile`, `Card`, `NavigationBar`, `SegmentedButton`
- `Timer` for splash-screen transition
- Local mock data and simulated workflows

## Important demo note
Queue positions, estimated wait times, notifications, and token records are simulated. They are not live queue data. State is held in memory and resets when the app restarts.
