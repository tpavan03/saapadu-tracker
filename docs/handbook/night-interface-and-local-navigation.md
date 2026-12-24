# Navigate the night interface and verify layout changes

The main destinations are Today, Diary, Activity, Fasting, Progress and More. The phone uses bottom navigation; a wider layout uses a side rail. The home shell keeps the destinations in an indexed stack so changing tabs preserves their mounted screen state.

When checking a UI change, visit every destination rather than judging only the first screen. Repeat at narrow phone widths and with larger system text. Labels, form actions and the bottom navigation must remain usable without relying on colour alone.

The shared theme defines the night surfaces, foreground colours and typography. Prefer those semantic colours to hard-coded replacements in individual cards. Use the existing theme and profile widget checks when changing shared components. A visually clean desktop screenshot does not establish that a phone keyboard or enlarged text will fit.

## Implementation references

- [lib/screens/home_shell.dart](../../lib/screens/home_shell.dart)
- [lib/theme.dart](../../lib/theme.dart)
- [test/native_theme_test.dart](../../test/native_theme_test.dart)
