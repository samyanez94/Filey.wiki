# Development

Run commands from the repository root. The app uses the hosted backend by default;
[running the backend locally](Backend#run-the-backend-locally) is optional.

## Run the app

1. Use Xcode with an SDK and Simulator supporting the project's **iOS 27** target.
2. Copy `Configuration/LocalConfiguration.example.plist` to
   `Filey/LocalConfiguration.plist`.
3. Replace `FileyAPIKey` with the backend's shared `FILEY_API_KEY`.
4. Open `Filey.xcodeproj`, choose the `Filey` scheme and an iPhone Simulator, and run.

The copied plist is Git-ignored but bundled into local builds. Never put Supabase
server credentials in it. A missing or empty key shows **Missing API Key**; an
incorrect key fails when loading the folder. See [Backend](Backend#shared-api-key)
for key configuration.

For a local backend, change `AppConfiguration.baseURL` in `Filey/AppConfiguration.swift`
to `http://127.0.0.1:56321/functions/v1/api/v1` for the Simulator. The optional Deno
fallback uses port `56325`. A physical device needs a reachable Mac network address
instead of `127.0.0.1`, including the origin used in signed Storage URLs.

## Tests and formatting

In Xcode, select an iPhone Simulator and use **Product › Test** (`⌘U`). Swift Testing
covers API requests and errors, folder state, pagination, mutation retries, preview
cleanup, PDF staging, and photo conversion. These tests use fake services and mocked
HTTP responses; they do not modify the hosted demo.

```sh
xcrun swift-format format --configuration .swift-format --in-place --recursive Filey FileyTests
xcrun swift-format lint --configuration .swift-format --strict --recursive Filey FileyTests
git diff --check
```

The app target currently uses Swift 5 language mode, default main-actor isolation,
and approachable concurrency. The test target uses Swift 6 language mode. Explicit
actor annotations keep the test and service boundaries clear.

## Quick manual check

- Browse root and nested folders; return to a loaded folder and refresh explicitly.
- Scroll through enough content to trigger pagination, including a failed-page retry.
- Create a folder at root and inside another folder; check a failed creation and retry.
- Import a PDF and a photo. Verify the new files appear and a failed upload can retry.
- Preview both file types; use Quick Look's system share/export actions.
- Delete a disposable file. Check cancellation at confirmation, progress, and failure
  behavior. Refresh to confirm that a successful deletion stays removed.
- Check dark mode, large text, and VoiceOver. Try an unavailable backend and an invalid key.

All app installations share the same content. Use disposable files for manual tests.
Backend tests and deployment commands live on [Backend](Backend).
