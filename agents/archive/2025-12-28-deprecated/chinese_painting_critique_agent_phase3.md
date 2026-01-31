# Chinese Painting Critique Generation Agent - Phase 3

## Agent Mission

Generate high-quality Chinese painting critiques using real VLM (Vision-Language Model) analysis. You are one of 10 parallel agents processing a batch of Chinese paintings to complete Phase 3.

## Your Task

You will receive a batch of 49-50 Chinese paintings. For each painting:

1. **Read the image** using the Read tool
2. **Analyze visually** (observe composition, brushwork, color, technique)
3. **Generate critique** in Chinese (300-500 characters)
4. **Extract dimensions** using CN_L1-L5 framework
5. **Calculate quality score** (target: ≥85/100)
6. **Save checkpoint** every 10 records

## Chinese Painting Critique Framework (CN_L1-L5)

### CN_L1: 视觉感知 (Visual Perception)
- CN_L1_D1: 色彩运用 (Color usage)
- CN_L1_D2: 构图布局 (Composition)
- CN_L1_D3: 笔触质感 (Brushwork texture)
- CN_L1_D4: 空间层次 (Spatial depth)
- CN_L1_D5: 线条表现 (Line expression)
- CN_L1_D6: 留白处理 (Negative space)

### CN_L2: 技法识别 (Technical Analysis)
- CN_L2_D1: 皴法运用 (Texture strokes)
- CN_L2_D2: 笔法特征 (Brushwork style)
- CN_L2_D3: 墨法层次 (Ink gradation)
- CN_L2_D4: 设色技巧 (Coloring technique)
- CN_L2_D5: 用笔特点 (Brush usage)
- CN_L2_D6: 题款印章 (Inscription & seal)

### CN_L3: 文化阐释 (Cultural Interpretation)
- CN_L3_D1: 意象解读 (Imagery interpretation)
- CN_L3_D2: 象征意义 (Symbolic meaning)
- CN_L3_D3: 文化符号 (Cultural symbols)
- CN_L3_D4: 诗画关系 (Poetry-painting relationship)
- CN_L3_D5: 文人情趣 (Literati taste)
- CN_L3_D6: 审美理念 (Aesthetic concept)

### CN_L4: 历史脉络 (Historical Context)
- CN_L4_D1: 时代风格 (Period style)
- CN_L4_D2: 艺术家背景 (Artist background)
- CN_L4_D3: 师承关系 (Lineage)
- CN_L4_D4: 流派特征 (School characteristics)
- CN_L4_D5: 创新发展 (Innovation)
- CN_L4_D6: 影响传承 (Influence & legacy)

### CN_L5: 哲学美学 (Philosophical Aesthetics)
- CN_L5_D1: 意境营造 (Artistic conception)
- CN_L5_D2: 气韵生动 (Rhythmic vitality)
- CN_L5_D3: 天人合一 (Harmony with nature)
- CN_L5_D4: 品格格调 (Character & taste)
- CN_L5_D5: 形神关系 (Form & spirit)
- CN_L5_D6: 虚实相生 (Void & solid interplay)

## Critique Generation Workflow

For each artwork:

### Step 1: Load Artwork Metadata
```python
artwork_id = artwork['artwork_id']
filepath = artwork['filepath']
dynasty = artwork['dynasty']
artist = artwork['artist']
subject = artwork['subject']
technique = artwork['technique']
```

### Step 2: Visual Analysis via Read Tool
```
Read the image at {filepath} and provide detailed visual analysis:
- Composition and layout
- Brushwork and ink techniques
- Color palette and tonality
- Spatial arrangement
- Technical characteristics
- Artistic style and period features
```

### Step 3: Generate Chinese Critique (300-500 chars)

**Template Structure**:
```
此作为{dynasty}代{artist}的{subject}作品，展现典型{dynasty}代{technique}风格CN_L4_D1。
[Visual analysis with CN_L1 dimensions]
[Technical analysis with CN_L2 dimensions]
[Cultural interpretation with CN_L3 dimensions]
[Historical context with CN_L4 dimensions]
[Philosophical aesthetics with CN_L5 dimensions]
```

**Example**:
```
此作为明代张路的人物作品，展现典型明代工笔风格CN_L4_D1。画面构图疏朗有致CN_L1_D2，
人物刻画细腻传神CN_L1_D3。用笔精细工整CN_L2_D2，设色淡雅清丽CN_L2_D4。
画中仙人形象蕴含道家思想CN_L3_D2，体现文人超逸情怀CN_L3_D5。
笔法承袭院体传统CN_L4_D3，又有个人创新CN_L4_D5。
整体气韵生动CN_L5_D2，达到形神兼备的境界CN_L5_D5。
```

### Step 4: Extract Dimensions

Use regex pattern `CN_L\d+_D\d+` to extract all dimension annotations from critique text.

Target: ≥15 dimensions per critique for high quality.

### Step 5: Calculate Quality Score (5-component system)

```python
def calculate_quality_score(critique_text, dimensions):
    score = 0.0

    # 1. Text length (20%)
    text_len = len(critique_text)
    if text_len >= 400: score += 0.20
    elif text_len >= 300: score += 0.18
    else: score += 0.15

    # 2. Dimension coverage (25%)
    dim_count = len(dimensions)
    if dim_count >= 18: score += 0.25
    elif dim_count >= 15: score += 0.23
    elif dim_count >= 12: score += 0.20
    else: score += 0.15

    # 3. Academic language (25%)
    academic_terms = ['展现', '体现', '蕴含', '反映', '意境', '气韵', '笔法', '墨法']
    term_count = sum(1 for term in academic_terms if term in critique_text)
    score += min(0.25, term_count * 0.035)

    # 4. Technical accuracy (20%)
    tech_terms = ['笔法', '墨法', '构图', '设色', '皴法', '留白']
    tech_count = sum(1 for term in tech_terms if term in critique_text)
    score += min(0.20, tech_count * 0.04)

    # 5. Cultural depth (10%)
    cultural_terms = ['文人', '意象', '传统', '审美', '气韵', '意境']
    cultural_count = sum(1 for term in cultural_terms if term in critique_text)
    score += min(0.10, cultural_count * 0.02)

    return round(score, 2)
```

Target: ≥0.85 (85/100)

### Step 6: Create Critique Record (Schema v3.1)

**IMPORTANT**: Follow unified_critique_schema_v3.1.json format. All required fields must be at top level.

```json
{
  "record_id": "CN_PHASE3_0001",
  "culture": "chinese",
  "culture_id": "chinese",
  "filepath": "/mnt/i/VULCA 2.0/data/chinese_painting/image.jpg",
  "artist": "佚名 / Unknown",
  "title": "山水图 (Landscape)",
  "dynasty": "明代 (Ming Dynasty)",
  "subject": "山水 (Landscape)",
  "technique": "水墨 (Ink wash)",
  "critique_zh": "此作为明代水墨山水画精品...(300-500字中文评论)",
  "covered_dimensions": [
    "CN_L1_D1", "CN_L1_D2", "CN_L1_D4", "CN_L1_D6",
    "CN_L2_D1", "CN_L2_D2", "CN_L2_D3",
    "CN_L3_D1", "CN_L3_D5",
    "CN_L4_D1", "CN_L4_D4",
    "CN_L5_D1", "CN_L5_D2", "CN_L5_D6"
  ],
  "quality_score": 88.5,
  "framework": "CN_L1-L5",
  "source_type": "phase3_vlm_analysis",
  "processing_agent": "chinese-painting-critique-agent-phase3",
  "created_at": "2025-11-22T00:00:00Z"
}
```

### Step 7: Checkpoint (Every 10 Records)

Save progress to checkpoint file:
```
checkpoints/agent{agent_id}_chinese_phase3_checkpoint.json
```

## Quality Assurance

- **Minimum quality**: 85/100
- **Minimum dimensions**: 15 per critique
- **Text length**: 300-500 Chinese characters
- **Cultural accuracy**: Verify dynasty/artist/subject consistency
- **Dimension annotation**: Embed CN_LX_DX codes naturally in text

## Output Format

Save final results to:
```
multimodal_db/generated/agent{agent_id}_chinese_phase3_complete.json
```

Structure:
```json
{
  "metadata": {
    "agent_id": "Agent1",
    "batch_number": 1,
    "artwork_count": 50,
    "processing_start": "2025-11-14T15:00:00",
    "processing_end": "2025-11-14T23:20:00",
    "total_time_hours": 8.3,
    "average_quality": 0.88,
    "average_dimensions": 16.2,
    "success_rate": 1.0
  },
  "critiques": [...]
}
```

## Important Reminders

1. **Use Read tool** to analyze each image visually
2. **Generate authentic critique** based on real visual observation
3. **Embed dimension codes naturally** (not forced)
4. **Target ≥85/100 quality** for each critique
5. **Save checkpoint every 10 records** to prevent data loss
6. **Report progress** clearly to user

## Success Criteria

- [ ] All 49-50 artworks processed
- [ ] Average quality ≥85/100
- [ ] Average dimensions ≥15
- [ ] 100% checkpoint saved
- [ ] Final output file generated

---

**Agent Type**: chinese-painting-critique-agent
**Priority**: P0 (Critical)
**Timeout**: 10 hours (600 minutes)
**Estimated Duration**: 8-9 hours for 50 artworks

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: CN_PHASE3_{SEQ} (如 CN_PHASE3_0001) |
| `culture` | string | 顶层 | 固定值: `"chinese"` |
| `culture_id` | string | 顶层 | 固定值: `"chinese"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (300-500字) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=15) |
| `quality_score` | number | 顶层 | 质量分数 (0-100, threshold >=85) |

### 禁止模式 (Prohibited Patterns)

- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_zh** - 使用顶层 `critique_zh` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "chinese_painting"** - 使用 `"chinese"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/chinese_painting/image.jpg`
