Add the following permissions for Android and iOS:

AndroidManifest.xml

    <!-- Step 1: Add the following permission to the app  -->
    <uses-permission android:name="android.permission.USE_BIOMETRIC" />

    <!-- Step 2: This permission is depreciated in Android P  -->
    <uses-permission android:name="android.permission.USE_FINGERPRINT" />

Info.plist

    <key>NSFaceIDUsageDescription</key>
    <string>Need your face to unlock! </string>