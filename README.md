# ios-and-swift-complete-development

Companion repo for the **"iOS and Swift – The Complete App Development"** bootcamp. All course projects live together in one repository: each project is a standalone SwiftUI app, grouped by a single root Xcode workspace.

## Structure

```
├── ios-and-swift-complete-development.xcworkspace   # open this in Xcode — shows every project
├── Hello World/                                     # one folder per course project,
│   ├── Hello World.xcodeproj                        #   containing its own .xcodeproj
│   └── Hello World/                                 #   and source folder (auto-synced to target)
└── ...future course projects
```

## Projects

| # | Course section | Project | Folder | Status |
|---|----------------|---------|--------|--------|
| 1 | Intro / Xcode basics | Hello World | [`Hello World/`](Hello%20World/) | ✅ |

<!-- Add a row per new project: | N | Section name | Project name | `Folder/` | 🚧 / ✅ | -->

## Requirements

- Xcode 26+ (project uses Xcode 16+ synchronized folders and iOS 26.5 deployment target)
- iOS 26.5 simulator runtime

See [AGENTS.md](AGENTS.md) for CLI build commands and conventions used by AI coding agents.
