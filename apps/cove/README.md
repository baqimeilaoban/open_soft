<p align="center">
  <img src="assets/icon.png" width="96" alt="Cove" />
</p>

# Cove

**安静收存喜爱的影像与声音** —— 原生 SwiftUI + Rust 打造的 macOS 影音下载工具。

- **源码仓库**：[baqimeilaoban/cove](https://github.com/baqimeilaoban/cove)
- **当前版本**：`v1.0.0`
- **系统要求**：macOS 13.0 及以上（Apple Silicon + Intel 通用版）

---

## 下载

- **macOS 通用安装包（arm64 + x86_64）**：[Cove-macOS-v1.0.0.zip](https://github.com/baqimeilaoban/open_soft/raw/main/apps/cove/releases/v1.0.0/Cove-macOS-v1.0.0.zip)（19.0 MB）
- **SHA-256 校验文件**：[Cove-macOS-v1.0.0.zip.sha256](releases/v1.0.0/Cove-macOS-v1.0.0.zip.sha256)

```text
SHA-256: b5d16d38514c7c261069852fd266ef099353f97e0f81b4d568e7862f939373ac
```

### 安装说明

1. 下载并解压 `Cove-macOS-v1.0.0.zip`，将 `Cove.app` 拖入「应用程序」目录（`/Applications`）。
2. 如首次打开提示「已损坏」或「无法验证开发者」（未经过 Apple 公证的开源本地签名包常见提示），在终端执行一次以下命令后即可正常打开：

```bash
xattr -cr /Applications/Cove.app
```

---

## v1.0.0 更新内容

- **全新界面与流体交互**：采用苹果原生毛玻璃侧栏、陶瓷浮起卡片与定制 3D 配图，支持丝滑切页与弹簧微动效。
- **多平台视频与音乐下载**：支持哔哩哔哩高清视频（含分 P、字幕与弹幕）、抖音无水印视频/图文，以及 QQ 音乐无损音频与歌单。
- **多线程分片加速引擎**：内置 HTTP Range 多分片并发下载与 B 站 UPOS CDN 节点优选，突破单连接限速。
- **沉浸式内容库与自动化**：内置 3D 动态收藏夹与 16:9 封面画廊，支持多平台登录态持久化、剪贴板链接识别及本机 MCP 服务。
