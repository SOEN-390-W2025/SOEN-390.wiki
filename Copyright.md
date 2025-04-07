# External Libraries and Resources

The following external libraries and resources were used in the creation of this mobile application:

- **Google Maps API:**  
  * An outdoor mapping solution utilized for map rendering, polygon creation, routing, and other geospatial features. Capabilities include route planning and geospatial data visualization.

- **Provider:**  
  * A state management library paired with Flutter’s `InteractiveViewer` widget to render indoor maps of campus buildings, alongside the `flutter_svg` package for exporting floor plans as SVG files.

- **Concordia Resources:**  
  * External data provided by Concordia, including floor plans exported as SVG files and shuttle bus schedules, essential for accurate campus navigation and transportation scheduling.

- **Flutter Inspector:**  
  * While Android development can occur on any operating system, iOS requires macOS. With two team members having macOS access, testing and deploying the iOS version is feasible without delays. Flutter Inspector enhances productivity for those without direct iOS development access by allowing them to test UI functionality.

- **device_calendar:**  
  * A module that provides native bindings for Calendar APIs on both Android and iOS in a single Dart package. This avoids the need to obtain and retain Google authentication tokens, allowing users to utilize their pre-configured calendar service (e.g., iCloud Calendar, Google Calendar, or Microsoft Outlook).

- **Geolocator:**  
  * A module that provides native bindings for Location Services APIs on Android and iOS in one Dart package, enabling the app to obtain the user’s position in geodesic coordinates.

- **Flutter_http:**  
  * A composable, multi-platform, Future-based API for HTTP requests.

- **dart_openai:**  
  * An open-source client package that facilitates the integration of OpenAI's AI models into Dart/Flutter applications. The ‘tools’ field (introduced after v4.1.3) is specifically used for function calling to create plans for the Smart Planner feature.

- **Shared_preferences:**  
  * Used for persistently storing small amounts of data on disk, such as user settings. It interfaces with `NSUserDefaults` on iOS and `SharedPreferences` on Android.

- **Calendar_view:**  
  * A UI calendar widget supporting visual scheduling, used under the terms of Simform Solutions’ license.
