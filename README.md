name: Build Android APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Скачивание исходного кода
        uses: actions/checkout@v4

      - name: Установка Java и Android SDK/NDK
        uses: android-actions/setup-android@v3

      - name: Установка Qt для Android
        uses: jurplel/install-qt-action@v4
        with:
          version: '6.5.3'
          target: 'android'
          arch: 'android_arm64_v8a'

      - name: Попытка сборки проекта (CMake)
        run: |
          mkdir build
          cd build
          qt-cmake .. -DANDROID_ABI=arm64-v8a
          cmake --build .
          
