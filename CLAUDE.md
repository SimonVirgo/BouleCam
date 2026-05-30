# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

BouleCam is an iOS app built with Swift and SwiftUI. The JetBrains Rider IDE is used alongside Xcode.

## Build & Test Commands

Once the Xcode project is set up, standard commands will be:

```bash
# Build (replace scheme/destination as appropriate)
xcodebuild -scheme BouleCam -destination 'platform=iOS Simulator,name=iPhone 16' build

# Run tests
xcodebuild test -scheme BouleCam -destination 'platform=iOS Simulator,name=iPhone 16'

# Run a single test class
xcodebuild test -scheme BouleCam -destination 'platform=iOS Simulator,name=iPhone 16' -only-testing:BouleCamTests/MyTestClass

# Run a single test method
xcodebuild test -scheme BouleCam -destination 'platform=iOS Simulator,name=iPhone 16' -only-testing:BouleCamTests/MyTestClass/testMethodName
```

Use `xcrun simctl list devices` to see available simulators.

## iOS / SwiftUI Patterns

- Target iOS 18+ unless stated otherwise.
- Use `@Observable` (Observation framework) rather than `ObservableObject`/`@Published`.
- Prefer async/await and structured concurrency over completion handlers.
- Use SwiftData for persistence unless a simpler approach fits.
