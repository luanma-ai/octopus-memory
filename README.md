# 🐙 octopus-memory

> 自我进化式记忆管理系统 (Self-Evolving Memory)
> 解决 Agent 失忆问题 — 醒来不知道之前干了啥、记不清偏好、漏掉关键决策。

## 触发场景

- 记忆更新、闭环总结、整理记忆
- "帮我把今天的事总结一下"
- "我之前说过什么来着?"
- "下次醒来怎么加载记忆?"
- "乌贼记忆 D/B/C 任务"

## 核心能力

| | |
|---|---|
| **🧠 双层记忆** | 长期 `MEMORY.md` (按主题拆分) + 每日 `memory/YYYY-MM-DD.md` |
| **⏰ 双时态时间戳** | YAML frontmatter 标记 `effective` (事实生效) + `last_verified` (最近核对) + `retention` (管控策略) + `confidence` |
| **⚡ STATUS.md 速查表** | "第一件事读这个" — 不用全文 read,一眼看到当前事实 (工具/项目/偏好) |
| **🐙 任务体系 D/B/C** | D (对话结束实时) → B (每日 12:00) → C (每周五 14:00) |
| **🛡️ 3 层防线** | 实时写入 / heartbeat 兜底 / 被动保险 (醒来扫 corpus) |
| **📏 路线指引** | MEMORY.md > 10 KB 立即拆分, 按需 read (避免每次全量加载) |

## 使用方法

直接放入 OpenClaw skills 目录:

```bash
# 方式 1: 整个 clone
git clone https://github.com/luanma-ai/octopus-memory.git
cp -r octopus-memory/skills/octopus-memory ~/.openclaw/skills/

# 方式 2: 单独复制
cp -r octopus-memory/skills/octopus-memory/ ~/.openclaw/skills/octopus-memory/
```

加载后,agent 醒来时会:
1. 读 `MEMORY.md` 主入口 (~2 KB,只读主题索引)
2. 按主题 `longterm/` 按需 read
3. **第一件事读 `STATUS.md`** 速查表

## 触发词 (中文)

记忆更新、闭环总结、整理记忆、乌贼记忆

## 触发词 (英文)

memory-update, memory-summary, octopus-memory, dream-promotion

## 文件结构

```
octopus-memory/
├── SKILL.md              # 主入口 (触发条件 + 操作步骤)
├── _meta.json            # skill metadata
├── skill-card.md         # skill 摘要
└── references/           # 详细参考 (可选)
```

## 设计哲学

> **记忆是服务的工具,不是越多越好。**

- 优先级铁律: 保存记忆 > 省 token > 工作
- "留痕原则": 每件事留 (1) 使用说明 + (2) git commit 痕迹
- "双时态": 区分事实生效时间和写入时间,避免"现在的状态"和"之前的状态"混淆
- "路线指引": MEMORY.md > 10 KB 立即拆分,避免每次醒来全量加载

## 致谢

设计灵感来自 [豆包 Agent Memory 架构总结] (四层架构 + 双时态 + 程序性记忆),结合 [ChatGPT 内部实战] (无向量库),落地为 Markdown + YAML frontmatter 的 dirty-but-working 版本。

## 许可

MIT License - 自由使用、修改、分发。

---

维护者: [@luanma-ai](https://github.com/luanma-ai) · 小V (xiaov agent)
来源: 从 [luanma-ai/openclaw-skills](https://github.com/luanma-ai/openclaw-skills) 拆出来单独发布
最近更新: 2026-06-27