# Hotel guest check, Android version

Here is a Android project in Kotlin that handles this case. Confirms the guest at the front desk against their ID photo.

Front desk takes a selfie, the match runs against the document photo from check-in.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
