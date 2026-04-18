The pre-compiled APK is in the repo above. 

You will need to enable unknown sources to install this app. 

You only need the instructions below if you are editing or recompiling the apk yourself.






# Counter

A dead-simple addiction / sobriety timer for Android. Supports multiple counters.

- Home screen lists all your counters with a live ticker.
- Tap **+ New counter** to add one. Name it anything ("No alcohol", "No weed", "No doomscrolling").
- Tap a counter to see the big detail view, reset it, or delete it.
- Each counter independently fires notifications at milestones: 1d, 3d, 1w, 2w, 3w, 1m, 2m, 3m, 6m, 9m, 1y, 18m, 2y, 3y, 5y, 10y.
- **No internet permission requested.** No ads. No analytics. No accounts. No cloud.
- Data is a small JSON string in SharedPreferences — local to the device.

## How to open it in Android Studio Panda 3 (2025.3.3 Patch 1)

This folder contains the full source, but **not the Gradle wrapper** (Android Studio generates that on first sync). Two easy paths:

1. **Option A — import this folder directly**
   - In Android Studio: *File → Open…* → select the `SobrietyCounter` folder.
   - Let the IDE generate the Gradle wrapper when prompted, or *File → Sync Project with Gradle Files* and accept suggestions.
   - Pick JDK 17 if it asks (Panda 3 ships JBR 21, which is fine).

2. **Option B — paste into a new project**
   - *File → New → New Project → Empty Activity*. Set package to `com.simple.sobrietycounter`, language Kotlin, min SDK 26.
   - Replace the generated `app/src/main/java/com/simple/sobrietycounter/*.kt`, `AndroidManifest.xml`, and `res/` files with the ones here.
   - Replace `app/build.gradle.kts`, `build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml` with the ones here.
   - Reopen and sync.

Then hit **Run** on your phone (USB debugging on) or an emulator.

## Files that matter

| File | Role |
|---|---|
| `Counter.kt` | Data class: `id`, `name`, `startMillis`. ID is a UUID so schedules and notifications are scoped per counter. |
| `CounterStore.kt` | JSON-in-SharedPreferences store. `load()`, `save()`, `upsert()`, `delete()`, `get(id)`. |
| `Milestones.kt` | The milestone list. Edit `ALL` to add/remove milestones. |
| `MilestoneWorker.kt` | One `OneTimeWorkRequest` per (counter, milestone). Unique work name is `milestone_<counterId>_<label>`. Worker re-reads the counter before posting; a reset or delete cancels leftover schedules. |
| `NotificationHelper.kt` | Channel setup and `postMilestone(context, id, counterName, label)`. |
| `MainActivity.kt` | Compose UI: list screen, detail screen, add-counter dialog. State is hoisted in `AppRoot`; navigation is state-based (no Navigation-Compose dependency). |

## How it behaves

- **Add counter** → requests `POST_NOTIFICATIONS` (Android 13+), saves the counter with `startMillis = now`, enqueues one WorkManager job per milestone in the future.
- **Reset counter** → updates `startMillis = now`, cancels prior milestone jobs, enqueues fresh ones.
- **Delete counter** → removes from storage and cancels all of its milestone jobs.
- **Notification fires** → worker re-reads the counter; if the counter was deleted or reset since it was scheduled, the notification is skipped silently.

## Customizing milestones

Edit `Milestones.kt`. Each entry is `Milestone("label", days(n))`. Rebuilds happen on every add/reset, so just change the list and run.

## Privacy note

The manifest deliberately does **not** declare `android.permission.INTERNET`. The app cannot phone home. Verify after building:

```
./gradlew :app:assembleDebug
aapt dump permissions app/build/outputs/apk/debug/app-debug.apk
```

You should see only `POST_NOTIFICATIONS` and `RECEIVE_BOOT_COMPLETED`.

## Why WorkManager instead of AlarmManager?

For delays measured in days to months, WorkManager is the recommended path: it survives reboots by default, cooperates with Doze, and doesn't need exact-alarm permissions. Milestones may fire a few minutes late under Doze — for this use case that's fine. Swap in `AlarmManager.setExactAndAllowWhileIdle` (plus manifest permissions + Android 14 permission prompt) if you ever want minute-exact firing.
