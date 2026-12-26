name: APK Olustur

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Depoyu Cek
        uses: actions/checkout@v5

      - name: Zip Dosyasini Ac
        run: |
          unzip -o "TutSikiBirik_APK_Projesi (1).zip" -d proje
          find proje -name "gradlew" -exec chmod +x {} \;

      - name: Java Kur
        uses: actions/setup-java@v5
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: APK Derle
        run: |
          PROJE_DIZINI=$(find proje -name "build.gradle" -o -name "build.gradle.kts" | xargs dirname | sort | head -n 1)
          echo "Proje dizini: $PROJE_DIZINI"
          cd "$PROJE_DIZINI"
          echo "sdk.dir=$ANDROID_HOME" > local.properties
          yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses || true
          if [ -f "./gradlew" ]; then
            ./gradlew assembleDebug
          else
            gradle assembleDebug
          fi

      - name: APK Dosyasini Yukle
        uses: actions/upload-artifact@v5
        with:
          name: TutSikiBirikim-APK
          path: "**/build/outputs/apk/debug/*.apk"
