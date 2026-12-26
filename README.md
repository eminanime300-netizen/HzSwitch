# HzSwitch
name: APK
on: workflow_dispatch
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - run: unzip HzSwitch.zip && cd HzSwitch && gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: HzSwitch-apk
          path: HzSwitch/app/build/outputs/apk/debug/app-debug.apk
