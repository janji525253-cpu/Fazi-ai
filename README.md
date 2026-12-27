# FAZI AI — Android development starter (v0.2)

Target device: Vivo V40e (model V2403), Android-based OriginOS.

## Included in this development build
- Urdu (ur-PK) speech capture while the app is open.
- Urdu text-to-speech response.
- Local training-notes field saved on the device.
- Accessibility service scaffold that does nothing while the screen is locked.
- Central `SecurityPolicy` with a non-overridable financial-app deny check.
- No banking, JazzCash, Easypaisa, payment, PIN, password, or OTP features.

## Important security limits
- This is source code, not an installable APK.
- The service currently performs NO taps, swipes, typing, or app automation.
- Financial package IDs can differ by country/app release. Name-term checks are an extra precaution, not a mathematical guarantee.
- Android Accessibility cannot guarantee that a third-party app can never be opened manually. This policy means FAZI AI must not automate apps it identifies as financial.
- Do not grant Accessibility permission until you have reviewed the code and understand the permission.
- Cloud AI is not connected. Add a secure backend with server-side API credentials; never embed API keys in the APK.
- Training notes are local guidance only in this starter. They do not change the security policy.

## Build
1. Open this folder in Android Studio.
2. Install Android SDK 35 if prompted.
3. Sync Gradle.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).

## Next engineering milestones
1. Secure cloud backend and AI request/response handling.
2. User-approved allowlist of non-financial apps.
3. Task planner with step-by-step confirmation and audit log.
4. Limited accessibility actions for allowlisted apps only.
5. Regression tests proving the financial deny policy cannot be overridden by training.
