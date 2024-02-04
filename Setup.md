Add the following permissions for Android and iOS:

`AndroidManifest.xml`

    <uses-permission android:name="android.permission.USE_BIOMETRIC" />

`Info.plist`

    <key>NSFaceIDUsageDescription</key>
    <string>Need your face to unlock! </string>

No runtime permission requests are needed