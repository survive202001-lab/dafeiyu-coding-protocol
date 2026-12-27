# 大肥鱼编程协议（Dafeiyu Coding Protocol）v4.1

面向编码智能体的开源工作协议：先证明环境可执行、可观测、可回滚，再定档、测量、修改、验证与交付。适用于 DSH、其他编码 Harness，以及游戏 bot、模拟器、算法打榜等有引擎/对手/评分的封闭系统。

## 安装

### npm（内容包）

```sh
npm install @survive202001-lab/dafeiyu-coding-protocol@4.1.0
```

这只是把协议文件装进 `node_modules/@survive202001-lab/dafeiyu-coding-protocol/`，npm 不会自动修改 DSH 技能目录。若要在 DSH 中作为技能加载，把包内的 `SKILL.md`、`METHODOLOGY.md`、`HARNESS_PREREQUISITES.md` 等文件复制到 `~/.dsh/skills/dafeiyu-coding/`（Windows 为 `%USERPROFILE%\.dsh\skills\dafeiyu-coding\`），刷新技能列表，确认版本显示为 v4.1。

### GitHub

仓库地址：<https://github.com/survive202001-lab/dafeiyu-coding-protocol>。可下载 Release 的源码压缩包，或直接克隆仓库后把所需文件复制到 `~/.dsh/skills/dafeiyu-coding/`。

## 这份仓库里有什么

| 文件 | 用途 |
|---|---|
| [`SKILL.md`](SKILL.md) | **可执行入口**：人类适应原则、Phase −1 H0 环境门、L1/L2/L3 分档、铁律、护栏、工作流、报告格式与自检 |
| [`METHODOLOGY.md`](METHODOLOGY.md) | **完整方法论**：第 −1 部分 Harness 前提，加上测量/观测/回执、搜索式决策、降级、策略族、可信边界、复盘与版本演进 |
| [`HARNESS_PREREQUISITES.md`](HARNESS_PREREQUISITES.md) | **Harness 环境整备手册**：E1–E8 环境卡、最小探针、执行/编码/热更新/发布故障树、2026-12 真实踩坑经验账本 |
| [`CHANGELOG.md`](CHANGELOG.md) | 版本变化；v4.1 相对 v4.0 的增补与兼容性 |
| [`LEGACY_ADDENDA.md`](LEGACY_ADDENDA.md) | v4.0 之前的合并记录与历史哈希；旧原文不随现行协议安装 |

## v4.1 的核心变化

**先过环境门，再谈代码。**

1. **H0 环境门前置**：宿主/版本、权限与沙箱、实际执行入口、路径与编码、真实工具与观测、凭据和不可逆操作、目标与回滚、发布链路——证据不足就是 `BLOCKED`，不能假装可执行。
2. **失败分层**：`spawn EPERM`、乱码、管道无输出、红字 SQL/JSON 错误，不等于业务代码失败；先查执行层、编码层、部署层，再查逻辑。
3. **SOURCE / INSTALLED / RELEASE 三处一致**：源目录、宿主加载副本、公开包分开验证；插件升级通常需要完全重启，F5 只是刷新页面。
4. **发布可核验**：`npm pack`/文件白名单、scope/token/2FA、干净目录安装精确版本；Git 看真实 ref/tree/payload，不以“本地看起来一样”代替。
5. **经验账本**：把 2026-12 实战中的 Windows 沙箱启动失败、PowerShell 编码、热更新瞬态错误、scope/2FA、CRLF tree 漂移等整理成“症状→真因→处置→协议落点”。

> 本次为 **v4.1**：保留 v4.0 的全部分档、测量、护栏与证据体系；新增第 −1 部分（环境前提）及实战经验。升级前的 v4.0 原文保留在作者工作区的 `_legacy/` 历史快照中，不在公开安装包内。

## 怎么用

1. 把 `SKILL.md` 作为技能加载，或在开工前读它；每次任务按档位裁剪，不要为填表而填表。
2. 开始任何编码/调试/发布前先填 **H0 环境卡**（L1 最小探针；L2/L3 完整）。环境整备细节按需查 `HARNESS_PREREQUISITES.md`。
3. 需要展开测量、回执、策略族、可信边界、报告或复盘时读 `METHODOLOGY.md`。
4. 开工三问已并入主文：**谁在打分？怎么证明改动生效？一次实验多长（超过 10 分钟先找更快代理指标）？** 外加第零问：**我现在真的能执行、能观测、能回滚吗？**

## 适用边界

- 这是给编码智能体与工程师的**工作协议**，不是自治系统的安全认证、法律合规意见或对任意宿主 API 的稳定承诺。
- 文中 DSH/Windows/npm 实例是 2026-12 的实测经验：**命令、报错与变通会随宿主版本和本机权限而变，以当前实例的实测为准**。
- 没有真实的测试、截图、退出码或官方源回读，就写“未验证”；不为交付好看而夸大证据等级。

## 来源与许可

由作者个人与 DSH 协作积累的方法、公开规范与踩坑复盘整理而成。`METHODOLOGY.md` 中引用的历史工具箱路径属于当时环境，仅作案例，不包含在仓库中。许可信息见仓库根目录 `LICENSE`。
