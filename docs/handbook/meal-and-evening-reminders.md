# Turn on meal and evening log reminders

Reminders are available in the Android app and are all off by default. While none are enabled, Today shows a one-time **Gentle reminders?** card. **Turn on** asks for notification permission and enables the breakfast, lunch and dinner reminders, the evening check and the weekly weigh-in. **Choose** opens the settings, and **Not now** hides the card. Later, use **More → Reminders**.

Each meal reminder is skipped once that meal has an entry for the day. The evening check only fires when the day looks incomplete: fewer than two of breakfast, lunch and dinner logged, or less than 40% of the calorie target. Turn a reminder on to see its time, then tap **Around HH:MM** to change it. Delivery is deliberately inexact to spare the battery, so expect a reminder near the chosen time rather than on the minute.

Reminders are planned a few days ahead and re-planned when the diary changes or the app opens. The settings belong to this phone and are not part of the diary backup. If Android blocks notifications for Saapadu, the app says so; allow them in Android settings.

## Implementation references

- [lib/reminders.dart](../../lib/reminders.dart)
- [lib/reminder_service.dart](../../lib/reminder_service.dart)
- [lib/screens/reminder_settings_screen.dart](../../lib/screens/reminder_settings_screen.dart)
- [lib/screens/today_screen.dart](../../lib/screens/today_screen.dart)
