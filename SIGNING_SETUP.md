# Ghost Launcher — Persistent APK Signing

The release workflow is configured to use one persistent signing identity for future APK builds.

Add these GitHub Actions repository secrets:

- GHOST_KEYSTORE_B64
- GHOST_KEYSTORE_PASSWORD
- GHOST_KEY_PASSWORD
- GHOST_KEY_ALIAS

The signing certificate SHA-256 fingerprint is:

A9:94:EE:2A:49:F6:60:34:A9:CD:A9:76:05:77:CD:80:A0:2E:DF:07:FB:C0:C1:4E:36:E3:AC:25:0C:89:13:F7

Never commit the .jks file or its passwords to the repository.

Once these secrets are configured, every release APK uses the same signing identity, so future versions with the same applicationId can update previous versions signed with this key.

If an older APK was already installed with a different signing key, Android cannot replace it with this key; that old installation must be removed once. After this persistent key is in use, keep it unchanged for all future releases.