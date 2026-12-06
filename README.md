# Taxilane demo: three agents, one mobile app

A small Kotlin Multiplatform app for Android and iOS for running several AI coding agents on the same project at once, with and without [Taxilane](https://github.com/CiroFeliu/Taxilane).

## The problem it shows

Agents check a mobile change by installing the app on a device and looking at it. With one emulator and one simulator running, as on most laptops, three agents in three worktrees install the same app on the same devices: each install replaces the previous one, and an agent can end up looking at another agent's code without any error. If they start more devices on their own, nothing bounds how many, and when they finish, emulators, simulators and Gradle daemons stay behind eating memory.

With Taxilane, the repository declares once what each worktree needs in `.taxilane.json`:

```json
{
  "link": ["/local.properties"],
  "providers": {
    "gradle": { "daemonMaxHeap": "3g", "kotlinDaemonMaxHeap": "2g", "idleTimeoutMinutes": 30 },
    "emulator": { "avd": "Medium_Phone_API_35" },
    "ios-simulator": { "device": "iPhone 17", "runtime": "iOS 26.5" },
    "xcode": { "compilationCache": true }
  }
}
```

Every worktree then links the main checkout's `local.properties`, gets its own emulator (`ANDROID_SERIAL`) and its own simulator (`IOS_SIMULATOR_UDID`) within what the machine can hold, waits in line when there's no room for another, builds with bounded Gradle and Kotlin daemons, and shares Xcode's compilation cache with the other worktrees. Removing the worktree stops what it started.

## Requirements

- macOS with Xcode and an iOS simulator runtime, and the Android SDK with an emulator image, as Android Studio installs them. The AVD, device and runtime above are preferences: Taxilane uses them when the machine has them.
- [Taxilane](https://github.com/CiroFeliu/Taxilane#installation) with the `taxilane` command.
- [AXe](https://github.com/cameroncooke/AXe), which agents use to tap and type on the iOS simulator: `brew install cameroncooke/axe/axe`.
- A JDK to start Gradle, such as the one bundled with Android Studio; Gradle downloads the JDK 21 it builds with.
- An agent such as [Claude Code](https://claude.com/claude-code).

## Running it

```bash
git clone https://github.com/CiroFeliu/taxilane-demo-mobile.git
cd taxilane-demo-mobile
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties
```

Add the folder as a project in the Taxilane app, or with `taxilane project add`. Claude Code only runs the hooks in the repository's `.claude/settings.json` once you trust the folder: run `claude` there once, accept the trust dialog and exit. Those hooks make `claude --worktree` create its worktrees through Taxilane, so start one session per task, each in its own terminal:

```bash
claude --worktree search "Do the task in tasks/search.md"
claude --worktree favorites "Do the task in tasks/favorites.md"
claude --worktree detail "Do the task in tasks/detail.md"
```

Each session starts its own emulator and simulator with `taxilane emulator start` and `taxilane simulator start`; `taxilane pool status` shows who holds each device and who is waiting, and the Taxilane app shows the same next to each agent. `taxilane gradle` lists the Gradle daemons with their memory. When a task is merged, `taxilane remove <task>` removes its worktree and stops its emulator, simulator and idle Gradle daemons.

To throw the demo's worktrees away without merging them, remove each one with its branch:

```bash
taxilane remove search --force --force-delete-branch
taxilane remove favorites --force --force-delete-branch
taxilane remove detail --force --force-delete-branch
```

Without Claude Code, create the worktrees with `taxilane new <task>`, start the devices with `taxilane emulator start` and `taxilane simulator start`, and load the variables with `eval "$(taxilane env)"` before following the steps in [AGENTS.md](./AGENTS.md).

## Without Taxilane

The `without-taxilane` branch has no `.taxilane.json` and no Taxilane hooks, and its `AGENTS.md` uses whichever device is running: `claude --worktree` creates plain Git worktrees, starting from that branch and with a copy of `local.properties`. Start one emulator and one simulator, switch to the branch and run the same three sessions to see the agents step on each other:

```bash
git switch without-taxilane
claude --worktree search "Do the task in tasks/search.md"
claude --worktree favorites "Do the task in tasks/favorites.md"
claude --worktree detail "Do the task in tasks/detail.md"
```

They leave their worktrees in `.claude/worktrees/`; once the sessions have ended, remove each one with `git worktree remove --force .claude/worktrees/<task>`, stop the Gradle daemons with `./gradlew --stop`, and switch back with `git switch develop` before running the Taxilane demo again.

If you installed Taxilane's hooks for every repository (`taxilane hooks install`), the worktrees are still created through Taxilane, but without `.taxilane.json` they get no devices of their own, so the agents collide just the same.

## The app

A list of 20 books, in memory, shared between Android and iOS with Compose Multiplatform:

| Folder | What it has |
|---|---|
| `shared/` | The app's code and UI (`commonMain`) and its tests (`commonTest`) |
| `androidApp/` | The Android app hosting it |
| `iosApp/` | The Xcode project hosting it |

The tasks in `tasks/` add search, favorites and a detail screen.

## License

[MIT](./LICENSE)
