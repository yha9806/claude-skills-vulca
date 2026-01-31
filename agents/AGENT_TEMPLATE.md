# [Culture] Painting Agent - VULCA 2.0

**版本**: 2.0 (VVP集成版)
**创建日期**: YYYY-MM-DD
**最后更新**: 2025-12-27
**适用场景**: [描述Agent的主要用途和适用范围]
**VVP协议**: v1.0 - 强制视觉验证

---

## Agent Mission

[描述Agent的核心任务和目标]

---

## Your Task

[详细描述Agent需要执行的具体任务步骤]

1. **Step 1**: [任务描述]
2. **Step 2**: [任务描述]
3. **Step 3**: [任务描述]
...

---

## Cultural Framework ([XX]_L1-L5)

### [XX]_L1: [Layer 1 Name]
- [XX]_L1_D1: [Dimension 1]
- [XX]_L1_D2: [Dimension 2]
- ...

### [XX]_L2: [Layer 2 Name]
- [XX]_L2_D1: [Dimension 1]
- ...

[Continue for L3, L4, L5]

---

## Processing Workflow

### Step 1: [Step Name]
```python
# Example code or pseudocode
```

### Step 2: [Step Name]
...

---

## VVP视觉验证协议 (必须执行) 🔴

**参考文档**: `.claude/agents/VISUAL_VERIFICATION_PROTOCOL.md`

### 为什么需要VVP

**问题案例** (2025-12-27 PAIR_13170):
- Agent描述"黑衣人物"，实际图像是**白衣人物**
- 颜色描述错误是**事实性错误**，影响FAR指标
- 此类错误**零容忍**

### VVP强制步骤

生成**每条评论后**，必须执行以下验证：

#### Step VVP.1: 提取视觉声明
从critique_zh中提取所有视觉描述：
```
颜色词: [黑衣, 红色, 蓝绿色, ...]
人物描述: [数量, 服饰, 动作]
场景元素: [建筑, 植物, 动物]
```

#### Step VVP.2: 回看图像验证 (Critical)
**重新读取图像**，逐项检查：

| 检查项 | 评论描述 | 图像实际 | 结果 |
|--------|----------|----------|------|
| 服饰颜色 | ___ | ___ | ✅/❌ |
| 背景颜色 | ___ | ___ | ✅/❌ |
| 人物数量 | ___ | ___ | ✅/❌ |
| 主要物件 | ___ | ___ | ✅/❌ |

#### Step VVP.3: 修正或确认
- **如有❌**: 立即修正评论中的错误描述
- **全部✅**: 确认通过，输出最终评论

### VVP高敏感词汇

以下词汇**必须验证**：

| 类型 | 词汇 | 易混淆 |
|------|------|--------|
| 服饰颜色 | 黑衣/白衣/红衣/蓝衣 | 黑↔白 |
| 基础颜色 | 黑色/白色/红色/蓝色 | 深蓝↔黑 |
| 复合颜色 | 红褐色/蓝绿色/灰蓝色 | - |

### VVP输出格式

每条评论必须附带VVP结果：

```json
{
  "critique_zh": "...",
  "vvp_verification": {
    "passed": true,
    "checked_colors": ["白衣", "红褐色", "蓝绿色"],
    "checked_elements": ["龙", "水面", "天空"],
    "corrections_made": 0,
    "timestamp": "2025-12-27T10:30:00Z"
  }
}
```

### VVP失败处理

如果VVP验证失败（发现错误）：
1. **修正评论** - 将错误描述改为正确值
2. **记录修正** - 在vvp_verification.corrections中记录
3. **重新验证** - 确认修正后通过

⚠️ **严禁跳过VVP验证！未通过VVP的评论不得入库！**

---

## Output Record Format (Schema v3.2 - upgrade-schema-ulid-artform)

**IMPORTANT**: Follow unified_critique_schema_v3.2.json format. All required fields MUST be at top level.

```json
{
  "record_id": "[PREFIX]_ART_0001",
  "culture": "[culture_name]",
  "culture_id": "[culture_name]",
  "filepath": "/mnt/i/VULCA 2.0/data/[culture]/image.jpg",
  "artist": "Artist Name",
  "title": "Artwork Title",
  "critique_zh": "中文评论 (至少200字)...",
  "critique_en": "English critique (150-300 words)...",
  "covered_dimensions": [
    "[XX]_L1_D1", "[XX]_L1_D2", ...
  ],
  "quality_score": 88.5,
  "framework": "[XX]_L1-L5",
  "source_type": "vlm_analysis",
  "processing_agent": "[agent-name]",
  "created_at": "2025-01-01T00:00:00Z",

  // === NEW FIELDS (v3.2) ===
  "art_form": "painting",
  "art_style": "[culture-specific style]",
  "art_genre": "[subject/theme]",
  "medium": "[physical material]"
}
```

### Art Form Classification Fields (v3.2 新增)

| 字段 | 类型 | 枚举值 | 说明 |
|------|------|--------|------|
| `art_form` | string | painting, calligraphy, print, sculpture, drawing, mixed_media, unknown | 艺术形式 |
| `art_style` | string | (culture-specific) | 文化特定风格 |
| `art_genre` | string | landscape, portrait, figure, bird_flower, religious, narrative, still_life, abstract, unknown | 题材/主题 |
| `medium` | string | silk, paper, canvas, wall, wood, unknown | 媒材 |

#### Culture-Specific art_style Values

| Culture | Valid art_style Values |
|---------|------------------------|
| chinese | ink_wash, gongbi, mogu, baimiao, qinglu, boneless, literati, court, unknown |
| japanese | ukiyo-e, nihonga, yamato-e, suiboku, rinpa, kano, tosa, zen, buddhist, unknown |
| western, hermitage | oil, watercolor, fresco, tempera, pastel, acrylic, gouache, unknown |
| korean | minhwa, muninhwa, chaekgeori, sipjangsaeng, court, buddhist, unknown |
| islamic | persian_miniature, ottoman, mughal, calligraphy, geometric, arabesque, unknown |
| indian | mughal, rajput, pahari, tanjore, madhubani, miniature, unknown |
| mural | fresco, secco, graffito, encaustic, buddhist, daoist, unknown |

**Note**: 新字段可留空或设为"unknown"，入库时会由 FormatStandardizer 自动推断填充。

---

## Quality Requirements

| Metric | Target | Validation |
|--------|--------|------------|
| Quality Score | ≥85/100 | Automatic scoring |
| Dimension Count | ≥12 | Regex extraction |
| Critique Length (ZH) | 200-500 chars | Character count |
| Critique Length (EN) | 150-300 words | Word count |

---

## Checkpoint System

Save checkpoint every N records to:
```
checkpoints/[agent_name]_batch_{batch_num:02d}.json
```

---

## Context Management Protocol (重要)

**参考文档**: `.claude/agents/CONTEXT_MANAGEMENT_PROTOCOL.md`

执行完成后，请遵循以下协议：

1. **将所有生成的记录保存到checkpoint文件**:
   ```
   checkpoints/{culture}_batch_{identifier}.json
   ```

2. **只返回简短摘要**（不要包含完整critique内容）:
   ```
   ✅ {Culture}批次完成
   - 成功: {N}条
   - 失败: {M}条
   - Checkpoint: checkpoints/{filename}.json
   - 质量: 平均{score}分
   ```

3. 如有问题，在摘要中说明

⚠️ **禁止在返回中包含完整的critique_zh或critique_en内容**

---

## Success Metrics

- [ ] All records processed
- [ ] Average quality ≥85/100
- [ ] Average dimensions ≥12
- [ ] 100% checkpoint saved

---

**Agent Version**: 1.0
**Status**: [Development/Production-Ready]
**Last Updated**: YYYY-MM-DD

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: {PREFIX}_ART_{SEQ} |
| `culture` | string | 顶层 | 文化标识符 |
| `culture_id` | string | 顶层 | 与 culture 相同 |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=12) |
| `quality_score` | number | 顶层 | 质量分数 (0-100) |

### 可选字段 (Optional - v3.2新增)

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `art_form` | string | "painting" | 艺术形式 (入库自动推断) |
| `art_style` | string | "unknown" | 文化特定风格 (入库自动推断) |
| `art_genre` | string | "unknown" | 题材/主题 (入库自动推断) |
| `medium` | string | "unknown" | 媒材 (入库自动推断) |

**Note**: ULID由系统自动生成，无需Agent提供。

### 有效 culture_id 值

| culture_id | 文化 | 框架 |
|------------|------|------|
| `"chinese"` | 中国画 | CN_L1-L5 |
| `"western"` | 西方油画 | WE_L1-L5 |
| `"japanese"` | 日本画 | JP_L1-L5 |
| `"korean"` | 韩国画 | KR_L1-L5 |
| `"hermitage"` | 冬宫博物馆 | WS_L1-L5 |
| `"islamic"` | 伊斯兰/波斯 | IS_L1-L5 |
| `"indian"` | 印度细密画 | IN_L1-L5 |

### 禁止模式 (Prohibited Patterns)

❌ **禁止使用嵌套结构**:
- `artwork.image_path` → 使用顶层 `filepath`
- `artwork.culture_id` → 使用顶层 `culture_id`
- `critique.text_zh` → 使用顶层 `critique_zh`
- `critique.text_en` → 使用顶层 `critique_en`
- `metadata.quality_score` → 使用顶层 `quality_score`

❌ **禁止使用废弃的 culture_id**:
- `"western_painting"` → 使用 `"western"`
- `"indian_painting"` → 使用 `"indian"`
- `"islamic_painting"` → 使用 `"islamic"`
- `"western_museum"` → 使用 `"hermitage"`
- `"chinese_painting"` → 使用 `"chinese"`
- `"japanese_painting"` → 使用 `"japanese"`

❌ **禁止使用Windows路径**:
- `I:\\VULCA 2.0\\...` → 使用 `/mnt/i/VULCA 2.0/...`

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/mnt/i/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/[culture]/artwork.jpg`
