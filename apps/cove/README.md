<p align="center">
  <img src="assets/icon.png" width="96" alt="Cove" />
</p>

# Cove

**安静收存喜爱的影像与声音** —— 原生 SwiftUI + Rust 打造的 macOS 影音下载工具。

**当前版本 v1.11.4**，支持 macOS 13.0 及以上版本。

## 下载

打开苹果菜单 →「关于本机」。如果「芯片」显示 Apple M 系列，请选 Apple Silicon。如果「处理器」显示 Intel，请选 Intel。

| Mac 类型 | 安装包 | 大小 | 校验文件 |
| --- | --- | ---: | --- |
| Apple Silicon（arm64） | [Cove-macOS-arm64-v1.11.4.zip](https://raw.githubusercontent.com/baqimeilaoban/open_soft/main/apps/cove/releases/v1.11.4/Cove-macOS-arm64-v1.11.4.zip) | 13.2 MiB | [SHA-256](https://raw.githubusercontent.com/baqimeilaoban/open_soft/main/apps/cove/releases/v1.11.4/Cove-macOS-arm64-v1.11.4.zip.sha256) |
| Intel（x86_64） | [Cove-macOS-x86_64-v1.11.4.zip](https://raw.githubusercontent.com/baqimeilaoban/open_soft/main/apps/cove/releases/v1.11.4/Cove-macOS-x86_64-v1.11.4.zip) | 13.7 MiB | [SHA-256](https://raw.githubusercontent.com/baqimeilaoban/open_soft/main/apps/cove/releases/v1.11.4/Cove-macOS-x86_64-v1.11.4.zip.sha256) |

### 安装说明

1. 下载对应的 ZIP 和校验文件，放在同一个目录。在该目录打开终端，执行下方对应的命令，确认结果为 `OK`。
2. 解压 ZIP，将 `Cove.app` 拖入「应用程序」。升级时请先退出旧版。原有下载历史、设置和登录数据会保留。
3. 两个安装包均使用临时签名，未经 Apple 公证。若 macOS 提示无法验证开发者，请先确认来源和校验结果，再到「系统设置 → 隐私与安全性」选择「仍要打开」。

```bash
# Apple Silicon
shasum -a 256 -c Cove-macOS-arm64-v1.11.4.zip.sha256

# Intel
shasum -a 256 -c Cove-macOS-x86_64-v1.11.4.zip.sha256
```

## v1.11.4 更新内容

- Cove 换上海鹦图标，Dock、访达、侧栏和「关于」页使用同一套标识。
- 下载管理、视频解析、视频内容库和歌单的空白页面换上了对应的海鹦插图。
- 保留原有下载记录、设置和登录数据。

## v1.11.3 更新内容

- 修复 macOS 15 下窗口反复更新布局约束导致的闪退，切换页面时保留搜索内容和焦点。
- 新增网易云音乐扫码登录、音乐首页、榜单和个人歌单，支持与 QQ 音乐聚合搜索。
- 支持跨平台歌单匹配和本地歌曲收藏。匹配结果保存在本机，不修改线上歌单。
- 改进百度网盘会话恢复和哔哩哔哩登录体验。
- Apple Silicon 和 Intel 分开打包，下载时只需选择本机对应的版本。

## v1.0.0 更新内容

- **全新界面与流体交互**：采用苹果原生毛玻璃侧栏、陶瓷浮起卡片与定制 3D 配图，支持丝滑切页与弹簧微动效。
- **多平台视频与音乐下载**：支持哔哩哔哩高清视频（含分 P、字幕与弹幕）、抖音无水印视频/图文，以及 QQ 音乐无损音频与歌单。
- **多线程分片加速引擎**：内置 HTTP Range 多分片并发下载与 B 站 UPOS CDN 节点优选，突破单连接限速。
- **原生扫码登录与内容库**：三平台统一极简原生扫码卡片（抖音支持后台无感预热秒开），内置 3D 动态收藏夹、剪贴板识别及本机 MCP 服务。
