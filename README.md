# XECTRY — Attribution & Architecture Summary

- **App Name:** XECTRY
- **Sponsor:** Rear Admiral JE Ake (Rtd)
- **Inspired by:** DIGITAL PSYCHOLOGY 2027

## Architecture Notes
- Offline-first Android application (API 24–36, target 36) using Jetpack Compose and Room persistence (`OfflineAppDatabase`).
- 5-step `BIOMETRIC_STRONG` thumbprint gate with `rememberBiometricEnrollmentLauncher` and cross-version Settings fallbacks.
- Keystore-backed AES-GCM priority commitment sealing (`KeystorePriorityGate`) bound to the 1–12 `CallBehaviour` ranking, with audit logging and background re-lock.
- 9-second, 4-language `CallAnnouncerEngine` with `AudioFocusHelper` supporting both API 26+ (`AudioFocusRequest`) and API 24–25 legacy focus.
- Inline source-file workflow preferred for tablet development due to ZIP archive extraction issues.
