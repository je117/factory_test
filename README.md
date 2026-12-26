# factory_test

Factory Runtime 首条真实单票 AFK 闭环的验收项目（测试仓库）。

- 角色：GitHub 同平台组合承担 Canonical Tracker / Change Host / CI（D-029）。
- 用途：虚拟 Core 骨架验收后，真实 implement → Draft PR → 质量循环 → Ready for review 的硬验收在这里跑。
- 技术栈：Rust 小型库，首切片零外部依赖；骨架（占位函数 + 单元测试）已落地。
- CI：单 workflow 单 job `ci`（ubuntu-latest），三步 `cargo fmt --check` / `cargo clippy --all-targets -- -D warnings` / `cargo test`；触发 `pull_request` + `push` main。
- main 分支保护：必须走 PR；required status check = `ci`；必须 1 approval；禁 force push、禁删除；管理员同样受限。
- 人工验收人：仓库所有者本人（已定）；Runtime 不得替人点头。所有者的 approval 即人工验收动作。
- 第一张 implement 票：[parse_duration —— 时长字符串解析为秒数](https://github.com/je117/factory_test/issues/1)。

## ⚠️ 隐私提醒（本仓库为公开仓库）

本仓库是**公开**的测试仓库，任何提交、issue、PR、评论都会被外界看到。请严格遵守：

- **不要提交任何敏感信息**：密钥、token、凭据、口令、私钥、连接串、个人身份信息。
- **不要出现本机绝对路径、技能库安装位置、内部系统地址**等环境私有信息；引用规范只用技能 ID + 文档名与 D 编号。
- **不要写入真实业务数据或内部项目细节**；这里只放合成、可公开的验收内容。
- 自动化代理（Factory Runtime / LLM）在本仓库工作时同样受以上约束；推送前先自查，拿不准就不推。

一旦发现敏感内容被提交，立即轮换相关凭据并按 GitHub 流程清理历史。