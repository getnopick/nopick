# Changelog

所有正式公证版本的更新记录都会同步在此处。

## v0.1.1 (2026-12-16)

- **应用内与输入法菜单反馈入口**：
  - 输入法菜单新增「问题反馈…」，零联网跨进程唤起并定位至 `NoPick.app` 反馈卡片，严格保持 `NoPickInput.app` 物理零联网与零外链。
  - `NoPick.app` 新增「问题反馈与支持」卡片，支持直达 GitHub Issue 模板、邮件分流及一键复制隐私安全环境信息（仅含版本号、macOS、架构与功能状态，绝不含用户输入、路径或激活码）。
- **官方 Homebrew Tap**：正式上线 `getnopick/tap/nopick`，支持 `brew install --cask --no-quarantine getnopick/tap/nopick` 与 `brew upgrade --cask`。
- **安装包校验**：
  - 文件：`NoPick-0.1.1.dmg`（`10.4 MB`，macOS 26.0+ · Apple Silicon）
  - 下载：`https://dl.getnopick.com/releases/NoPick-0.1.1.dmg`
  - SHA-256：`bf161c68fb7d1a78f327427995487b4b15624ee60fa90d8908f7d27ee5e8608a`

## v0.1.0 (2026-12-15)

首个公开发布版本（Apple Developer ID 签名并完成离线公证钉票）。

- **物理断网输入法本体**：`NoPickInput.app` 零网络栈与内核级断网隔离，零屏幕录制。
- **本地拼音与双模型辅助**：离线基础词库永久免费；支持一键开启 14 天免费试用（免激活码）或一次性买断 NoPick v1 解锁本地重排与离线三档风格英文翻译。
- **原生交互体验**：Liquid Glass 连续变形候选窗与翻译浮窗、右 ⌘ 原地替换、右 ⌥ 开关浮窗、⇧+右 ⌘ 切换译文风格、实用功能轻提示与「功能与快捷键」一览页。
- **安装包校验**：
  - 文件：`NoPick-0.1.0.dmg`（`10.4 MB`，macOS 26.0+ · Apple Silicon）
  - 下载：`https://dl.getnopick.com/releases/NoPick-0.1.0.dmg`
  - SHA-256：`9c5bd6e328c80658fd752cf7e6f8e4c54fd9a8eadc759adb7228e90edffd251c`
