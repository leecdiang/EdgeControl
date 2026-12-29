# EdgeControl 1.8.6 · build 20

[Release notes](RELEASE_NOTES_1.8.6.md) · [Code review in Chinese](Docs/REVIEW_2026-11-04.md) · [Hardware checklist](Docs/LOCAL_VALIDATION_REQUIRED.md)

The review covered commits `54ad71d` and `5fa9d4d`. The first fixed a HUD mode change that interrupted a gesture. Two more tests caught a gap in trackpad callbacks and a queued touch that survived a quick switch off and on.

## Test results

| Check | Result |
| --- | --- |
| XCTest | All 174 tests passed, including gesture recovery and native HUD rendering. |
| Update feed | All eight Python tests passed. The pinned Sparkle parser accepted the generated feed and rejected the malformed sample. |
| DisplayServices | A simulated loader handled concurrent lookups, missing symbols and retries. The same tests passed under ThreadSanitizer. |
| Release build | Compiled for arm64 and x86_64. The [review](Docs/REVIEW_2026-11-04.md) records the first signing failure and the separate verification of a clean copy. |

On hardware, check pointer recovery after a disconnect, feel the three haptic settings and try the HUD on multiple displays. Measuring power and device latency needs a separate run with the same hardware and input sequence.

## From a CI build to an update

The [release script](Scripts/publish_validated_release.sh) checks the workflow, commit and package hashes. It reads the version and build from the app, checks both architectures and verifies the nested signatures.

Sparkle signs the ZIP with the existing key. The script compares the app’s public key with the installed copy, verifies the archive signature and parses the generated feed. It downloads the draft attachments and checks their hashes before marking the release as latest.

With `--publish-only`, the installed copy stays in place so you can test an update through Sparkle. Verify that the relaunched app reports build 20. The [manual installer](Scripts/install_validated_release.sh) keeps a backup of the previous installation.
