# NoPick

**打字物理断网，顺手好用。**

NoPick 是面向 macOS 26.0+（Apple Silicon）的原生离线双语拼音输入法：输入法本体零网络代码、零屏幕录制，内置本地词库与双本地 AI 模型，日常中文打字更准，并支持按上下文提供地道英文翻译。

> 本仓库为闭源商业软件 **NoPick** 的公开问题反馈、功能建议与版本发布说明中心，不含源代码。

- 官网与下载：[https://getnopick.com](https://getnopick.com)
- 隐私声明与开源署名：[https://getnopick.com/notices.html](https://getnopick.com/notices.html)
- 找回激活码：[https://getnopick.com/thanks.html#recover](https://getnopick.com/thanks.html#recover)

## 安装方式

- **直接下载公证 DMG**：前往 [getnopick.com/#install](https://getnopick.com/#install) 下载最新公证安装包（当前 `NoPick-0.1.1.dmg`），双击打开里面的「NoPick」按引导启用。
- **Homebrew**：
  ```bash
  brew install --cask --no-quarantine getnopick/tap/nopick
  open -a NoPick
  ```

## 如何反馈

| 问题类型 | 渠道 |
| --- | --- |
| Bug 报告、崩溃、定位偏移、安装问题 | [提交 Bug Issue](https://github.com/getnopick/nopick/issues/new/choose) |
| 拼音首选不准、漏词、英文翻译不地道 | [提交选词与翻译反馈](https://github.com/getnopick/nopick/issues/new/choose) |
| 功能建议与交互改进 | [提交功能建议](https://github.com/getnopick/nopick/issues/new/choose) |
| 订单、激活码、换机解绑、14 天退款、隐私安全 | 发送邮件至 [support@getnopick.com](mailto:support@getnopick.com) |

> 请勿在公开 Issue 中粘贴密码、私密聊天截图、个人邮箱或激活码。

## 常见问题

**1. 为什么「辅助功能」里需要授权 `NoPickInput`？**  
仅用于读取光标位置（精准贴合候选窗与翻译浮窗）、在右 ⌘ 一键替换译文，以及在你开启「翻译参考对话上文」时读取当前窗口的上方文字。所有文本仅在本机内存处理，输入法本体物理零联网。

**2. 试用与授权如何工作？**  
基础离线拼音永久免费。打开「NoPick」可一键开启 14 天免费试用（无需激活码，每台 Mac 限 1 次）体验本地重排与离线翻译双模型；满意后可在官网一次性买断 NoPick v1（每枚激活码支持绑定 2 台 Mac，换机可在应用内一键解绑）。

**3. 找不到激活码或想申请退款？**  
可在 [找回激活码页面](https://getnopick.com/thanks.html#recover) 输入下单邮箱重发激活码；购买后 14 天内无理由退款请直接发邮件至 [support@getnopick.com](mailto:support@getnopick.com)。
