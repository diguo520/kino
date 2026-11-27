# Kino

> GPUI / Native Shell 原生影视聚合客户端 · Windows

![Kino 首页](docs/screens/home.png)

Kino 是一个 Windows 桌面影视聚合客户端：Rust + GPUI 负责窗口与渲染，界面由
Native Shell（NSH）组件搭建，播放页使用 WebView2 承载 Video.js。首页目录来自网络公开
数据，播放地址来自用户自行配置的影视资源源。

## 功能

- **首页**：电影 / 剧集使用 Underlined Tabs 切换，分类筛选、骨架屏与自动无限加载。
- **搜索**：居中的 Command 面板，支持热搜、搜索历史与一键清除。
- **播放**：支持剧集切换、自动连播、续播、画中画、全屏与圆角播放器。
- **收藏与历史**：封面卡片展示，历史卡片带进度条，再次打开回到上次位置。
- **一起看**：按片名分组的匿名聊天房间，服务端只转发在线消息，不保存记录。
- **资源管理**：JSON 源订阅与导入、启用开关、一键检测与线路切换。
- **外观**：多套主题色、字体大小与粗细实时调节。
- **在线升级**：通过升级清单检查新版本，下载完成后可立即或下次启动替换。

## 截图

![播放页与一起看](docs/screens/player.png)

![收藏与历史](docs/screens/history.png)

## 下载

最新 Windows 便携版见 [GitHub Releases](https://github.com/diguo520/kino/releases)。
需要 Windows 10 / 11 x64 与 WebView2 Runtime。

## 数据与隐私

收藏、观看历史、播放进度与设置保存在本机 `%APPDATA%\KinoData\`。本项目不存储、
不转码、不分发媒体内容；演示数据源及其影片、图片、视频版权归原站所有，请遵守当地
法律与数据源的使用条款。

## 许可

Kino 以 GNU General Public License v3.0 发布，完整条款见 `LICENSE`。内嵌的
Video.js、Native Shell 平台层、字体与 emoji 资源的许可见 `THIRD_PARTY_NOTICES.md`。

作者：diguo520 · [Bilibili 主页](https://space.bilibili.com/291166431)
