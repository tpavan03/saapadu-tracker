# Connect Health Connect for read-only imports

On Android, open **More** and find the **Health Connect** card. It appears only when the device supports Health Connect. If the provider app is missing or needs an update, the card offers **Install Health Connect**; otherwise choose **Connect Health Connect** and review the permission screen. Saapadu asks only for read access to steps, active energy, exercise sessions, sleep, weight and body composition readings. You may allow just some of them; the app syncs whatever was granted.

A sync runs straight after access is granted, again when the app is opened or resumed, and whenever you press **Sync now**. Each sync reads the last 14 days, but never days before this diary first opened version 2.1, so older history keeps its original numbers. An automatic sync waits until the cloud diary has finished reconciling. The card shows the last sync time.

Saapadu never writes to Health Connect. **Stop syncing** ends future reads; values that were already imported stay in the diary. If a read fails, the card reports that the diary is unchanged, and you can try again later. Manage per-type permissions in the Health Connect settings rather than in Saapadu.

## Implementation references

- [lib/screens/more_screen.dart](../../lib/screens/more_screen.dart)
- [lib/app_state.dart](../../lib/app_state.dart)
- [lib/health_connect.dart](../../lib/health_connect.dart)
- [lib/platform/health_connect_android.dart](../../lib/platform/health_connect_android.dart)
