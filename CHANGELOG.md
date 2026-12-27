# Changelog

## v4.1.0 — 2026-12-27

### Added
- **Phase −1 / H0 环境门**：将 Harness 环境整备设为所有编码任务的前置条件，排在定档之前；给出 L1/L2/L3 的裁剪边界与 PASS/BLOCKED 输出。
- **`HARNESS_PREREQUISITES.md`**：E1–E8 环境卡、最小探针、执行/编码/热更新/发布故障树、npm 与 GitHub 发布核验清单、报告用环境卡模板。
- **2026-12 实战经验账本**：Windows 沙箱造成的 `spawn EPERM`/Win32 5、PowerShell 乱码/缓冲、热更新瞬态 red error、SOURCE/INSTALLED/RELEASE 漂移、npm scope/2FA/`files`/peer、Git CRLF tree 漂移、模拟器与真实宿主的证据边界。
- 第零问：**我现在真的能执行、能观测、能回滚吗？**
- **npm 内容包**：新增 `package.json`，以 `@survive202001-lab/dafeiyu-coding-protocol@4.1.0` 发布；公开 `README.md` 补 npm 安装和复制到 DSH 技能目录的步骤。

### Changed
- 协议版本、`SKILL.md` / `METHODOLOGY.md` 标题与使用说明更新为 v4.1；v4.0 原有定档、排名、护栏、测量、三层验证、可信边界等主文保留。
- 开工三问正式并入主文；`LEGACY_ADDENDA.md` 仅作历史溯源。
- 报告格式与收尾检查新增 H0 环境卡、实际执行入口/退出码、三处一致、发布回读、隐私与未验证项。

### Compatibility
- 不要求 DSH 特定版本才能阅读或应用；具体命令/API/权限行为以当前实例和实测为准。
- 不构成对任意宿主 API 或第三方服务的稳定性承诺。
