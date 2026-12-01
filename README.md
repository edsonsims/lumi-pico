# Lumi for PICO

Pick up the French word for the mug beside you, listen to *la tasse*, and say it back. Lumi places vocabulary on six objects in a virtual study room. Its pronunciation exercise displays the pitch contours of a reference recording and the learner's voice.

This repository contains the PICO edition of Lumi, originally built for Meta Quest. The PICO port has its own Android application ID, OpenXR rig, input handling and Unity scene. The competition track is **Best Unity Track Submission**, with **Best XR App Port** as the additional category.

## Install the APK

Download [Lumi-PICO.apk](https://github.com/edsonsims/lumi-pico/releases/download/v1.0.0-pico.1/Lumi-PICO.apk) from the competition release. The package is `com.wordastudios.lumi.pico`, version 1.0 (build 1), targeting Android API 35 with a minimum of API 32. It contains ARM64 and x86-64 native code. To install on a running official PICO emulator using PICO CLI:

```sh
pico-cli device list
pico-cli app install ./Lumi-PICO.apk -r
pico-cli app launch com.wordastudios.lumi.pico --activity com.unity3d.player.UnityPlayerGameActivity
```

Choose the PICO emulator when working with multiple devices. Grant microphone access in the app to try speaking. PICO documents emulator installation, device selection, troubleshooting and recording in its [emulator guide](https://developer.picoxr.com/document/pico-cli/emulator-guide/).

## Try a lesson

1. Select **English** when Lumi asks which language you speak. Choose **Français** as the language to learn. French and Brazilian Portuguese have bundled reference recordings.
2. Follow Lumi's introduction and look for the mug on the left side of the desk. Its French label is **la tasse**. The book in the middle is **le livre**.
3. Aim at a word with a tracked hand and pinch, or point a controller and press its trigger. Select the word to hear the reference recording. Follow the microphone cue and say it aloud. You can also hold the selection while speaking.
4. Look at the reference and learner pitch contours. Try the word again with a different pitch pattern and compare. The offline comparison measures vocal contours. It cannot verify the identity of a spoken word.

The room uses authored objects and works without a camera feed. The competition APK has no backend credentials. French and Brazilian Portuguese include 90 and 99 reference clips respectively. Other language packs include vocabulary, with limited offline voice coverage. Features that rely on remote speech or image services require a separately configured backend.

## Build from source

Download and extract [Lumi-PICO-Source.zip](https://github.com/edsonsims/lumi-pico/raw/refs/heads/main/Lumi-PICO-Source.zip). The archive contains the Unity project, including its source code, assets, package lockfile and project settings.

Use Unity **6000.0.85f2** with Android Build Support, Android SDK & NDK Tools and OpenJDK installed. The package manifest and lockfile pin the Unity dependencies. Open the `Unity` directory in Unity Hub. In the editor, choose **Lumi PICO → Build Android APK**. The output is `Builds/Lumi-PICO.apk` beside the Unity project. The included study scene is `Assets/_Project/Scenes/LumiPico.unity`.

For a command-line build, close any editor instance that has this checkout open. On macOS, from this repository's root:

```sh
"/Applications/Unity/Hub/Editor/6000.0.85f2/Unity.app/Contents/MacOS/Unity" \
  -batchmode -nographics -quit -buildTarget Android \
  -projectPath "$PWD/Unity" -executeMethod Lumi.Pico.Editor.LumiPicoBuild.Build \
  -logFile "$PWD/lumi-pico-build.log"
```

## Technology and attribution

The app uses Unity, C#, OpenXR, Unity XR Hands, and Android. The PICO edition reuses the original Lumi lesson content and on-device pitch analysis. OpenAI Codex (GPT-6) assisted with the port, including adapting tracking and selection, creating the virtual study room, and setting up the separate Android build.

The [license](LICENSE) covers Lumi's original work. Unity packages and third-party assets retain their respective terms. Font notices ship alongside their assets in `Unity/Assets/TextMesh Pro/Fonts` and `Unity/Assets/_Project/Resources/Fonts`.
