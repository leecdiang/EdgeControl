<p align="center">
  <img src="assets/icon-512.png" width="112" height="112" alt="EdgeControl">
</p>

<h1 align="center">EdgeControl</h1>

<p align="center">在 Mac 触控板边缘上下滑动，左边调音量，右边调亮度。</p>

<p align="center">
  <a href="https://github.com/leecdiang/EdgeControl/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/leecdiang/EdgeControl?style=flat-square&amp;label=%E7%89%88%E6%9C%AC&amp;color=2674d9"></a>
  <a href="https://github.com/leecdiang/EdgeControl/releases"><img alt="安装包下载量" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fleecdiang%2FEdgeControl%2Fdownload-stats%2Fdownloads.json&amp;style=flat-square&amp;label=%E4%B8%8B%E8%BD%BD"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/leecdiang/EdgeControl/releases/latest">下载 macOS 版</a></strong> ·
  <a href="Docs/Release-history.md">历史版本</a> ·
  <a href="README.md">English</a>
</p>

## 安装

点击上方的「下载 macOS 版」，选择 DMG。打开后，把 EdgeControl 拖进「应用程序」。也可以用 [Homebrew](https://github.com/leecdiang/homebrew-edgecontrol) 安装。

```sh
brew install --cask leecdiang/edgecontrol/edgecontrol
```

需要 macOS 13 或更高版本。应用使用临时签名，尚未通过 Apple 公证。手动安装时，可对照 [Homebrew 配方](https://github.com/leecdiang/homebrew-edgecontrol/blob/main/Casks/edgecontrol.rb)核对 DMG 的 SHA-256。

## 试一下

1. 把一根手指放在触控板左侧的金属掌托上。
2. 从掌托滑进触控板，随即沿左边缘向上滑，音量就会变大。向下滑则调小音量。
3. 抬手，换到右边缘试试调亮度。

无论从多高的位置滑进来，音量或亮度都从当前值开始变化。手指先落在触控板内部，再滑到边缘，只会移动指针。如果另一根手指也碰到了触控板，抬起所有手指再试一次。

## 按自己的习惯设置

点菜单栏里的 EdgeControl 图标，打开 **Settings**。左右两边都可以单独设成音量、亮度或关闭。

| 设置位置 | 可以做什么 |
| --- | --- |
| Gestures | 交换左右两边的功能，调整滑动时的灵敏度，或只允许从下半段滑入。 |
| Gestures → Touch protection | 设置打字后的等待时间和边缘感应区宽度。 |
| Feedback | 调整振动强度，将提示放在屏幕底部或刘海旁，也可以关闭提示。预览配色时不会改变音量。 |
| General | 设置登录时启动、检查更新，或开启实验性的外接显示器亮度调节。 |

<details>
<summary>外接触控板和显示器</summary>

在 **Gestures → Trackpad** 中选择 **External Magic Trackpad**。插拔或重新连接后，点 **Rescan**。如果有多块符合条件的触控板，应用会选第一块。

**General → DDC brightness** 默认关闭。开启后，只有在找不到可调节的内置屏幕时，应用才会尝试通过 DDC 调节外接显示器。

这两项功能仍在试验中。手势实测用的是运行 macOS 26.5 的 Apple Silicon MacBook Air 和内置 Force Touch 触控板。Intel Mac 和其他系统版本还没有经过实机验证。

</details>

<details>
<summary>打字时容易误触，怎么调？</summary>

把 **Touch protection** 调到 Strong，打字后的等待时间会变长，手指也要更贴近边缘才能触发。表中的宽度按触控板总宽度计算。

| 误触保护 | 打字后等待 | 左侧宽度 | 右侧宽度 |
| --- | ---: | ---: | ---: |
| Strong | 600 ms | 0.6% | 1.2% |
| Standard | 350 ms | 0.8% | 1.5% |
| Light | 200 ms | 1.0% | 1.9% |

打字不会中断已经开始的调节。**Speed** 决定同样滑动距离下的调节幅度，可选 Precise（0.50×）、Standard（0.70×）或 Fast（0.95×）。

[手势实测与参数](Docs/GestureTuning.md) · [触觉反馈](Docs/HapticValidation.md)

</details>

## 隐私与更新

手势调节可以离线使用。触控数据只在内存里处理。为减少打字时的误触，EdgeControl 只向 macOS 查询距上次按键过了多久，不读取输入内容，也不收集使用统计。Sparkle 默认会连接 GitHub 检查更新，可以在 **General** 中关闭。

部分功能依赖 macOS 的私有接口。系统缺少某个接口时，对应功能会停用。详见[隐私与权限](Docs/SECURITY_AND_PRIVACY.md)。

## 从源码构建

用 Xcode 26.x 在仓库根目录执行以下命令。手势测试使用模拟触点，无需连接触控板。

```sh
./Scripts/build_release.sh test
./Scripts/build_release.sh build
./Scripts/package_dmg.sh "$PWD/build/DerivedData/Build/Products/Release/EdgeControl.app"
```

[架构](Docs/ARCHITECTURE.md) · [验证记录](VALIDATION_1.8.6.md) · [签名与公证](Docs/NOTARIZATION.md) · [反馈问题](https://github.com/leecdiang/EdgeControl/issues)

## 许可

[MIT + NO CLAUDE（MITNC-1.0）](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)

EdgeControl 由作者独立开发，与 Apple Inc. 无关。
