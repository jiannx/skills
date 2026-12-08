# Skills

这里维护个人 Codex Skills 的源文件，以及全局协作规则的备份。

## Skill 目录

| Skill | 适用场景 |
| --- | --- |
| [agent-instruction-audit](agent-instruction-audit/SKILL.md) | 盘点并精简仓库中的智能体指令，优先将可执行规则转成机制，并用受控消融评估剩余文本。 |
| [ai-product-development](ai-product-development/SKILL.md) | 明确人与 AI 的分工和验收条件，推进功能开发、独立验收或协作复盘。 |
| [review-approach](review-approach/SKILL.md) | 校准问题定义，为复杂排障、重要方案取舍和反复返工找到可验证的下一步。 |
| [obsidian-vault](obsidian-vault/SKILL.md) | 从任意启动目录查询个人 Obsidian 知识库、修改笔记或收藏链接。 |

每个 Skill 使用同名目录，入口是 `SKILL.md`。安装或复制时保留整个目录，这样相对链接指向的参考资料也会一起带上。安装到使用端后，可以在 Codex 会话中用 `$agent-instruction-audit`、`$ai-product-development` 或 `$review-approach` 调用。

## 从其他目录访问个人知识库

在 Codex 中调用 `$obsidian-vault`。它使用 `~/Documents/Obsidian Vault`，在其他项目启动时也会查这份知识库。若需要让 Codex 写入工作区之外的知识库，可以启动时加上目录授权。

```sh
codex --add-dir "$HOME/Documents/Obsidian Vault" '$obsidian-vault 查找我关于阅读工作流的笔记'
```

## 协作规则

- [仓库级 AGENTS.md](AGENTS.md) 记录本项目的维护约定。
- [全局 AGENTS.md 备份](backups/AGENTS.md) 是本机 `~/.codex/AGENTS.md` 的副本。日常以本机全局文件为准。同步或恢复前先查看差异，更新后核对内容。

在仓库根目录运行以下命令检查备份差异。

```sh
diff -u backups/AGENTS.md ~/.codex/AGENTS.md
```
