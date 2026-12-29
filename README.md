<p align="center">
  <img src="assets/icon-512.png" width="112" height="112" alt="EdgeControl">
</p>

<h1 align="center">EdgeControl</h1>

<p align="center">Slide along the left edge of your trackpad for volume or the right edge for brightness.</p>

<p align="center">
  <a href="https://github.com/leecdiang/EdgeControl/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/leecdiang/EdgeControl?style=flat-square&amp;label=release&amp;color=2674d9"></a>
  <a href="https://github.com/leecdiang/EdgeControl/releases"><img alt="Package downloads" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fleecdiang%2FEdgeControl%2Fdownload-stats%2Fdownloads.json&amp;style=flat-square&amp;label=downloads"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/leecdiang/EdgeControl/releases/latest">Download for macOS</a></strong> ·
  <a href="Docs/Release-history.md">Release history</a> ·
  <a href="README_zh.md">简体中文</a>
</p>

## Install

Download the DMG above, open it and drag EdgeControl into Applications. You can also install it with [Homebrew](https://github.com/leecdiang/homebrew-edgecontrol).

```sh
brew install --cask leecdiang/edgecontrol/edgecontrol
```

EdgeControl requires macOS 13 or later. The app uses an ad hoc signature and hasn’t been notarized by Apple. For a manual install, compare the DMG’s SHA-256 with the [cask](https://github.com/leecdiang/homebrew-edgecontrol/blob/main/Casks/edgecontrol.rb).

## Try it

1. Rest one finger on the palm rest just to the left of the trackpad.
2. Slide onto the trackpad and immediately turn upward along the edge to raise the volume. Slide down to lower it.
3. Lift your finger and try the right edge for brightness.

The adjustment starts at the current value, wherever you enter. Starting inside the trackpad leaves the pointer free to move normally. If a second finger touches the pad, lift both fingers to start again.

## Make it yours

Open **Settings** from the menu bar. Each edge can control volume, adjust brightness or stay off.

| In Settings | What you can change |
| --- | --- |
| Gestures | Swap the two edges, change the speed or limit the starting area to the lower half. |
| Gestures → Touch protection | Choose how long to wait after typing and how close to the edge a swipe must start. |
| Feedback | Set haptic strength and pick a capsule, a notch indicator or no HUD. Preview the colors without changing the volume. |
| General | Launch at login, check for updates or enable experimental DDC brightness for an external display. |

<details>
<summary>Using a Magic Trackpad or an external display</summary>

In **Gestures → Trackpad**, choose **External Magic Trackpad**. Click **Rescan** after connecting or disconnecting it. EdgeControl selects the first matching device.

**General → DDC brightness** is off by default. EdgeControl uses it when there’s no controllable built-in display. Both external input and DDC are experimental. The reference setup is an Apple Silicon MacBook Air with a built-in Force Touch trackpad on macOS 26.5. Intel and other macOS versions still need hardware testing.

</details>

<details>
<summary>How touch protection works</summary>

| Protection | Pause after typing | Left edge | Right edge |
| --- | ---: | ---: | ---: |
| Strong | 600 ms | 0.6% | 1.2% |
| Standard | 350 ms | 0.8% | 1.5% |
| Light | 200 ms | 1.0% | 1.9% |

Widths are percentages of the trackpad. Typing blocks new gestures and leaves an active adjustment alone. Speed controls how much a swipe changes the value. The three multipliers are Precise (0.50×), Standard (0.70×) and Fast (0.95×).

[Gesture measurements](Docs/GestureTuning.md) · [Haptic feedback](Docs/HapticValidation.md)

</details>

## Privacy and updates

Gestures work offline. EdgeControl keeps touch data in memory and asks macOS only how long it’s been since the last keystroke. It never reads what you type or sends analytics. Sparkle checks GitHub for updates by default. You can turn that off in **General**.

EdgeControl uses private macOS interfaces. If a required interface is missing, the affected feature becomes unavailable. See [privacy and permissions](Docs/SECURITY_AND_PRIVACY.md).

## Build from source

With Xcode 26.x, run these commands from the repository root. The gesture tests use simulated touch input.

```sh
./Scripts/build_release.sh test
./Scripts/build_release.sh build
./Scripts/package_dmg.sh "$PWD/build/DerivedData/Build/Products/Release/EdgeControl.app"
```

[Architecture](Docs/ARCHITECTURE.md) · [Build checks](VALIDATION_1.8.6.md) · [Signing and notarization](Docs/NOTARIZATION.md) · [Report a bug](https://github.com/leecdiang/EdgeControl/issues)

## License

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

EdgeControl was developed independently and is not affiliated with Apple Inc.
