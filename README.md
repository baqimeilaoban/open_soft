# Open Soft

个人开源与自研桌面软件发布仓库，统一归档各软件的安装包、版本清单与更新记录。

## 软件列表

| 图标 | 软件 | 简介 | 平台 | 最新版本 | 体积 | 下载 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| <img src="apps/cove/assets/icon.png" width="36" alt="Cove" /> | [**Cove**](apps/cove/README.md) | 安静收存喜爱的影像与声音（B 站 / 抖音 / QQ 音乐原生下载器） | macOS 13+ (Universal) | `v1.0.0` | 19.1 MB | [下载安装包](https://github.com/baqimeilaoban/open_soft/raw/main/apps/cove/releases/v1.0.0/Cove-macOS-v1.0.0.zip) · [详情](apps/cove/README.md) |

---

## 目录组织规范

每新增一款软件，在 `apps/<app-id>/` 下按统一结构归档：

```text
open_soft/
├── README.md                              # 总软件索引表与发布规范
├── catalog.json                           # 机器可读的软件总清单
└── apps/
    └── <app-id>/
        ├── README.md                      # 软件介绍、安装说明、更新日志、校验信息
        ├── manifest.json                  # 结构化版本元数据（版本、平台、SHA-256、下载地址）
        ├── assets/
        │   └── icon.png                   # 256×256 轻量图标
        └── releases/
            └── v<semver>/
                ├── <App>-<Platform>-v<semver>.zip
                └── <App>-<Platform>-v<semver>.zip.sha256
```

### 发布约定

- **版本号**：统一采用语义化版本（SemVer），展示与目录均使用小写 `v` 前缀，如 `v1.0.0`、`v1.2.3`。
- **Git Tag**：采用 `<app-id>-v<semver>` 格式（如 `cove-v1.0.0`），避免多软件共用仓库时标签冲突。
- **大体积包说明**：单文件低于 50 MB 的安装包可直接归档在 `apps/<app-id>/releases/v<semver>/`；若后续软件单包超过 GitHub 100 MB 限制，安装包本体托管至对应 Tag 的 GitHub Release，并在 `manifest.json` 的 `downloadUrl` 中指向该 Release 资产链接。
