# Use the fasting timer and preserve its history

Open **Fasting** or the fasting shortcut in More. Choose a supported window before starting. Once a timer is active, end that window before selecting a different plan. The custom control uses the supported range rather than accepting an arbitrary duration.

Ending early is still a recorded event. Use **End & save** when you want the active window finished and retained in history. Leaving and reopening the screen is different from ending the timer; the start timestamp belongs to the saved fasting state.

Logging food remains possible. If a food contains calories, the picker offers an explicit choice about ending the fasting window instead of silently discarding the food entry. Read the app's consent and suitability prompts before starting. The timer is a diary tool and does not establish that a fasting routine is appropriate for a particular person.

## Implementation references

- [lib/screens/fasting_screen.dart](../../lib/screens/fasting_screen.dart)
- [lib/screens/food_search_screen.dart](../../lib/screens/food_search_screen.dart)
- [lib/app_state.dart](../../lib/app_state.dart)
