# Skills 仓库维护约定

- 每个 Skill 放在仓库根目录的同名子目录。入口为 `SKILL.md`，YAML frontmatter 包含 `name` 和 `description`，其中 `name` 与目录名一致，`description` 写清适用场景。
- 仅在有实际用途时添加支持文件。详细资料放在 Skill 自己的 `references/` 下，重复执行的确定性操作可放在 `scripts/` 下。从 `SKILL.md` 用相对链接指明何时读取或使用。
- 新增、重命名或调整 Skill 的适用场景时，同步更新 `README.md` 中对应的目录项。交付前检查受影响的 frontmatter、相对链接和引用文件，有 Skill 校验器时运行校验。
- `backups/AGENTS.md` 保存本机 `~/.codex/AGENTS.md` 的完整副本。同步时从全局文件复制，并用 `cmp` 核对内容。涉及修改或恢复全局规则时，先核对差异与用户授权。
