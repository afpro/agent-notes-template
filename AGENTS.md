这是一个...

包含一个'PROJECT_STRUCTURE.md', 是持续更新的项目简要总结, 请直接读取此文件了解项目整体结构, 每次修改代码后如需要请更新.

`.agents/notes/` 维护本工作区的 agents notes (决策/提案记录), 规则见 `.agents/notes/README.md`. 每个非平凡变更必须在同一变更中新增或更新至少一份 note (行为/架构/跨包约定/流程工具/测试策略/存储协议配置格式变更均属非平凡).

## 本机专属内容归 `AGENTS.local.md`

**凡是只在本机成立、因人而异或不能公开的内容，一律写入仓库根目录的 `AGENTS.local.md`（在 `.gitignore` 中忽略, 如果在`.gitignore`中不存在则根据用户需求自动添加或提醒添加，不提交、不随仓库分发），不要写进 `AGENTS.md`、`PROJECT_STRUCTURE.md`、`.agents/notes/` 或其他会提交的文件。** 这样不同开发者的环境互不干扰，也不会把本机信息推给别人。
