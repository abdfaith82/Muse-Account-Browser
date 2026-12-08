# Muse Account Browser — متصفح حساب Muse

A dedicated Android browser for one Muse.ai account (abdfaith16).
Full-screen WebView opening https://muse.ai, with persistent login
(cookies flushed on pause, so the account stays signed in across
restarts). Simple toolbar: back, forward, reload, home, and a
read-only URL display. Arabic RTL interface.

v1 uses the phone's direct connection (no proxy). If muse.ai asks
for a 6-digit code, the user enters it in the app from the
abdfaith16 Gmail inbox.

## Build

Push to `main` → GitHub Actions builds the debug APK (signed with
the shared `app/debug.keystore`, the same key as the author's other
apps, so future versions install over v1) → download it from the
run's Artifacts.

- Package: `com.muse.account.browser`
- minSdk 24, compileSdk 35, Kotlin 1.9.22, AGP 8.6.0 (same setup
  as the AI Hub app)
- WebView cache mode is `LOAD_DEFAULT` — never
  `LOAD_CACHE_ELSE_NETWORK`, which serves a stale pre-login shell
  after sign-in.

## Honest limits

- This app runs on the phone: it cannot keep a session alive while
  the phone is off or the app is killed, and it cannot bypass any
  code or verification step muse.ai asks for. The user signs in
  personally and enters any code personally.
