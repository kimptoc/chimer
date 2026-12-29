# Releasing

- **Every push to `main`** replaces `chimer.apk` on the `latest-build` pre-release.
- **Pushing a `v*` tag** creates a release with a signed APK. The version name comes from the tag:

  ```bash
  git tag v0.2.0 && git push origin v0.2.0
  ```

`versionCode` is the number of commits, so it goes up by itself.

Published APKs are shrunk, which shortens class names in crash traces. To read one, download the `r8-mapping` artifact from the same workflow run and pass it to `retrace`. GitHub deletes artifacts after 90 days by default.

## Signing key (one-time setup)

Every published APK must be signed with the same key, or Android refuses to install it over the previous version. Create the key on your own computer, outside the repository:

```bash
keytool -genkeypair -keystore chimer-release.p12 -storetype PKCS12 \
  -alias chimer -keyalg RSA -keysize 4096 -validity 10000 -dname "CN=Chimer"
```

keytool asks you to choose a password. Then add two secrets under
[Settings > Secrets and variables > Actions](https://github.com/kimptoc/chimer/settings/secrets/actions):

| Secret | Value |
| --- | --- |
| `SIGNING_KEYSTORE_BASE64` | The output of `base64 < chimer-release.p12` |
| `SIGNING_KEYSTORE_PASSWORD` | The password you chose |

Back up `chimer-release.p12` and its password somewhere safe. GitHub won't show a secret again, and without the key existing installs can't be updated.

Until the secrets are set, pushes to `main` still pass but publish nothing, and `v*` tags fail.
