# EPLAN 电气设计 Skill（jkdodin2003）收纳记录

收纳日期：2027-01-02。状态：已收纳，后续尝试。尚未安装、尚未在 AG 机器实测。

## 是什么

- 仓库：https://github.com/jkdodin2003/eplan-electrical-schematic-skill
- AI Agent 技能包（不是独立软件），装进 DeepSeek Harness / Claude Code / Codex / Cursor / Antigravity，让 AI 操作本机 EPLAN Electric P8 出图。
- 版本 v2.2.0，MIT 开源，约 56 星 / 9 Fork（2027-01-02 查询）。

## 能干什么

- 新建、修改、校验、交付 EPLAN 原生电气图纸：PLC I/O、端子排、BOM、.zw1 工程包、电气 PDF；改老图、跨版本还原、交付前复核。
- 目标：IEC/GB 标准、官方库与原厂元器件宏（严禁散线手绘）、原生网表闭环、排版零碰撞、.zw1 独立还原。
- 路线：EPLAN 原生 .NET API 离线出图（非模拟点击）；2022-2026 用 .NET Framework 4.8.1，2027+ 用 .NET 8；带五道质量门禁与改图防返工手册。

## 版本兼容

- 作者宣称支持 EPLAN 2.7-2.9 SP1 与 2022-2027，AG 的 EPLAN 2024 在矩阵内。
- 作者宣称不等于实测；能否跑通取决于许可证是否带接口/API 权限。破解版不确定：功能模块齐全可能调通，缺模块则环境检查即失败；另有安全、稳定、合规风险，公司项目慎用。

## 安装（后续尝试时执行）

```powershell
git clone https://github.com/jkdodin2003/eplan-electrical-schematic-skill.git
cd eplan-electrical-schematic-skill
powershell -NoProfile -File .\deploy.ps1
```

- 部署目标：DeepSeek Harness 用 DeepSeek 目标；Claude Code / Codex / Cursor 用 Agents 目标。选错装上了也触发不了。AG 尚未定 AI 客户端。
- 前提：Windows 上 EPLAN 可正常使用且许可证带接口权限。

## 安全把关（铁律）

1. 安装前先审查 deploy.ps1，不盲跑执行策略绕过。
2. 三道关：环境检查 -> 只读 API 冒烟 -> 项目副本样张；绝不碰正式项目。
3. 停机条件：EPLAN 2024 未识别、许可证无接口权限、已有技能目录未备份、编译失败、版本误判。

## 待办

- [ ] AG 定 AI 客户端（DeepSeek Harness / Claude Code / Codex / Cursor / 帮选一个）
- [ ] 审查 deploy.ps1
- [ ] 环境检查与只读冒烟（项目副本）
