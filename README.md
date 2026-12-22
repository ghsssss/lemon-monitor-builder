# lemon-monitor-builder

用 GitHub Actions 单独编译腾讯柠檬清理的状态栏监控组件 **LemonMonitor**，不需要安装整套 Lemon 清理软件。

## 原理

[Tencent/lemon-cleaner](https://github.com/Tencent/lemon-cleaner)（GPL v3 开源）中，LemonMonitor 是一个独立 Xcode 工程（`Tools/LemonMonitor/LemonMonitor.xcodeproj`），在 Podfile 中是独立 target，只依赖 `LemonHardware`、`LemonNetSpeed`、`LemonStat`、`LemonUninstaller`、`LemonFileMove` 等本地组件，**不依赖主程序 Lemon**。因此可以在 macOS CI 环境中单独编译出 `LemonMonitor.app`。

## 使用方法

1. 把本仓库推到你的 GitHub 账号下。
2. 进入仓库 → **Actions** → **Build LemonMonitor** → **Run workflow**：
   - `ref` 填 lemon-cleaner 的分支或 tag，例如 `master`、`v5.1.16`。
3. 运行结束后在该次运行页面下载 Artifact `LemonMonitor-unsigned.zip`，解压得到 `LemonMonitor.app`。

## 本地安装

```bash
unzip LemonMonitor-unsigned.zip
# 建议放到固定目录
mkdir -p ~/Applications && mv LemonMonitor.app ~/Applications/
open ~/Applications/LemonMonitor.app
```

如需开机自启：系统设置 → 通用 → 登录项 → 添加 `LemonMonitor.app`。

## 注意事项

- **未签名构建**：CI 上没有苹果开发者证书，产物未签名。首次打开如果提示"无法验证开发者"，请到 系统设置 → 隐私与安全性 → 点"仍要打开"；或执行：

  ```bash
  xattr -cr ~/Applications/LemonMonitor.app
  ```
- 如果状态栏功能不完整（个别功能依赖 LemonDaemon），可能需要配合主程序使用；基础监控（CPU/内存/温度/网速/磁盘）通常独立可用。
- 本项目仅编译流程封装，源码版权归腾讯，遵循 GPL v3 许可证。
