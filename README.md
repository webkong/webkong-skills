# webkong-skills

自己日常在用的 AI Skills，跑通了一段时间才搬出来开源。遵循 [Agent Skills](https://agentskills.io) 开放标准，Claude Code、Codex、OpenCode、OpenClaw 都能装。

---

## Skills

| 名字 | 一句话 |
|------|--------|
| 🔭 [horizontal-vertical-analysis（横纵分析法）](#-horizontal-vertical-analysis横纵分析法) | 想搞懂一个产品/公司/概念是怎么回事，丢给它，给你一份万字级深度研究报告 |
| 📥 [obsidian-research-precipitation（研究沉淀）](#-obsidian-research-precipitation研究沉淀) | 横纵分析法研究完成后，自动将报告沉淀到 Obsidian 知识库，形成可检索、可链接的个人知识体系 |

---

## 🔭 horizontal-vertical-analysis（横纵分析法）

> "纵向追时间深度，横向追同期广度，最终交汇出判断。"

**方法论声明**：横纵分析法由 [KKKKhazix（数字生命卡兹克）](https://github.com/KKKKhazix) 提出，本 skill 在其基础上进行了个人微调，包括新增内容准确性校验环节、细化执行流程、调整篇幅标准等。原始方法论见 [khazix-skills/hv-analysis](https://github.com/KKKKhazix/khazix-skills/tree/main/hv-analysis)。

想搞懂一个产品 / 公司 / 概念 / 人物到底是怎么回事，丢给它就行。

它会同时跑两条线：纵向把研究对象从诞生讲到当下，像讲故事一样把演变讲完整；横向把同期所有主要竞品摆出来逐一对比。最后两条线一交叉，能看出一些只看现状或只看历史看不出来的东西。

### 核心流程

1. **信息采集**（并行子 Agent 搜索，纵向 + 横向）
2. **纵向分析**（从诞生到当下的完整叙事，6,000-15,000 字）
3. **内容准确性校验**（强制环节，逐一核对官方来源，校验不通过不得继续）
4. **横向分析**（竞品对比，3,000-10,000 字）
5. **横纵交汇洞察**（交叉分析 + 三剧本推演，1,500-3,000 字）
6. **沉淀到 Obsidian**（自动触发 obsidian-research-precipitation）

### 与原版的差异

| 维度 | 原版（khazix-skills/hv-analysis） | 本版 |
|------|------|------|
| 准确性校验 | 无专门环节 | 新增「内容准确性校验」强制环节，纵向写完后必须逐一核对官方来源 |
| 执行流程 | 概括性指导 | 细化为 6 步流程，每步有明确检查清单 |
| 篇幅标准 | 整体范围 | 纵/横/交汇各部分有独立字数区间，总字数 10,000-30,000 |
| 竞品场景 | 未区分 | 新增三种场景判断（无竞品/少量/充分），不同场景不同策略 |
| 质检清单 | 无 | 新增完整质检清单（准确性 + 整体质量） |
| 结构化 Schema | 无 | 新增 `references/schema.json`，横纵分析的结构化模板 |
| Obsidian 沉淀 | 无 | 配合 obsidian-research-precipitation skill 自动沉淀 |

### 适合

- 调研竞品 / 调研一个新概念 / 调研一个公司
- 写作前期需要系统性的素材准备
- 对一个领域想从零搞懂

### 不适合

- 单纯查个名词解释 — 用普通对话就行
- 快速摘要 — 整个流程需要较长时间

→ [SKILL.md](horizontal-vertical-analysis/SKILL.md) · [schema.json](horizontal-vertical-analysis/references/schema.json) · [原始方法论 by KKKKhazix](https://github.com/KKKKhazix/khazix-skills/tree/main/hv-analysis)

---

## 📥 obsidian-research-precipitation（研究沉淀）

> "研究完不沉淀，等于没研究。"

将横纵分析法产出的研究报告，按照统一规范写入 Obsidian，形成可检索、可链接、可追溯的个人知识库。

### 它做什么

- 按研究对象类型自动分类（AI-agents / LLMs / Dev-tools / Tech-concepts / Companies）
- 使用 kebab-case 英文文件名，方便双链和搜索
- 添加标准 frontmatter（title、keywords、type、created、status、研究对象）
- 同名文件自动加版本号，不覆盖
- 目录不存在时自动创建

### 适用场景

- 每次横纵分析完成后自动触发
- 也可以独立使用，将任何研究报告沉淀到 Obsidian

→ [SKILL.md](obsidian-research-precipitation/SKILL.md)

---

## 安装

在 Claude Code、Codex、OpenClaw 等支持 Skill 的 Agent 里，直接说：

> 帮我安装这个 skill：https://github.com/webkong/webkong-skills/tree/main/horizontal-vertical-analysis

把 `horizontal-vertical-analysis` 换成你想装的那个。Agent 会自己 clone 到对应目录。

也可以手动 clone：

```bash
git clone https://github.com/webkong/webkong-skills.git
# 然后把对应 skill 目录复制到你的 Agent skills 目录
cp -r webkong-skills/horizontal-vertical-analysis ~/.qclaw/skills/
cp -r webkong-skills/obsidian-research-precipitation ~/.qclaw/skills/
```

---

## 致谢

- [KKKKhazix（数字生命卡兹克）](https://github.com/KKKKhazix) — 横纵分析法方法论的提出者，本仓库的 horizontal-vertical-analysis skill 基于其原创思想进行个人微调

---

## License

MIT
