# Understand how imported health data meets your own entries

Health Connect values are stored beside your manual entries rather than over them. On Today, the steps and sleep tiles show your own total when it is above zero and the imported value otherwise; imported figures are labelled, for example **steps · imported**. Editing such a tile notes that your entry wins. Entering 0 for steps or sleep lets the imported value show again.

Imported weights are accepted only within a plausible range, and a weight you entered yourself on a date is never replaced. When the newest weight is imported, it also refreshes the profile's current weight. Imported exercise sessions appear in the activity list with **(Health Connect)** in the name. They cannot be deleted inside Saapadu; change them in Health Connect and the next sync replaces imported sessions in the window it read.

To avoid counting one session twice, imported workouts only count on a day that has no manual workouts; the list marks them as not counted otherwise. Movement credit still uses the largest single movement source rather than adding steps, workouts and watch calories together. All of these remain estimates.

## Implementation references

- [lib/app_state.dart](../../lib/app_state.dart)
- [lib/models.dart](../../lib/models.dart)
- [lib/health_import.dart](../../lib/health_import.dart)
- [lib/screens/today_screen.dart](../../lib/screens/today_screen.dart)
- [lib/screens/workout_screen.dart](../../lib/screens/workout_screen.dart)
