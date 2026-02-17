# Unit Testing

# Test Code Coverage

# Acceptance Testing

# E2E Tests
## Setup - iOS
1. `java -version` \
It needs to be version 17 or higher
2. [Install Maestro](https://docs.maestro.dev/getting-started/installing-maestro)
  * Option A: `curl -fsSL "https://get.maestro.mobile.dev" | bash`
  * Option B:
`brew tap mobile-dev-inc/tap`
`brew install mobile-dev-inc/tap/maestro`
3. Run E2E tests
run: `maestro test .maestro/flows/`
## Setup - Windows
1. `java -version`
It needs to be version 17 or higher
2. [Install Android Studio](https://developer.android.com/studio)
During install, must check Android SDK, Android Virtual Device (AVD), Android Emulator
3. Create an Emulator \
 * Go on Android Studio to More Actions -> Virtual Device Manager
 * Click Create Device
 * Choose Pixel 9
 * Choose Android 16, x86_64
 * Finish and Launch 
 * You can check if ADB sees it by running adb devices in your PowerShell
4. [Install Maestro](https://docs.maestro.dev/getting-started/installing-maestro)
Follow the instructions on the website to download Maestro.


# Usability Testing

