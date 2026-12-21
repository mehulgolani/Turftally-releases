# TurfTally releases

Android APKs of TurfTally, the box cricket scorer. Download the newest APK from the `apk` folder.

The app updates itself from here: the group owner releases a version in the app, and everyone else gets "Update ready" in Settings → App update.

Source code is kept in a private repository.

## How a release is published
A branch named `publish/<version>` with an `upload/` folder (version, sha256, notes.md, APK parts) starts the
Publish robot (`.github/workflows/publish.yml`). It checks the APK is signed with TurfTally's key, creates the
release, copies the APK to `apk/`, updates `latest.json`, and deletes the branch.
