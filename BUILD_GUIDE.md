# EXODUS phone-only cloud APK build

This package is intended for a cloud build from a Git repository using Codemagic.
You can do the setup in your Android phone browser; the actual compilation happens in the cloud.

## Files to upload to the ROOT of a new GitHub repository
1. `codemagic.yaml`
2. `EXODUS_Worship_Team_Flutter_Starter.zip`

Both files are included in this package. Extract this package on your phone first, then upload those two files to the repository root.

## Build steps
1. Sign in to GitHub and create a new private repository named `exodus-worship-team`.
2. Upload the two files above to the repository root and commit them.
3. Open Codemagic in Chrome and connect that GitHub repository.
4. Add the app. Use the workflow defined in `codemagic.yaml`.
5. Start a build for the `exodus-android-apk` workflow.
6. When the build succeeds, open Artifacts and download the `.apk` file to your Android phone.
7. Open the downloaded APK and follow Android's installation prompt. Only install APKs you built and trust.

## Important
- This workflow creates a DEBUG APK for testing, not a signed production release.
- The current app is a prototype. Login is demo-only; it does not send SMS, authenticate users, or protect Admin permissions securely.
- Songs are currently stored only in memory and will not sync between team members or remain after app restart.
- Do not use real passwords or private member information in this prototype.
- A real team release still needs Firebase phone authentication, cloud database, server-enforced Admin permissions, testing, and Android release signing.
- Codemagic build availability and usage limits depend on its current plan.
