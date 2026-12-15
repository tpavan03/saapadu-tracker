# Connect cloud history without losing an offline draft

A device diary and an existing signed-in diary can both contain valuable records. When first linking the device to an account with cloud history, Saapadu restores the cloud version and keeps the offline draft separately instead of deciding that the newest device timestamp should replace everything.

Use **Copy saved offline diary** in More to retrieve that retained draft. Keep both exports before manually combining or replacing histories. Copying the draft retrieves it; it is not an automatic record-by-record merge.

A failed ownership lookup must not upload the draft over an account whose history has not been read. Continue to protect the device copy while retrying the connection. On account changes, the previous owner's diary must not become the next account's upload. These boundaries are part of sync correctness, not just the visual sign-in screen.

## Implementation references

- [lib/app_state.dart](../../lib/app_state.dart)
- [lib/screens/more_screen.dart](../../lib/screens/more_screen.dart)
- [test/account_restore_test.dart](../../test/account_restore_test.dart)
