# AIVON build status

The first CI attempt exposed a missing Android SDK command-line tools setup step. The workflow has been corrected to install the Android SDK tools before building. The next successful run must complete tests, lint, APK assembly and signature verification before the APK is considered ready.
