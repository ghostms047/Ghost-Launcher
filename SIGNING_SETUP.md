# Ghost Launcher — Persistent APK Signing

The release workflow uses one persistent Android signing identity for future APK builds.

GitHub Actions repository secrets used by `.github/workflows/release-apk.yml`:

- `GHOST_KEYSTORE_B64`
- `GHOST_KEYSTORE_PASSWORD`
- `GHOST_KEY_PASSWORD`
- `GHOST_KEY_ALIAS`

Release key alias: `ghostms.047@gmail.com`

Certificate SHA-256 fingerprint:

`4D:C2:CA:D8:C0:36:73:28:4B:26:07:E0:58:A0:86:E6:13:B7:CD:25:5D:54:29:53:F8:9F:9E:97:99:4B:95:4A`

The certificate identity is `CN=ghostms.047@gmail.com, OU=Ghost Launcher, O=Ghost, L=Qom, C=IR`.

The private keystore is not committed to the repository. The workflow reconstructs it from the encrypted GitHub Actions secret at build time.

Keep the signing secrets unchanged for all future releases. An Android update requires the same `applicationId` and the same signing certificate as the installed previous version.
