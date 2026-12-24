# 悦享播放器 (YuePlayer)

[English](./README.md) | 简体中文

一款简洁、纯粹的 Android 音乐播放器，兼顾**本地无损曲库**与**自建 Navidrome / Subsonic 音乐服务器**。

> **下载安装包**：前往 [Releases 页面](https://github.com/NolanRose412/YuePlayer/releases/latest) 下载最新版 `.apk` 安装。

---

## 核心特性

- **本地曲库管理**
  - 支持 Android 系统媒体库与自定义文件夹（SAF）双来源扫描、短音频时长过滤
  - 自动提取音频内嵌封面与歌词（支持 `.lrc`、`.lyrics.json` 及内嵌标签，自动识别 UTF-8 / UTF-16 / GBK 编码）
  - 支持歌曲标题、艺术家、专辑与自定义封面编辑，重新扫描与同步不覆盖手动修改
- **自建 Navidrome / Subsonic 支持**
  - 支持 HTTPS 及可选局域网 HTTP 连接，采用标准 Token + Salt 认证，密码使用系统密钥库（Android Keystore）加密保存于本机
  - 支持远程流式播放、边听边缓存、一键全量离线缓存与自定义缓存空间上限
  - 与本地曲库智能合并去重（本地优先），支持双向歌单同步与星标收藏联动
- **专辑与歌单**
  - 自动根据本地歌曲标签聚合专辑，并支持同步 Navidrome 远端专辑
  - 支持自由新建、编辑自定义专辑与个人歌单
- **播放与音频体验**
  - 基于 Media3 (ExoPlayer) 构建，支持均衡器、低音增强、环绕音调节
  - 支持车载横屏模式与系统媒体会话控制

---

## 隐私与安全说明

- **纯净无追踪**：GitHub 发布版已彻底移除所有推送 SDK 与开发者自有后台通信，无广告、无数据埋点。
- **最小化联网**：除连接你自行填写的 Navidrome 服务器以及检查 GitHub Releases 更新外，不发起其他网络请求。
- **凭证本地加密**：自建服务器地址、账号与加密后的密码仅保存在你的设备本地。

---

## 系统要求

- Android 8.0 (API 26) 及以上版本

---

## 问题反馈

如遇到 Bug 或有功能建议，欢迎在 [Issues](https://github.com/NolanRose412/YuePlayer/issues) 提交反馈。

---

## 免责声明

- 本应用完全免费，**无账号体系、无广告、无任何内购或充值功能**。
- 请**仅**从官方渠道（本仓库 [GitHub Releases](https://github.com/NolanRose412/YuePlayer/releases) 或官方应用商店）下载安装。安装前可核对官方包名（`com.yue.player`）及每个版本附带的 `SHA-256` 校验值。
- 对于从非官方渠道获取，或经第三方篡改、二次打包的 APK 所引发的任何损失、隐私泄露、恶意行为或付费纠纷，**开发者不承担任何责任**。

---

## 版权声明

本软件以闭源形式免费发布，源码不对外开放。详情请参阅 [LICENSE](./LICENSE)。
