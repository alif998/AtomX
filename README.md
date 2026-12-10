# AtomXAtomX (Repository-এর মূল জায়গা)
├── .github/
│   └── workflows/
│       └── build-apk.yml          <-- (ধাপ ৩-এ তৈরি করবেন)
├── app/
│   ├── build.gradle
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── assets/
│           │   └── atomx_loading.gif      (না থাকলেও চলবে)
│           ├── java/com/atomx/app/
│           │   └── MainActivity.kt
│           └── res/
│               ├── drawable/
│               │   └── atomx_logo.png     (অবশ্যই থাকতে হবে)
│               ├── mipmap-mdpi/ic_launcher.png
│               ├── mipmap-hdpi/ic_launcher.png
│               ├── mipmap-xhdpi/ic_launcher.png
│               ├── mipmap-xxhdpi/ic_launcher.png
│               ├── mipmap-xxxhdpi/ic_launcher.png
│               └── values/
│                   └── strings.xml
├── build.gradle
├── gradle.properties
└── settings.gradle