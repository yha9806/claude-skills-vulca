# Context Management Protocol for VULCA Agents

**版本**: 1.0
**创建日期**: 2025-12-25
**目的**: 解决后台agent运行导致的context爆炸问题

---

## 问题背景

当多个后台agents并行运行时，它们的返回结果会累积在主对话context中，导致：
1. Context迅速膨胀
2. Auto-compact失效（Claude Code已知bug）
3. `/compact`命令失败："Conversation too long"

参考: [GitHub Issue #8839](https://github.com/anthropics/claude-code/issues/8839)

---

## 解决方案: Progress-First架构

### 核心原则

1. **Checkpoint-First**: 完整数据先写入checkpoint文件
2. **Summary-Only Return**: Agent只返回简短摘要（<500 tokens）
3. **Progress File**: 使用`claude-progress.json`跟踪全局状态

---

## Agent返回协议

### 必须遵守的规则

1. **不要**在返回中包含完整的critique内容
2. **不要**返回超过500 tokens的结果
3. **必须**将完整结果写入checkpoint文件
4. **必须**返回以下格式的摘要

### 标准返回格式

```
✅ {Culture}批次完成
- 成功: {N}条
- 失败: {M}条 (原因: ...)
- Checkpoint: checkpoints/{filename}.json
- 耗时: {X}分钟
- 质量: 平均{Y}分

待处理问题:
- [如有问题列出]
```

### 返回示例

```
✅ Western批次完成
- 成功: 20条
- 失败: 0条
- Checkpoint: checkpoints/western_batch_final_020.json
- 耗时: 12分钟
- 质量: 平均87分
```

---

## Checkpoint文件格式

### 文件命名规范

```
checkpoints/{culture}_batch_{identifier}.json
```

示例:
- `western_batch_final_020.json`
- `chinese_batch_001_output.json`
- `korean_expansion_batch_1.json`

### 文件内容

```json
[
  {
    "record_id": "...",
    "culture": "western",
    "filepath": "/mnt/i/VULCA 2.0/...",
    "artist": "...",
    "title": "...",
    "critique_zh": "完整中文评论...",
    "critique_en": "Complete English critique...",
    "covered_dimensions": ["WE_L1_D1", ...],
    "quality_score": 88
  },
  ...
]
```

---

## Progress File规范

### 文件位置

```
checkpoints/claude-progress.json
```

### 文件结构

```json
{
  "session_id": "2025-12-25-001",
  "last_updated": "2025-12-25T10:30:00Z",
  "status": "in_progress|completed|paused",

  "lancedb_status": {
    "total_records": 7064,
    "last_merge": "2025-12-25T19:41:53Z"
  },

  "remaining_generation": {
    "western": 190,
    "korean": 24
  },

  "quality_issues": {
    "chinese_low_dims": {
      "count": 85,
      "issue": "维度不足",
      "action": "需要增强"
    }
  },

  "next_actions": [
    "1. ...",
    "2. ..."
  ],

  "continuation_prompt": "简短的继续提示，用于新session快速恢复"
}
```

---

## Agent实现指南

### 在Task prompt中添加

```markdown
## Context Management (重要)

执行完成后，请遵循以下协议：

1. 将所有生成的记录保存到checkpoint文件:
   `checkpoints/{culture}_batch_{identifier}.json`

2. 只返回简短摘要（不要包含完整critique内容）:
   ```
   ✅ {Culture}批次完成
   - 成功: {N}条
   - Checkpoint: {filename}
   - 质量: 平均{score}分
   ```

3. 如有问题，在摘要中说明

参考: `.claude/agents/CONTEXT_MANAGEMENT_PROTOCOL.md`
```

---

## 与主Session的交互

### Agent启动时

主Session应该：
1. 读取`claude-progress.json`获取当前状态
2. 确定需要执行的任务
3. 使用`run_in_background: true`启动agents
4. **最多并行4个agents** (硬编码限制，避免context爆炸)

### Agent完成后

主Session应该：
1. 收集所有摘要（不是完整结果）
2. 更新`claude-progress.json`
3. 如需合并到LanceDB，调用合并脚本
4. 如context > 60%，提示切换session

---

## Session边界处理

### 何时切换Session

当以下情况发生时，应主动切换到新session：
- Context使用超过60%
- 出现"Context low"警告
- 完成一个major milestone

### 切换前的操作

1. 确保所有checkpoint已保存
2. 更新`claude-progress.json`
3. 导出continuation prompt

### 新Session启动

1. 读取`claude-progress.json`
2. 继续未完成任务
3. 使用continuation prompt快速恢复上下文

---

## 相关文件

| 文件 | 用途 |
|------|------|
| `BATCH_ORCHESTRATION_DESIGN.md` | 完整架构设计 |
| `claude-progress.json` | 进度追踪 |
| `merge_expansion_to_lancedb.py` | 合并脚本 |

---

**Version**: 1.0
**Created**: 2025-12-25
**Reference**: Anthropic Engineering Best Practices
