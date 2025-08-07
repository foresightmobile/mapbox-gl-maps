# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Flutter plugin for integrating Mapbox Maps on Android, iOS, and web platforms. It's a community-driven project that provides a subset of the Mapbox GL Native SDK functionality through Flutter.

## Development Commands

### Formatting and Code Generation
```bash
# Format all code (Java, Dart, Swift)
make format

# Install formatting tools
make install_formatting

# Generate code from templates
make codegen
```

### Running the Example App
```bash
# From the example directory
flutter run --dart-define ACCESS_TOKEN=sk.xxxxxxxxxxxxxxxxxxxxx

# For iOS builds
flutter build ios --dart-define ACCESS_TOKEN=sk.xxxxxxxxxxxxxxxxxxxxx
```

### Testing
The project doesn't appear to have automated tests configured. Check for any test commands in the example app or individual packages.

## Architecture Overview

### Core Structure
- **Main Package (`/`)**: Core Flutter plugin with Dart API
- **Platform Interface (`mapbox_gl_platform_interface/`)**: Platform-agnostic interface definitions
- **Web Implementation (`mapbox_gl_web/`)**: Web-specific implementation using mapbox-gl-js
- **Android Implementation (`android/`)**: Android native code using Mapbox GL Native
- **iOS Implementation (`ios/`)**: iOS native code using Mapbox GL Native
- **Example App (`example/`)**: Comprehensive example showcasing all features

### Key Components

**Main Dart Library (`lib/`):**
- `mapbox_gl.dart`: Main export file with all public APIs
- `controller.dart`: MapboxMapController - primary interface for map interactions
- `mapbox_map.dart`: MapboxMap widget and configuration options
- `annotation_manager.dart`: Manages symbols, lines, circles, and fills
- `layer_properties.dart` & `layer_expressions.dart`: Generated style properties
- `offline_region.dart`: Offline map functionality

**Platform Implementations:**
- Android: `MapboxMapsPlugin.java` - main plugin entry point
- iOS: `SwiftMapboxGlFlutterPlugin.swift` - main plugin entry point
- Web: Platform interface implementation using mapbox-gl-js

**Code Generation:**
- `scripts/`: Contains code generation tools for layer properties
- Uses Mustache templates to generate consistent API across platforms
- Input style definitions from Mapbox GL specification

### Key Patterns

**Annotation System:**
- Four annotation types: Symbol, Line, Circle, Fill
- Managed through dedicated managers (SymbolManager, LineManager, etc.)
- Configurable rendering order via `annotationOrder` parameter

**Layer System:**
- Supports all major Mapbox layer types (Symbol, Line, Fill, Circle, etc.)
- Unified `addLayer()` method with type-specific implementations
- Properties are code-generated from Mapbox style specification

**Platform Bridge:**
- Uses Flutter's platform channels for native communication
- Platform-specific implementations handle Mapbox SDK integration
- Web implementation uses mapbox-gl-js directly

## Important Setup Requirements

### Mapbox Access Tokens
- **Secret Token**: Required for SDK downloads (Downloads: Read scope)
  - Android: Configure in `~/.gradle/gradle.properties` or environment
  - iOS: Configure in `~/.netrc` file
- **Public Token**: Required for map tiles and styles at runtime
  - Pass via `--dart-define ACCESS_TOKEN=your_token` or widget parameter

### Build Configuration
- Android: Requires Mapbox SDK registry token for gradle builds
- iOS: Requires proper Bundle ID and team configuration in Xcode
- Web: Requires mapbox-gl-js and CSS includes in index.html

## Development Notes

- Annotation management should only happen after `onStyleLoadedCallback`
- The plugin supports both Flutter's new and legacy plugin APIs
- Code generation is used extensively for layer properties and conversions
- Platform-specific implementations handle Mapbox SDK lifecycle
- Web implementation has different constraints than mobile platforms

## Release Process

1. Update changelogs for all three packages
2. Release `mapbox_gl_platform_interface` first
3. Update and release `mapbox_gl_web` with new platform interface version
4. Update and release main `mapbox_gl` package with both dependencies
5. Tag release with changelog contents