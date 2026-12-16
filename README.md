# iOS Builder Pro

AI-powered iOS application builder.

## Current starter version

The responsive interface in `index.html` currently provides:

- A mobile-friendly project setup screen.
- App name and idea fields with a live visual mockup.
- Local generation of a basic SwiftUI app source file.
- Download of the generated source and a README as one ZIP archive.
- No paid AI service, VPS, or external API required for this starter stage.

## Important limitations

This version creates a source-code starter locally in the browser. It does **not** yet generate a complete app with an AI model, create a full Xcode project, compile an IPA, sign an app, or publish to the App Store. Building and installing on a physical iPhone requires an appropriate Apple development environment and signing setup.

## Planned development

1. Improve SwiftUI project structure and source generation.
2. Add AI-assisted project generation through a configurable provider.
3. Add and validate a macOS build workflow.
4. Add signing and device-installation guidance, subject to Apple's certificates and account requirements.

Android Builder and AI Builder Pro remain separate projects and are not modified by this repository.
