# Signing and notarization

[EdgeControl 1.8.6](https://github.com/leecdiang/EdgeControl/releases/tag/v1.8.6) uses an ad hoc signature. Apple hasn’t notarized this build. Sparkle verifies the ZIP used for updates with a separate Ed25519 signature.

## What the scripts do

| Script | Output |
| --- | --- |
| [build_release.sh](../Scripts/build_release.sh) `build` | With no `DEVELOPMENT_TEAM`, the script builds for Apple Silicon and Intel, signs the nested components and app ad hoc, then verifies the bundle. |
| [build_release.sh](../Scripts/build_release.sh) `archive` | Creates `build/EdgeControl.xcarchive` for export through Xcode. |
| [package_dmg.sh](../Scripts/package_dmg.sh) | Copies the supplied app into a disk image. `CODESIGN_IDENTITY` signs the image. `NOTARY_PROFILE` submits it to Apple and staples the ticket. |

## Preparing a Developer ID build

1. Install a Developer ID Application certificate in the signing Mac’s keychain. Archive the app with your development team selected. The Release configuration enables Hardened Runtime.
2. Export a Developer ID build from Xcode. The bundle includes Sparkle helpers, frameworks and XPC services. Check the [distribution signing instructions](https://developer.apple.com/documentation/xcode/creating-distribution-signed-code-for-the-mac) before packaging.
3. Save a [notarytool profile](https://developer.apple.com/documentation/technotes/tn3147-migrating-to-the-latest-notarization-tool#Save-credentials-in-the-keychain) in the keychain. Enter the app-specific password at the prompt.

```sh
xcrun notarytool store-credentials "EdgeControl-Notary" \
  --apple-id "you@example.com" --team-id "TEAMID"
```

## Packaging the exported app

Run from the repository root. Replace the app path and signing identity with the ones from your export. Use a separate filename for the signed image.

```sh
APP="/path/to/export/EdgeControl.app"
DMG="$PWD/build/EdgeControl-DeveloperID.dmg"
IDENTITY="Developer ID Application: Your Name (TEAMID)"

codesign --verify --deep --strict --verbose=2 "$APP"
CODESIGN_IDENTITY="$IDENTITY" NOTARY_PROFILE="EdgeControl-Notary" \
  ./Scripts/package_dmg.sh "$APP" "$DMG"
xcrun stapler validate "$DMG"
spctl --assess --type open --context context:primary-signature -vv "$DMG"
```

Check the [notarization result and log](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution). For an installation test, use a second Mac and check the copy in Applications.

```sh
spctl --assess --type execute -vv /Applications/EdgeControl.app
codesign --verify --deep --strict --verbose=2 /Applications/EdgeControl.app
```

Test trackpad input and built-in brightness on the target macOS version. EdgeControl loads MultitouchSupport and DisplayServices at runtime. The ad hoc 1.1.0 build passed a drag-to-Applications test on the original test Mac. Record new results in the [hardware checklist](LOCAL_VALIDATION_REQUIRED.md).
