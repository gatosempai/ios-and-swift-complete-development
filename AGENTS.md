# AGENTS.md

Course playground for the "iOS and Swift – The Complete App Development" bootcamp. All course projects share one git repo; each project is a standalone SwiftUI app target.

## Repo layout

- The repo root **is** the git repo, pushed to `gatosempai/ios-and-swift-complete-development` (public). Run all git commands at the root.
- Root workspace `ios-and-swift-complete-development.xcworkspace` groups every course project. When adding a new project, register its `.xcodeproj` in `contents.xcworkspacedata`.
- Each course project is a subfolder (e.g. `Hello World/`) containing `<Name>.xcodeproj` + a same-named source folder. Projects do **not** have their own git repos.
- Update the projects table in `README.md` when adding a lesson.

## Building

- Bare `xcodebuild` fails here ("requires Xcode... command line tools instance"): the system developer directory points at Command Line Tools. Prefix Xcode commands with `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer` (do not change global `xcode-select`), e.g.:

  ```sh
  DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild build \
    -workspace "ios-and-swift-complete-development.xcworkspace" \
    -scheme "<Project Name>" \
    -destination 'platform=iOS Simulator,name=iPhone 17'
  ```

  Verified for `Hello World`. Build a single project instead with `-project "<Folder>/<Name>.xcodeproj"`.

- Project and folder names contain spaces — always quote paths.
- Deployment target is iOS 26.5; only the iOS 26.5 simulator runtime is installed. `TARGETED_DEVICE_FAMILY` includes vision, but the visionOS runtime is *not* installed — visionOS destinations fail.

## Adding a new lesson project

1. Create the project in Xcode (added to the root workspace) or generate it so the subfolder name matches the project name.
2. Projects use Xcode 16+ **synchronized folders** (`PBXFileSystemSynchronizedRootGroup`): files added to the source folder are auto-included in the target. Do **not** hand-edit `project.pbxproj` to register files; just create them inside `<Project>/<Project>/`.
3. Register the `.xcodeproj` in the root workspace's `contents.xcworkspacedata`, add a row to the README table, and verify with the build command above.
4. Scheme name equals the target/project name; schemes are autocreated (no shared scheme files).

## Gotchas

- There are no `Info.plist` files on disk — they are generated (`GENERATE_INFOPLIST_FILE = YES`). Add permission strings / URL schemes as `INFOPLIST_KEY_*` settings in each project's `project.pbxproj`.
- Bundle identifiers follow `dev.ouizp.<Project-Name>`.
- Targets build in Swift 5 language mode with default `@MainActor` isolation (`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`) — don't assume strict Swift 6 concurrency diagnostics will fire.
- No test targets, no CI, no linters configured. Verification = compile (command above) or run in a simulator.
