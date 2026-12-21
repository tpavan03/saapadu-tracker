# Read macros and next-meal prompts

The Macros card displays eaten amounts against the selected day's goals for protein, carbohydrates, fat and fibre. These values are built from logged servings, so a missing meal or a mismatched serving basis affects the totals before any suggestion is considered.

Today also shows practical next-meal prompts and remaining nutrient gaps. Those prompts are simple application rules based on the current diary; they are not a personalized clinical meal plan or an automatically verified inventory of food available at home.

Start by correcting the diary if the result looks implausible. Review custom-food nutrient units and serving multipliers, then compare the selected date and current target settings. A suggestion can change after a meal is logged because its input totals changed. It does not mean the app changed the historical food's original nutrient values.

## Implementation references

- [lib/screens/today_screen.dart](../../lib/screens/today_screen.dart)
- [lib/app_state.dart](../../lib/app_state.dart)
