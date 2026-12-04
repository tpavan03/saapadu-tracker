# Understand movement credit without double counting

Activity can appear as steps, logged workouts or a watch's active-calorie total. Those sources can describe overlapping movement. Saapadu compares the estimates instead of simply adding all three together, then uses a conservative fraction as diary credit when daily movement credit is enabled.

The profile's fixed-activity mode and daily-credit mode have different calculation paths. Review the profile setting if a workout appears in the activity log but does not increase the food budget. A recorded workout and a credited calorie allowance are separate concepts.

Keep watch entries to active calories rather than a whole-day total that includes resting energy. The activity screen labels its estimate accordingly. These calculations help explain the application's budget; they are not a direct measurement of energy use and should not be interpreted as permission to chase a device number.

## Implementation references

- [lib/app_state.dart](../../lib/app_state.dart)
- [lib/screens/workout_screen.dart](../../lib/screens/workout_screen.dart)
