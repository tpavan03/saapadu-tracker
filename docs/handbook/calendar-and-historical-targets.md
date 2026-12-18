# Read diary dates and historical target snapshots

The date selector determines which food, workout and wellness entries are displayed. Before editing a past meal, check the selected calendar day rather than assuming every screen has returned to today. A correct food on the wrong day can distort both daily totals.

Historical targets are snapshots. Later profile or weight changes refresh the current plan without retroactively changing what every older diary day showed. This makes it possible to interpret earlier records using the target that applied at the time.

A historical day's target and today's recommendation can therefore differ without indicating corruption. When investigating a difference, compare the selected date, saved wellness snapshot and current profile separately. Avoid deleting a day merely because its numbers do not equal today's recalculated estimate. Export a backup before performing broad recovery changes.

## Implementation references

- [lib/app_state.dart](../../lib/app_state.dart)
- [lib/screens/today_screen.dart](../../lib/screens/today_screen.dart)
