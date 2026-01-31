# VULCA 2.0 Agent定义

**更新日期**: 2025-12-28
**权威流程**: 见 `.claude/BATCH_WORKFLOW.md`

---

## 活跃Agent列表

| Culture | Agent文件 | 维度 | 阈值 |
|---------|-----------|------|------|
| Chinese | `chinese-painting-critique-agent.md` | CN_L1-L5 (30) | ≥21 |
| Western | `western-image-critique-agent.md` | WE_L1-L5 (25) | ≥18 |
| Japanese | `japanese-image-critique-agent.md` | JP_L1-L5 (27) | ≥19 |
| Korean | `korean-painting-critique-agent.md` | KR_L1-L5 (25) | ≥18 |
| Islamic | `islamic-bilingual-agent.md` | IS_L1-L5 (28) | ≥20 |
| Indian | `indian-bilingual-agent-v3.md` | IN_L1-L5 (30) | ≥21 |
| Hermitage | `hermitage-dimension-agent.md` | WS_L1-L5 (30) | ≥21 |
| Mural | `mural-bilingual-agent.md` | MU_L1-L5 (30) | ≥21 |

---

## 辅助Agent

| Agent | 用途 |
|-------|------|
| `chinese-to-english-agent.md` | 中文→英文翻译 |
| `japanese-to-english-agent.md` | 日文评论→英文翻译 |
| `indian-translation-agent.md` | 印度评论翻译 |
| `islamic-translation-agent.md` | 伊斯兰评论翻译 |
| `western-translation-agent.md` | 西方评论翻译 |
| `image-critique-validator-agent.md` | 评论质量验证 |

---

## 协议文档

| 文档 | 用途 |
|------|------|
| `AGENT_TEMPLATE.md` | 新Agent开发模板 |
| `VISUAL_VERIFICATION_PROTOCOL.md` | 图像验证协议 |

---

## Agent调用方式

```python
# 使用Task工具调用
Task(
    subagent_type="western-image-critique-agent",
    prompt="处理 checkpoints/western_batch_001_input.json",
    run_in_background=True
)
```

---

## 所有Agent必须遵循的规则

### 四步验证工作流
1. **图像观察**: 使用Read工具读取图像
2. **联网验证**: 使用WebSearch/WebFetch验证信息
3. **评论生成**: 基于观察+验证生成双语评论
4. **强制验证**: ID匹配、字数、维度、层级完整性

### Context协议
- 只返回<500 tokens摘要
- 完整数据写入checkpoint文件
- 禁止返回完整评论内容

### 质量要求
- 中文评论≥150字
- 英文评论≥50字
- 维度覆盖≥70%
- L1-L5全层级覆盖

详见: `.claude/BATCH_WORKFLOW.md`

---

## 归档文件

过时Agent已移至: `archive/2025-12-28-deprecated/`

包括:
- chinese_painting_critique_agent.md (旧版)
- chinese_painting_critique_agent_phase3.md
- western_painting_agent_v2.0.md (旧版)
- japanese_painting_metadata_agent_v1.2.md (旧版)
- 等共12个文件

---

**Last Updated**: 2025-12-28
