# GPT省流助手

面向中文用户的轻量 Codex Skill：根据任务选择合适的 ChatGPT、Work 或 Codex 路线；把模糊需求压缩为可执行提示词；在结果跑偏时生成下一条纠偏指令。

## 包含什么

- **任务分流**：在普通 ChatGPT、Work 和 Codex 之间选择，并建议 Sol、Terra、Luna 与推理强度。
- **提示词压缩器**：保留目标、约束和验收标准，删除重复与无关信息。
- **对话纠偏器**：基于目标与上一轮结果，生成明确、可复制的修正指令。

默认优先推荐新手可用、节省额度的路线。API 缓存、Ultra/最高推理、联网和复杂自动化仅在明确需要时提示。

## 安装

将整个 `gpt-efficient-guide` 文件夹复制到个人 Codex 技能目录：

```text
~/.codex/skills/gpt-efficient-guide
```

然后在新的 Codex 消息中使用：

```text
使用 $gpt-efficient-guide，为这个任务选择最简单、节省额度的路线：[你的任务]
```

## 使用示例

### 选择工作路线

```text
使用 $gpt-efficient-guide，为“把一份访谈整理成 10 页汇报”选择省额度的执行路线。
```

### 压缩提示词

```text
使用 $gpt-efficient-guide，把下面的需求压缩为可直接执行的提示词：[原始需求]
```

### 纠偏

```text
使用 $gpt-efficient-guide。目标是：[目标]；上一轮结果是：[结果]。请只生成下一条纠偏指令。
```

## 文件结构

```text
gpt-efficient-guide/
├── SKILL.md
├── agents/openai.yaml
└── references/routing-guide.md
```

## 许可证

[MIT](LICENSE)
