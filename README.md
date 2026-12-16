# iOS Builder Pro

AI-powered iOS application builder.

## Current starter version

The responsive interface in `index.html` currently provides:

- A mobile-friendly project setup screen with app name and idea fields.
- A live visual mockup of the starter screen.
- Local generation of a multi-file iOS project archive.
- An `.xcodeproj/project.pbxproj` project configuration with Debug and Release build configurations.
- Separate `App.swift`, `ContentView.swift`, and `AppInfo.swift` source files.
- A four-tab SwiftUI starter app: Home, Records, Statistics, and About.
- A working records list with add/delete actions, local persistence between launches, and automatically updated item count.
- ZIP download without a paid AI service, VPS, or external API.

## Important limitations

This version creates a deterministic starter project locally in the browser. It does **not** yet generate arbitrary app features from the description with an AI model, compile an IPA, sign an app, or publish to the App Store. The generated project structure has been checked in code, but it has not yet been opened and built in Xcode on macOS. Building and installing on a physical iPhone requires an appropriate Apple development environment and signing setup.

## Planned development

1. Improve SwiftUI project structure and source generation.
2. Add AI-assisted project generation through a configurable provider.
3. Add and validate a macOS build workflow.
4. Add signing and device-installation guidance, subject to Apple's certificates and account requirements.

Android Builder and AI Builder Pro remain separate projects and are not modified by this repository.

## Next functional milestone: AI-assisted app generation

The next milestone is to interpret the user's app description and generate app-specific SwiftUI screens, data models, navigation, and business logic instead of the current reusable four-tab starter. The generated source must be validated before moving on to a macOS build workflow. Signing and IPA delivery come later and require Apple's development environment and signing setup.
