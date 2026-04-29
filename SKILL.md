---
name: conversation-search
description: Search and retrieve historical conversations from the indexed session archive.
metadata:
  {
    "openclaw": {
      "emoji": "🔍",
      "requires": { "bins": ["rg"] }
    }
  }
---

# conversation-search

检索对话历史存档。支持三种检索模式。

## 触发条件

- 用户问"之前聊过什么"、"找找关于 X 的对话"、"某天聊了什么"
- AGENTS.md 启动检查需要补充历史上下文
- 任何需要查阅历史对话的场景

## 索引位置

```
~/.openclaw/workspace/main/memory/conversation-index/
  plaintext/           — 269 个预提取纯文本
  daily-manifest/      — 14 个日期 manifest
  keyword-index.jsonl  — 倒排索引（38k 关键词，18MB）
```

## 检索模式

### 1. 关键词检索（最常用）

```bash
node memory/conversation-index/src/search.js --query "关键词" [--limit 20] [--format brief]
```

返回相关 session 列表（按相关度排序），包含日期、话题、首条消息。

### 2. 日期概览

```bash
node memory/conversation-index/src/search.js --day 2026-04-24
```

返回某天所有 session 的概览。

### 3. 最近 N 天

```bash
node memory/conversation-index/src/search.js --recent 7
```

返回最近 7 天的对话摘要。

### 4. 单 session 详情

```bash
node memory/conversation-index/src/search.js --session SESSION_ID
```

返回完整对话内容（纯文本格式）。

## 输出格式

- `brief`（默认）：session 概览 + 首条消息
- `full`：session 概览 + ripgrep 高亮片段

## 实现原理

```
用户查询
    │
    ▼ keyword-index.jsonl（倒排）
候选 session_ids（3-5个，按 score 排序）
    │
    ▼ plaintext/*.txt + ripgrep
返回可读内容片段
```

搜索速度：**< 500ms**（keyword-index 过滤后只扫 3-5 个文件）

## 索引更新

| 任务 | 触发 | 内容 |
|------|------|------|
| 增量构建 | 每次 `/new` 后 | 追加新 session 的 plaintext + 更新 manifest |
| 全量重建 | `node build-*.js --all` | 重建全部索引（仅需几分钟） |
