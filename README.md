方块战舰工具 · 发布仓库
========================

本仓库**只承载 GitHub Releases**：产物作为 Release 资产挂在 tag 上，
源码在另一个互相独立的仓库 `FKEditor`。工作树**不提交任何二进制**。

目录结构：一个 tag 一个版本目录
--------------------------------

    FK-Releases\
      README.md
      .gitignore
      v2.1.0\                        ← 与 GitHub 的 tag `v2.1.0` 一一对应
        FKEditor-Desktop-v2.1.0.exe          便携版主程序
        FKEditor-Desktop-v2.1.0-setup.exe    NSIS 安装器
        FKEditor-Desktop-v2.1.0.msi          MSI 安装器
        FKEditor-Android-v2.1.0.apk          直装包（arm64-v8a）
        FKEditor-Android-v2.1.0.aab          上架包（Google Play）
        latest.json                          自描述清单（机器可读，更新器读它）
        NOTES.md                             本版本的发布说明（留档）
        basedata\                            内置数据，便携版与 exe 同目录才能开箱即用
      v2.0.0\
        … 同上

**为什么按版本分目录**（而不是像早期那样把产物平铺在仓库根 + 一个 `.stage` 暂存区）：

1. `tauri build` **不清理**旧版本产物，平铺时同一个目录里会堆着多个版本的同类文件。
   任何"从目录里挑一个"的写法都可能把**上一版**当成本次产物发出去 ——
   真实踩过：`Select-Object -First 1` 选中了 `FKEditor_2.0.0_x64-setup.exe`，
   改名成 `FKEditor-Desktop-v2.1.0-setup.exe` 发了出去。这种错误不报错，只是包是旧的。
   分目录之后，**目录本身就是版本边界**，不需要任何版本过滤。

2. 旧实现的暂存区 `.stage/<tag>/` 每次发布会整个删掉重建；而扫描路径又覆盖到了
   发布仓库根目录，一旦把 `.stage` 里的历史资产当成本次产物，删完再拷贝就是
   `The system cannot find the path specified`。现在产物**原地归纳**，不再搬文件。

3. 历史版本各自有个整齐的家：`v2.1.0\` 整个文件夹可以直接发给别人或归档，
   不必再从一堆混杂文件里挑。

资产命名与锁步发布
------------------

资产统一命名为 `FKEditor-<平台>-v<版本>[后缀].<扩展名>`，平台段用
`Desktop` / `Android`（面向用户可读，也不与 `latest.json` 里的机器可读平台键混用）。

同一版本的桌面端与移动端**锁步**发在同一个 Release 里，`latest.json` 的
`platforms` 同时含 `windows-x64`（installer / portable）与
`android-arm64`（install / bundle）两组键，两侧读同一份清单：

    {
      "version": "2.1.0",
      "tag": "v2.1.0",
      "notes": "…",
      "pub_date": "2026-09-19T13:27:59Z",
      "platforms": {
        "windows-x64": {
          "installer": "https://github.com/LLL-lyh0/FK-Releases/releases/download/v2.1.0/FKEditor-Desktop-v2.1.0-setup.exe",
          "portable":  "https://github.com/LLL-lyh0/FK-Releases/releases/download/v2.1.0/FKEditor-Desktop-v2.1.0.exe"
        },
        "android-arm64": {
          "install": "https://github.com/LLL-lyh0/FK-Releases/releases/download/v2.1.0/FKEditor-Android-v2.1.0.apk",
          "bundle":  "https://github.com/LLL-lyh0/FK-Releases/releases/download/v2.1.0/FKEditor-Android-v2.1.0.aab"
        }
      }
    }

应用更新读取 GitHub API 的最新 Release（公开仓库免认证）：

    GET https://api.github.com/repos/LLL-lyh0/FK-Releases/releases/latest

怎么构建与发布
--------------

构建与发布都在源码仓库的 `tools/release-manager`：

- **图形界面**：双击源码仓库根目录的 `启动发布管理器.cmd`（也可以直接跑
  `ReleaseManager.exe`）—— 有按钮式的构建 / 预演 / 发布，含实时构建日志。
- **命令行菜单**：同一个 `启动发布管理器.cmd`，选单里的各项等价于
  `ReleaseManager.exe` 的子命令，例如：

      ReleaseManager.exe -build windows          构建桌面版
      ReleaseManager.exe -build android          构建移动版
      ReleaseManager.exe -stage 2.1.0            归纳版本目录 + 写 latest.json（不发布）
      ReleaseManager.exe -publish 2.1.0 -dry-run 预演发布（不改 GitHub）
      ReleaseManager.exe -publish 2.1.0          真正发布
      ReleaseManager.exe -list                   列出版本目录与资产
      ReleaseManager.exe -check                  校验 gh 登录 / 产物 / 说明

  命令行的"暂存 / 发布"与图形界面**共用同一套实现**（`cli.go` 里的
  `collectStage` / `publishRelease`），不存在两份会漂开的逻辑。

- 构建脚本（`build-windows.ps1` / `build-android.ps1`）会把产物**直接写进本仓库的
  `<tag>\` 目录**，并顺手拷一份 `basedata\` 与 `NOTES.md`，让版本目录自包含。
- 手动补上传资产（例如受限网络环境下 `gh release create` 传不上去时）：
  `tools/release-manager/upload-assets.ps1 -Tag v2.1.0`，可先加 `-DryRun` 看清单。
  它按白名单挑选资产（`FKEditor-*.exe/.msi/.apk/.aab` 与 `latest.json`），
  `NOTES.md` / `basedata\` / `*.idsig` 之类的辅助文件不会被挂到 Release 上。
- 发布说明正文的真源是源码仓库 `tools/release-manager/notes/<tag>.md`。

发布由 `gh` CLI 完成 —— 本机 `gh` 已登录即无需任何令牌。
