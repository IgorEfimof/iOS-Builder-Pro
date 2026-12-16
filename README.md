# iOS Builder Pro

AI-powered iOS application builder.

## Current starter version

The first responsive web interface is in `index.html`. It includes:

- Mobile-friendly project setup screen.
- App name and idea fields with a live visual mockup.
- Generation of a downloadable SwiftUI starter source file (`ContentView.swift`).
- No paid AI service, VPS, or external API required for this first step.

## Important

This starter generates a basic SwiftUI source file locally in the browser. It does **not** yet generate a complete app from an AI model, compile an IPA, sign an app, or publish to the App Store.

## Planned development

1. Stabilize the project workspace and SwiftUI source generation.
2. Add AI-assisted project generation through a configurable provider.
3. Add a macOS build workflow and validate the resulting Xcode project.
4. Add signing and device-installation guidance, subject to Apple's certificates and account requirements.

The Android Builder and AI Builder Pro are separate projects and are not modified by this repository.
