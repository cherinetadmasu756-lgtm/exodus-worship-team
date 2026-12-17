# EXODUS Worship Team — Flutter starter

This is a cross-platform Flutter starter for Android and iPhone with:
- Red / white / black theme
- Amharic + English labels
- Login screen UI
- Home dashboard
- Song list with demo Admin-only add/edit/delete controls

## Run
1. Install Flutter SDK and Android Studio / Xcode.
2. Extract this folder.
3. Run `flutter pub get`
4. Run `flutter run`

## Important prototype limitations
- Login is demo-only. It does NOT verify phone numbers or send SMS.
- The demo currently opens as Admin after any non-empty phone and password.
- Role checks are only UI demo logic. They are NOT secure authorization.
- Songs are stored in memory and disappear when the app restarts.
- No cloud database, real member registration, push notifications, or store publishing is configured.

## Before real release
Connect Firebase Authentication (phone/SMS), Cloud Firestore, and Firebase Security Rules.
Create Admin accounts through a trusted server-side process; never trust a role supplied by the app client.
Test on Android and iOS, then publish through Google Play and Apple App Store.
