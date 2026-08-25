# AGENTS.md

Course playground for the "iOS and Swift – The Complete App Development" bootcamp: one small SwiftUI app target used to follow lessons and experiment. Expect throwaway lesson code, not production architecture.

## Building

- Bare `xcodebuild` fails here ("requires Xcode... command line tools instance"): the system developer directory points at Command Line Tools. Prefix Xcode commands with `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer` (do not change global `xcode-select`), e.g.:

  ```sh
  DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild build \
    -project "iOS and Swift the Complete App Development.xcodeproj" \
    -scheme "iOS and Swift the Complete App Development" \
    -destination 'platform=iOS Simulator,name=iPhone 17'
  ```

  This exact command was verified to succeed.

- Project and directory names contain spaces — always quote them.
- It's a plain `.xcodeproj` (no workspace, no `Package.swift`); the scheme name equals the project name.
- Deployment target is iOS 26.5 and only the iOS 26.5 simulator runtime is installed. `TARGETED_DEVICE_FAMILY` includes vision, but the visionOS runtime is *not* installed — builds/destinations for visionOS fail.
- `SWIFT_VERSION = 5.0` (Swift 5 language mode): Swift 6 strict-concurrency errors will not surface even though the toolchain is newer.

## Layout and quirks

- Entry point: `iOS_and_Swift_the_Complete_App_DevelopmentApp.swift` (`@main`); `ContentView.swift` is the UI root.
- There is no `Info.plist` file on disk — it is generated (`GENERATE_INFOPLIST_FILE = YES`). Add permission strings / URL schemes as `INFOPLIST_KEY_*` settings in `project.pbxproj`, not by creating a plist file.
- No test target, no CI, no linters configured. Verification = compile (command above) or run in a simulator.
- Not a git repository.
