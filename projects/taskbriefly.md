# TaskBriefly

**Independent software product · Desktop to iOS**  
**Technologies:** Python, SQLite, SwiftUI, CloudKit, CKShare, StoreKit 2, WidgetKit

[← Back to portfolio](../README.md) · [Download on the App Store](https://apps.apple.com/il/app/taskbriefly/id6809601991) · [Product presentation](../sites/taskbriefly/index.html)

## The problem

TaskBriefly is designed to bring tasks, subtasks, reminders, deadlines, categories, calendar views, and useful productivity insights together in a single application.

## Project evolution

**Original Windows version:** Before starting my Computer Science degree, I independently designed and implemented the desktop application in Python and SQLite. This involved UI design, database storage, app logic, and learning software architecture through hands-on development.

**iOS evolution:** I later led its transformation into an iPhone/iPad application, combining architecture planning, AI-assisted implementation, code review, QA, and testing.

## High-level architecture

```text
SwiftUI UI
   |
   v
TaskStore (state + orchestration)
   |----> Business logic / deterministic insights
   |----> Local JSON persistence
   |----> CloudKit personal sync / backup
   |----> CKShare collaborative categories
   |----> StoreKit 2, notifications, widgets, Keychain
```

### Engineering highlights

- **Local-first design:** Most daily functionality works without requiring an online server.
- **Clear data ownership:** UI, state, business logic, and Apple platform integrations are separated.
- **Collaboration:** CloudKit shared categories follow a different synchronization flow from personal backup.
- **Data consistency:** Merge rules, deletion markers, and timestamps help reduce conflicts across devices.
- **Monetization:** Paid entitlement is validated using StoreKit 2 instead of relying on a local boolean.
- **Privacy:** On-device insights are primarily deterministic. Optional AI narration requires compatible platform support.
- **Future readiness:** Server migration is designed but not claimed as an active production feature.

## My contribution

I wrote the original Python and SQLite desktop version independently. For the iOS product I led the technical direction, planning, AI-assisted implementation workflow, review, testing, and release preparation.

## Release evidence

TaskBriefly is published for iPhone and iPad. The [public App Store listing](https://apps.apple.com/il/app/taskbriefly/id6809601991) shows the released application and its version history. This is a shipped product, not just a design concept.

## Source-code availability

The product source repository is private. This page describes the engineering work without publishing proprietary code or confidential configuration.
