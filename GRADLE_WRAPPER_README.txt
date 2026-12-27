FAZI AI Gradle 8.9 launcher files

Included:
- gradlew: Unix/Linux/macOS launcher
- gradlew.bat: Windows launcher
- gradle/wrapper/gradle-wrapper.properties: Gradle 8.9 configuration

This is a checksum-verifying bootstrap launcher, not the standard Gradle Wrapper JAR.
It downloads the official Gradle 8.9 binary ZIP, verifies its published SHA-256,
extracts it into the user's Gradle cache, and launches Gradle.

Linux/macOS: ./gradlew assembleDebug
Windows:     gradlew.bat assembleDebug
