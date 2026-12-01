[![Mu3ic：你整理的曲库，值得一个好播放器](assets/banner.jpg)](https://mu3ic.xyz/)

# Mu3ic

[Mu3ic](https://mu3ic.xyz/) 是一个连接自建音乐服务器（[Navidrome](https://www.navidrome.org/) / Subsonic、[Jellyfin](https://jellyfin.org/)、[Emby](https://emby.media/)）的播放器，音乐、电台、播客、听书都在一个 App 里。它是播放器软件，**不提供、不分发任何音乐**，音乐只来自你自己服务器里的曲库。

这里是 Mu3ic 在 GitHub 上的仓库：安装包、反馈和相关资料都放在这里。Mu3ic 不是开源软件，**本仓库不含源代码**，也不接收 PR；问题和建议欢迎提在 [Issues](https://github.com/fcun3/mu3ic/issues) 里。

## 下载哪个

| 通道 | 对应 Releases 里的 | 适合 |
|---|---|---|
| 稳定版 | 版本号形如 `v0.37.0` 的发布 | 大多数人。经过一轮集中的代码审查才会发布 |
| 开发版 | 版本号形如 `v0.36.0-dev.124`、带 *Pre-release* 标记的发布 | 想早点用上新功能、能接受偶尔出问题的人 |

每个发布里只有一个文件：`Mu3ic-<版本号>.apk`。

App 内置更新检查，会按你在设置里选的通道提示新版本，从不自动安装。

## 安装

1. 下载 APK，按系统提示允许「安装未知来源应用」。
2. 鸿蒙 / 部分国产 ROM 开了「纯净模式」时会拦截安装，需要在系统设置里先放行。
3. 首次打开，填入你的服务器地址和账号即可。

## 校验

所有官方安装包都由同一把密钥签名，证书 SHA-256 指纹：

```
34:9F:16:14:44:7E:19:85:52:7C:E0:35:78:19:1B:A2:FB:DC:0B:C3:24:08:F0:8F:2B:50:8F:63:AA:8A:F4:3E
```

去掉冒号写法为 `349f1614447e1985527ce03578191ba2fbdc0bc32408f08f2b508f63aa8af43e`。用 `apksigner verify --print-certs Mu3ic-<版本号>.apk` 核对；指纹对不上的包不是官方版本，请不要安装。

## Pro 功能

基础版免费，是一个完整的流播放器。下载库、混音、桌面小组件等部分功能（Pro）可在 App 内解锁，需要激活码。

## 项目主页

<https://mu3ic.xyz/>：介绍、下载、安装说明和隐私说明。

## 反馈

- **问题和建议**：在 [Issues](https://github.com/fcun3/mu3ic/issues) 里提，中文、英文都可以。Issues 是公开的，请不要贴服务器地址、账号、密码或激活码。
- **用法问题、闲聊**：[Telegram 讨论群](https://t.me/+RFkD6vL_889iMjQ9)。
