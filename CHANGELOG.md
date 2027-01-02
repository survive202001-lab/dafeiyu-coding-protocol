# Changelog

## v4.4.0 — 2027-01-02

### Added
- **宽度与精度专题**：`SKILL.md` 新增 CRITICAL RULE #12、`DATA-PATH & PRECISION FIELD NOTE（位宽史 × Meta-Infer）`、锚点 #12 与反模式/自检；`METHODOLOGY.md` 新增 3.7 节「先定宽，再找瓶颈；有损必回归；结论写口径」及误读、反模式、收尾检查与版本表；新增 `WIDTH_PRECISION_CASEBOOK.md`（CPU 位宽史 × Meta-Infer：来源与证据等级、位宽史五个事实、六条硬规则、反模式与速查）。
- 来源：视频字幕稿 `44896617326 中文字幕.srt`（2027-01-01，本机豆包导出）、Meta-Infer 开源仓库 <https://github.com/Meta-Stone-AI/Meta-Infer>（Apache-2.0）、是石科技官网产品页 <https://meta-stone.com/meta-infer>、极客公园报道 <https://www.geekpark.net/news/371062>（2026-09-28）；`gr.cri.cn` 链接本机 405 未读取。Meta-Infer 性能/精度数字标注为官方自述/A 级引用，本机未复跑。

### Changed
- 协议版本与元数据更新为 v4.4；`package.json` 版本修正为 4.4.0，`files` 白名单补 `MULTI_AGENT_CASEBOOK.md` 与 `WIDTH_PRECISION_CASEBOOK.md`，description 更新；README 增加案例入口、npm 版本与 v4.4 变化；`HARNESS_PREREQUISITES.md`、`MULTI_AGENT_CASEBOOK.md` 适用版本指针更新；`SHA256SUMS.txt` 重新生成。
- 主文原有 H0、定档、测量、护栏、策略族、可信边界等内容保持兼容。

### Compatibility
- 仍是不依赖宿主的协议文本；Meta-Infer 与位宽史内容为学习案例，不构成对第三方推理引擎性能、硬件兼容性或精度的保证。
- 本项目为**实验性质**：README 标题、技能描述与 npm 包描述均已标注【实验性质】。

## v4.3.0 — 2026-12-31

### Added
- **多智能体协作独立专题**：`SKILL.md` 新增 `MULTI-AGENT FIELD NOTE（AI 搬家大赛 Opus × Astra）`，并新增 `MULTI_AGENT_CASEBOOK.md`（含来源验证、三处常见误读、Opus 投掷打分与限时 `drop` 危险区、Astra 的 0.23 s 移动预测与 5 点投掷、迁移到 DSH 的协作规则及四臂消融设计）。
- 实证来源：`AI-Game-Arena` 固定提交 `926bd15bf41f8ef510b6fcb93c1a8e36af749676` 的 `01-astra/bot.cjs`、`05-opus/bot.cjs`、官方 `analysis/README.md`。明确标注为静态源码核对与官方成绩汇总，**未运行消融**；比分与第一轮四关合计动作数不用于冒充因果。

### Changed
- 协议版本与元数据更新为 v4.3；npm `files` 白名单加入 `MULTI_AGENT_CASEBOOK.md`；README 增加案例入口与 v4.3 变化说明；`METHODOLOGY.md`、`HARNESS_PREREQUISITES.md` 的版本指针同步更新。
- 主文原有的 H0、定档、测量、护栏、策略族、可信边界等内容保持兼容；`SHA256SUMS.txt` 重新生成。

### Compatibility
- 仍是不依赖宿主的协议文本；具体命令/API/权限行为以当前实例实测为准。新增案例是学习材料，不构成对第三方比赛胜负或策略复现效果的保证。

## v4.2.0 — 2026-12-30

### Added
- **REAL-WORLD ANCHORS #11「陈旧记账 ≠ 当下故障」**：进程内存里的诊断投影（如“会话镜像·未推送”时间戳）在功能停用后不会自动刷新，清它要走控制面热重载换代（蓝绿 swap、失败回滚）或重启宿主，不是改 JSON 或等下次推送。
- **运行态配置变更入口**：运行中实例的配置走控制面 API（`/api/relay/config`、`/api/relay/tailcat/revoke` 等），直接编辑 `relay.json` 会被内存覆盖；改前备份，吊销旧设备凭据保留最新在用的一条，按凭据时间而非猜 nodekey 身份；热重载有短暂窗口，验证要等恢复后再取快照。
- `HARNESS_PREREQUISITES.md` 经验账本新增四条：陈旧记账、直接改配置被覆盖、吊销凭据误伤当前设备、热重载窗口误判为回归。

### Changed
- 协议版本、`SKILL.md` / `METHODOLOGY.md` / `README.md` / `package.json` 与 `HARNESS_PREREQUISITES.md` 适用版本更新为 v4.2；其余主文保持不变。

### Compatibility
- 不要求 DSH 特定版本才能阅读或应用；具体命令/API/权限行为以当前实例和实测为准。
- 不构成对任意宿主 API 或第三方服务的稳定性承诺。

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
