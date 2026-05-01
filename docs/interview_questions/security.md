# Mobile Security

`flutter_secure_storage`, encryption at rest, SSL pinning, code obfuscation, root/jailbreak detection, JWT structure and refresh-token flows. Topics asked at every senior mobile interview.

---

## Basic

**1. What is `flutter_secure_storage` and how does it differ from `SharedPreferences`?**

> `SharedPreferences` stores key/value pairs in plain XML/Plist files on the device. Anyone with file system access (rooted device, leaked backup) can read them. `flutter_secure_storage` stores values encrypted by the OS keychain — Keychain on iOS, Keystore + EncryptedSharedPreferences on Android. The keys are tied to the OS-level keystore, which is hardware-backed on most modern devices. Use it for tokens, credentials, biometric secrets — never for plain user preferences.

---

**2. Where should you store a JWT in a Flutter app?**

> In `flutter_secure_storage` (Keychain/Keystore). Not in `SharedPreferences`, not in a file, not in memory only (you'll lose it on app restart). For especially sensitive operations, you can additionally require biometric unlock to read the value back via `local_auth` + `flutter_secure_storage` options.

---

**3. What is SSL Pinning and what attack does it prevent?**

> SSL Pinning means the app is hard-coded to trust *only* a specific TLS certificate (or its public key / certificate authority) for a given host. It prevents Man-in-the-Middle (MITM) attacks where an attacker installs a custom root CA on the device (a corporate proxy, a malicious WiFi, a tool like mitmproxy) and the OS trusts it by default. Implementations: `dio` + `dio_certificate_pinning`, `http` + `ssl_pinning_plugin`. Pin the public key, not the certificate, so renewals don't break the app.

---

**4. What is code obfuscation in Flutter and how do you enable it?**

> Obfuscation renames symbols (class names, methods, strings) in the compiled binary so reverse-engineering the APK/IPA is harder. Enable with `flutter build apk --obfuscate --split-debug-info=./symbols`. The `--split-debug-info` flag writes the symbol map to disk so you can later de-obfuscate stack traces from crash reports. Without that flag, you can't read your own production crashes. Obfuscation is not encryption — a determined attacker can still reverse, but the friction is higher.

---

**5. What is root/jailbreak detection and why do apps do it?**

> A rooted Android or jailbroken iOS device gives the user (and any malware) full access to the app's sandbox — files, memory, network. Banking, payment, and high-value apps refuse to run on rooted devices because secure-storage guarantees and SSL pinning can both be bypassed. Packages: `root_check`, `flutter_jailbreak_detection`. None of them are bulletproof — they detect well-known signatures, but a custom rooting framework can hide. Treat them as defense-in-depth, not a hard wall.

---

## Intermediate

**6. What is the structure of a JWT?**

> Three Base64-URL-encoded parts joined with dots: `header.payload.signature`.
> - **Header** — the algorithm and token type (`{"alg":"RS256","typ":"JWT"}`).
> - **Payload** — claims like `sub`, `exp`, `iat`, `iss`, plus app-specific fields (user id, scopes).
> - **Signature** — the header+payload signed with the issuer's key. Anyone can read header/payload by base64-decoding; only the issuer can produce a valid signature, and the receiver verifies it with the public key.
> The payload is *not* encrypted — never put a password or secret in it.

---

**7. How do you check JWT expiration on the client?**

> Decode the payload, read the `exp` claim (Unix seconds), compare to `DateTime.now().millisecondsSinceEpoch / 1000`. The `jwt_decoder` package wraps this:
> ```dart
> if (JwtDecoder.isExpired(token)) { /* refresh */ }
> ```
> Important caveat: client-side checks are a UX optimization, not a security control. The server is the only authority that decides whether a token is still valid. The client should still handle a 401 from the server gracefully even if its local check said the token was fresh.

---

**8. Walk through a clean refresh-token flow.**

> 1. **Storage** — both access and refresh tokens live in `flutter_secure_storage`, accessed only through a `TokenStorage` class.
> 2. **AuthRepository** — exposes `signIn`, `signOut`, `refresh`. Encapsulates everything the rest of the app needs.
> 3. **Dio interceptor** — `onRequest` attaches the access token. `onError` catches `401`, calls `AuthRepository.refresh()`, stores the new tokens, and retries the original request *once*.
> 4. **Concurrency** — a single shared `Future` is cached on the interceptor while a refresh is in flight. Concurrent requests await it instead of triggering parallel refreshes.
> 5. **Failure path** — if `refresh` returns `401`, clear `TokenStorage`, emit a logged-out state, and let the router send the user to login.

---

**9. How would you encrypt a SQLite database in Flutter?**

> Use a SQLite library that supports SQLCipher — for example `sqflite_sqlcipher` or `drift` with the `sqlcipher_flutter_libs` dependency. The database is opened with a passphrase and every page is encrypted with AES-256 on disk. Store the passphrase itself in `flutter_secure_storage`. For lightweight key/value local storage, `Hive` accepts an `encryptionCipher: HiveAesCipher(key)` parameter so the boxes are encrypted with a key you also keep in secure storage.

---

## Advanced

**10. SSL pinning broke after the backend renewed its certificate. What did you do wrong?**

> You pinned the *certificate* instead of the *public key*. Certificates expire and are renewed often. Public keys are usually stable for years (the same key is reused across renewals). Pin the SHA-256 of the SubjectPublicKeyInfo (SPKI), not the leaf certificate. As a defense, pin two keys (current + backup) so you can rotate without a forced app update. Keep a kill-switch (a remote config flag) to disable pinning if you need to ship a hotfix faster than the app review cycle.

---

**11. The user reports their session "randomly logs them out". Where do you start?**

> Likely candidates, in order:
> - The refresh-token call is being triggered by *parallel* 401s and the server invalidates the old refresh token on rotation, so the second refresh fails. Add concurrency control (single in-flight refresh).
> - The clock is wrong on the device and the server's `exp` check fails. Use server time (`Date` header) for any client-side `exp` math, or just trust the server's 401.
> - The refresh token is stored in `SharedPreferences` and got cleared by an OS cleanup. Move to `flutter_secure_storage`.
> - The interceptor doesn't retry the original request after a successful refresh, so the user sees a "session expired" toast and is bounced to login even though the refresh worked.

---

**12. How do you protect against reverse-engineering of an API key embedded in the app?**

> You don't, fully. Anything shipped in the binary is recoverable. Mitigations:
> - Obfuscate the build (`--obfuscate`).
> - Move the secret server-side: the app authenticates the user, gets a short-lived token from your backend, the backend talks to the third-party API with the real key.
> - For keys that *must* be on the client (Stripe publishable, Firebase API key), accept that they are public and rely on backend-side authorization to enforce what each key can do.
> - Use Play Integrity / App Attest to verify the request is coming from a legitimate, unmodified install before issuing tokens.

---

**13. What's the difference between encryption at rest and encryption in transit, and what does each protect against?**

> **In transit** — TLS encrypts the request between client and server. Protects against network sniffing and MITM. SSL pinning hardens it further by refusing forged certificates.
> **At rest** — encryption applied to data stored on disk. Protects against an attacker reading the device's file system (rooted device, stolen backup, unauthorized OS access).
> They're orthogonal. A request can be safely transmitted over TLS and then written to a plain SharedPreferences file, where it's exposed at rest. A token in `flutter_secure_storage` is safe at rest but if you send it over `http://` it's exposed in transit. You need both.
