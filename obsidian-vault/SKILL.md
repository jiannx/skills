---
name: obsidian-vault
description: >-
  Search, edit, or capture links in this user's personal Obsidian knowledge
  vault from any working directory. Use when the user asks to find a vault note,
  update a personal knowledge document, or save a link to the vault.
  适用于从任意目录查询个人知识库、修改 Obsidian 笔记或收藏链接。
---

# 个人 Obsidian 知识库

## 定位知识库

- 库根目录固定为 `$HOME/Documents/Obsidian Vault`。每次先确认该路径存在且含 `.obsidian/`，然后使用引用完整路径的工具调用。Git 命令使用 `git -C "$vault_root" …`。目标由知识库路径决定，与 CLI 启动目录无关。
- 入口索引是 `目录.md`。找不到笔记时，先按索引缩小范围，再用 `rg --files` 和 `rg -n` 查文件名、标题及正文。检查索引指向的实际文件，并按目标文件路径读取适用的库内规则。
- 路径或标记失效时说明实际情况，核实新位置后再写入。写入前确认目标及其实际路径在库内，遵守客户端的工作区权限。若客户端阻止写入，使用它已有的目录授权机制。

## 按请求操作

- **查询信息**：读命中的正文和必要的关联笔记，回答时给出对应的文件路径和标题或行号。没有找到时，说明查过哪里及用了哪些关键词。纯查询只读。
- **修改笔记**：优先修改用户指定或已确认的笔记。重名时结合目录、标题和引用判断，仍有实质歧义时再问。保留与请求无关的内容、YAML、Obsidian 双链、嵌入和现有格式。新建笔记时按 `目录.md` 和同类笔记放置。
- **收藏链接**：优先写入用户指定的笔记或已有的相关收藏清单。没有明确归属时，默认用 `0.Inbox/链接收藏.md`，首次需要时才创建。以原 URL 检查目标清单，确认同一条链接尚未记录后再追加 Markdown 链接。优先用用户给的标题，其次用已核实的网页标题，缺标题时用原 URL。保留 URL 的查询参数和片段，按需加一句用户提供的收藏理由。

## 核对结果

写入后重新读取目标段落。收藏时确认链接只记录了一次，修改现有笔记时检查差异是否只落在预期位置。回报库内相对路径和实际结果。保存笔记本身不改变 Git 提交或同步状态，按当前授权决定是否执行这些独立操作。
