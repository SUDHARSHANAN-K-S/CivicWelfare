# Civic Issue Reporter

A modern Flutter application for reporting and tracking civic issues in your community. This app allows citizens to report problems like potholes, broken streetlights, graffiti, and other civic issues.

## Features

- **Modern UI/UX**: Clean and intuitive interface with animations and smooth transitions
- **Report Issues**: Capture photos and report issues with descriptions
- **Location Services**: Automatically capture GPS coordinates of reported issues
- **Interactive Map**: View all reported issues on Google Maps
- **List View**: Alternative view listing all reported issues with details
- **Issue Details**: Detailed view of each issue with map location
- **Cross-platform**: Works on mobile devices and web browsers

## Getting Started

### Prerequisites

- Flutter SDK (latest version)
- Dart SDK (latest version)
- Android Studio / VS Code
- Google Maps API key

### Installation

1. Clone this repository:
   ```
   git clone https://github.com/yourusername/civic_issue_reporter.git
   cd civic_issue_reporter
   ```

2. Set up Google Maps API key:
   - Get a Google Maps API key from the [Google Cloud Console](https://console.cloud.google.com/)
   - Add the API key to the following files:
     - `android/app/src/main/AndroidManifest.xml`
     - `web/index.html` 
     - `lib/utils/app_config.dart`

3. Install dependencies:
   ```
   flutter pub get
   ```

4. Run the app:
   ```
   flutter run
   ```

## Customization

You can customize the app by:
- Modifying the theme colors in `lib/main.dart`
- Updating the API endpoints in `lib/utils/app_config.dart`
- Adding additional fields to the issue report form in `lib/screens/report_screen.dart`

## Backend Integration

This app is designed to work with any REST API backend. To connect to your backend:
1. Update the API endpoints in `lib/utils/app_config.dart`
2. Modify the `ApiService` class in `lib/services/api_service.dart` to match your API structure

## License

This project is licensed under the MIT License - see the LICENSE file for details.
