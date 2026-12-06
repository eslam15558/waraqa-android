# Waraqa signing key

Release APKs for this app are signed with one persistent keystore. The keystore is not stored in this repository; it lives as a repository Actions secret and as a private vault copy.

- Alias: `waraqa`
- Keystore type: PKCS12, RSA 4096
- Certificate valid until: 2056-11-28
- Certificate SHA-256 fingerprint:

```
E0:6C:1E:A9:45:20:84:1E:02:66:54:9A:97:1C:29:89:3F:09:D8:95:92:50:08:AB:0E:AA:98:BD:93:E2:EF:C8
```

To check a build:

```
apksigner verify --print-certs app-canary-release.apk
```

Compare the printed SHA-256 with the fingerprint above. A build signed with a different key cannot be installed as an update over this app; it would have to be uninstalled first, which erases local data.
