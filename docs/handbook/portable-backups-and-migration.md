# Move a diary with a portable backup

Open **More → Data & backup → Copy backup** and save the complete JSON somewhere private. Keep the original text intact; copying only the profile section loses meals and other history. A backup is a separate recovery copy, not merely the visible screen.

On the destination installation, use **Restore** with the complete exported text. Keep the source app installed until you have checked the restored profile, meals, weights and other records. Different Android package identities do not share local preferences automatically.

Treat restore as an intentional replacement operation. Export the destination diary first if it already contains records you may want later. The cloud account and device backup paths serve different recovery needs, so a successful Google sign-in does not prove that an unsynced old device diary has been transferred.

## Implementation references

- [lib/screens/more_screen.dart](../../lib/screens/more_screen.dart)
- [lib/app_state.dart](../../lib/app_state.dart)
- [docs/native_android.md](../../docs/native_android.md)
