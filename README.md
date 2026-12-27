# Gym Notepad v2.1

A small, local-first PWA. No dependencies, backend, accounts, or external calls. Enter your own exercise names, one weight per group of three sets, and reps for each set. The last saved session drives the 3 × 10 progression suggestion (all three sets must reach at least ten reps). Your chosen next weight is always manual.

## New in v2.1: motivation

- Starting a workout day reveals a randomly selected motivational line from 18 original, unattributed lines. It remains visible during that workout and stays the same when reopening the app.
- After saving your sets, a small gold trophy card celebrates a new highest weight used across three sets with positive reps, a new total-rep record at the same weight, or the first time you achieve at least 10 reps in all three sets at that weight. Records are compared against the exercise's entire shared history, not just its most recent session or workout day. Your first weight entry establishes a baseline unless you also reach the 3 × 10 target.
- The card appears inline, only after the relevant save; no notification, modal, sounds, streaks, or repeated trophies for matching a record.
- All motivation is offline. The active workout can contain an optional motivational line; an existing active workout without one is supported. Achievement calculations use the original exercise logs, without any new achievement storage or changes to exercise records.

## Workout days (introduced in v2)

- **All exercises** remains the complete notebook.
- Use **New day** to name a workout day and select existing exercises. You can add the same exercise to any number of days: its weight, draft, reps and history are shared.
- Tap a day to filter the list. Edit its name or membership anytime, or open the Workout days section of an exercise to change its memberships. Adding an exercise while viewing a day also adds it to that day (including if you type the name of an existing exercise).
- Tap **Start workout**, save your sets normally, then tap **Finish workout**. A workout in progress resumes when you reopen the app. One workout can be active at a time. The count reflects member exercises with sets saved since starting the workout; you may finish a partial workout after confirming. Canceling a workout keeps all saved sets without adding a workout history entry.
- **Workout history** shows dated completed workouts, with a snapshot of the day name and members at finish time and which exercises were logged. Renaming or deleting a day won't change old workout history. Removing an exercise from a day never deletes the exercise itself. Deleting an exercise itself removes it from all current workout days.
- Workout days, history and in-progress workouts are included in local JSON backups.

## Upgrade from v1 or v2 (existing installation)

1. Open your existing installed app and export a backup under Backup & data. Keep that file somewhere safe.
2. Replace the files in your existing GitHub Pages repository with these files (same folder; no new repository or URL). Commit them and wait for the deployment.
3. Reopen the app while online. If you still see an older version, fully close and reopen it after the new deployment has propagated. Version 2.1 is displayed at the bottom. Do not remove or reinstall the app or clear browser storage.
4. Verify your exercises and logs are still there before your next workout.

The storage key remains `gym-notepad-v1`, and the backup schema remains `version: 1`. New optional top-level fields (`workoutDays`, `workoutHistory`, `activeWorkout`) are supplemental; the original exercise schema and IDs are unchanged. The app accepts v1, v2.0 and v2.1 backups, and initializes absent workout fields in memory without rewriting existing data on startup. The v1 application can still read the exercise portion of the new backup, but it does not provide workout-day features. Restore replaces the entire notebook (it does not merge). The service worker cache has its own version, bumped to v2.1 to refresh the offline app shell; this does not clear localStorage.

## Run locally

From this directory: `python3 -m http.server 8000`, then open `http://localhost:8000` in a desktop browser. Localhost permits service workers. A local-network HTTP address on iPhone is not equivalent to localhost and will not support reliable PWA offline installation.

## Install on iPhone (new users)

Upload all files in this directory to any static HTTPS host (e.g. a GitHub Pages site or S3 behind CloudFront). Open the URL in Safari, use Share > Add to Home Screen, and launch from the icon. Allow the app to load online at least once; service worker caches the files for offline use. Do not change the hosting origin/path unnecessarily. Export backups from the installed app itself: Safari and the installed app may have separate storage. Clearing site data or removing the app can lose your log.

The included index.html also works as a basic standalone desktop HTML file where browser localStorage permits it, but file:// is not supported for PWA installation.

## Verification

The updated JavaScript was syntax-checked. Automated JavaScript tests with a simulated DOM verified existing v1 logs/drafts and other fields survive, membership in overlapping days, shared exercise progression, active workout resume, partial completion, history after renaming/deleting days, cancel, adding/removing memberships, export, and restore of both backup formats. The v2.1 tests also verified actual weight and rep records, first-time 3 × 10 celebrations, no repeat trophies for equal records, no trophy for a record attempt with a zero-rep set, stable workout motivation, and compatibility with previously started v2.0 sessions. A real browser and physical iPhone were not available for this verification.
