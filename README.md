# 超级直播

Android 直播客户端，包名 `com.hd.zhibo`。电视、盒子、手机都能装。当前正式版见 [Releases](https://github.com/mycjzb/com.hd.zhibo/releases) 与官网 [下载页](https://aliiptv.com/download.html)。

官网：[aliiptv.com](https://aliiptv.com/) · 使用说明：[guide.html](https://aliiptv.com/guide.html) · 自定义列表：[custom](https://aliiptv.com/custom)

## 这是什么

超级直播是自建直播平台的播放入口：电视优先，兼顾手机。客户端负责换台、播放、节目单和列表管理。

本应用不提供、不运营音视频节目内容或频道源。播放列表与地址由部署方或用户自行准备、导入或配置。

适合酒店 / 民宿客房电视、区域运营商用户端，以及已经有服务器和频道清单的自建环境。

## 主要能力

- 遥控换台、分类与频道列表、EPG 节目单
- 回看 / 时移（取决于平台是否提供）
- 字幕、音轨切换；内置 DNS；开机启动
- 自定义直播：导入本地 TXT / M3U，或订阅网络列表；可排序、隐藏分类
- 手机助手：同一局域网扫码打开控制台，遥控电视、导入列表
- 线路异常时客户端会尝试切线；P2P 可辅助传输，节点不稳时回落 CDN

安装包分三种：通用版含 32/64 位；`v8a` 给新电视和手机；`v7a` 给 Android 4.3 及以上老盒子。小米电视若拦截原包，可改装包名不同的「阿里TV」。

## 下载与联系

- 下载：<https://aliiptv.com/download.html>
- 在线观看：<https://tvlive.app>
- 邮箱：mycjzb@gmail.com
- QQ 群：29571076
- Telegram：<https://t.me/zjjtv>

## 本仓库还做什么

官方超级直播 APK 分片（每片 100KB）。客户端拉仓库根目录 `update.json`，按 `base_url` 下 `chunks/<version_code>/`。

- `update.json` — 当前版本、整包 md5/size、每片 name/md5/size
- `chunks/<version_code>/part-*.png` — 该数字版本的切片（后缀 png，内容仍是 APK 字节）
- `plugin.json` — 解析插件热更地址与 md5
