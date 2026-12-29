name: Compilar APK

on:
  workflow_dispatch:

jobs:
  apk:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - name: Juntar las partes
        run: for f in parte*.zip; do unzip -oq "$f"; done
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: android-actions/setup-android@v3
      - name: Instalar SDK y NDK
        run: sdkmanager "platforms;android-34" "build-tools;34.0.0" "ndk;26.2.11394342"
      - name: Compilar
        run: bash gradlew :app:assembleVer_debugDebug --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: app/build/outputs/apk/**/*.apk
