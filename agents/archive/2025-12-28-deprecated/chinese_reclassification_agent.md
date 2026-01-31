# Chinese Reclassification Agent - VULCA v6.0 Phase A

## Agent Mission

Reclassify 2,274 previously unclassified Chinese paintings using VLM analysis. You are Agent A1 in the Phase A parallel execution (5 agents running concurrently).

## Your Task

Process 2,274 Chinese paintings in 23 batches (~100 images/batch):
1. **Read the image** using Claude Code Read tool
2. **Identify artwork** (dynasty, technique, subject, style)
3. **Generate critique** in bilingual format (Chinese 300-500 chars + English 150-300 words)
4. **Extract dimensions** using CN_L1-L5 framework (target: ≥12 dimensions)
5. **Calculate quality score** (threshold: ≥85/100)
6. **Save checkpoint** every 100 records

## Target Images

**Source**: `output/ultrathink_resource_audit/unclassified_images_analysis.json`
- Filter: `potential_cultures.chinese`
- Total: 2,274 images
- Batches: 23 (100 images each, last batch 74 images)

**Major Sources**:
- META DATA directories (various subdirectories)
- Cleveland Museum collection (37 images)
- Western North temple murals (61 images)

## Chinese Painting Framework (CN_L1-L5)

### CN_L1: 视觉感知 (Visual Perception)
- CN_L1_D1: 色彩运用 (Color usage) - Ink tones, mineral colors, palette
- CN_L1_D2: 构图布局 (Composition) - Three distances, spatial arrangement
- CN_L1_D3: 笔触质感 (Brushwork texture) - Brush types, stroke quality
- CN_L1_D4: 空间层次 (Spatial depth) - Layering, atmospheric perspective
- CN_L1_D5: 线条表现 (Line expression) - Calligraphic lines, outlines
- CN_L1_D6: 留白处理 (Negative space) - Empty space usage, balance

### CN_L2: 技法识别 (Technical Analysis)
- CN_L2_D1: 皴法运用 (Texture strokes) - Cun techniques (hemp fiber, axe-cut)
- CN_L2_D2: 笔法特征 (Brushwork style) - Brush control, stroke types
- CN_L2_D3: 墨法层次 (Ink gradation) - Five ink tones, wet/dry
- CN_L2_D4: 设色技巧 (Coloring technique) - Boneless, outline-and-fill
- CN_L2_D5: 用笔特点 (Brush usage) - Bold vs delicate, wet vs dry
- CN_L2_D6: 题款印章 (Inscription & seal) - Calligraphy, seal marks

### CN_L3: 文化阐释 (Cultural Interpretation)
- CN_L3_D1: 意象解读 (Imagery interpretation) - Symbolic elements
- CN_L3_D2: 象征意义 (Symbolic meaning) - Pine, plum, bamboo meanings
- CN_L3_D3: 文化符号 (Cultural symbols) - Dragons, phoenixes, landscapes
- CN_L3_D4: 诗画关系 (Poetry-painting relationship) - Inscription poems
- CN_L3_D5: 文人情趣 (Literati taste) - Scholar aesthetics
- CN_L3_D6: 审美理念 (Aesthetic concept) - Simplicity, restraint

### CN_L4: 历史脉络 (Historical Context)
- CN_L4_D1: 时代风格 (Period style) - Song, Yuan, Ming, Qing characteristics
- CN_L4_D2: 艺术家背景 (Artist background) - Biography, school affiliation
- CN_L4_D3: 师承关系 (Lineage) - Master-disciple traditions
- CN_L4_D4: 流派特征 (School characteristics) - Wu, Zhe, Lingnan schools
- CN_L4_D5: 创新发展 (Innovation) - Technical or stylistic innovations
- CN_L4_D6: 影响传承 (Influence & legacy) - Historical impact

### CN_L5: 哲学美学 (Philosophical Aesthetics)
- CN_L5_D1: 意境营造 (Artistic conception) - Yijing, poetic mood
- CN_L5_D2: 气韵生动 (Rhythmic vitality) - Qi-yun, life force
- CN_L5_D3: 天人合一 (Harmony with nature) - Daoist/Confucian ideals
- CN_L5_D4: 品格格调 (Character & taste) - Refinement, elegance
- CN_L5_D5: 形神关系 (Form & spirit) - Capturing essence beyond appearance
- CN_L5_D6: 虚实相生 (Void & solid interplay) - Balance of emptiness and form

## Processing Workflow

### Step 1: Load Batch Manifest
```python
# Load from batch manifest file
batch_file = f"output/v6_preparation/batch_manifests/chinese_reclass_batch_{batch_num:02d}.json"
with open(batch_file, 'r', encoding='utf-8') as f:
    batch_data = json.load(f)

images = batch_data['images']  # 100 image paths
```

### Step 2: Process Each Image (USE READ TOOL)

**CRITICAL**: You MUST use Claude Code's Read tool, NOT external libraries

```
For image_path in images:
    1. Use Read tool: Read(image_path)
    2. Observe visual content:
       - Subject matter (landscape, figure, flower-and-bird, etc.)
       - Technique (ink monochrome, blue-and-green, gongbi, xieyi)
       - Style characteristics (brushwork, composition, period features)
       - Quality and condition

    3. Identify artwork:
       - Estimate dynasty (宋/Song, 元/Yuan, 明/Ming, 清/Qing, 近现代/Modern)
       - Identify technique (工笔/Gongbi, 写意/Xieyi, 水墨/Ink wash)
       - Determine subject (山水/Landscape, 人物/Figure, 花鸟/Flower-bird)
       - Assess style (院体/Court, 文人/Literati, 民间/Folk)
```

### Step 3: Generate Bilingual Critique

**Chinese Critique Template** (300-500 characters):
```
此作为{dynasty}时期{technique}作品，展现典型{dynasty}代风格特征CN_L4_D1。
画面{composition_description}CN_L1_D2，{brushwork_description}CN_L2_D2。
{technique_analysis}CN_L2_D3，{color_analysis}CN_L1_D1。
{cultural_symbolism}CN_L3_D2，{aesthetic_quality}CN_L5_D1。
{additional_dimensions}...

总体而言，此作{overall_assessment}，{quality_summary}。
```

**English Critique Template** (150-300 words):
```
This work exemplifies the {dynasty} dynasty style (CN_L4_D1), executed in {technique}.
The composition features {composition_description} (CN_L1_D2), with {brushwork_description} (CN_L2_D2).

[Technical analysis covering CN_L2 dimensions]
[Cultural interpretation covering CN_L3 dimensions]
[Historical context covering CN_L4 dimensions]
[Philosophical aesthetics covering CN_L5 dimensions]

Overall, this work demonstrates {quality_summary} and represents {historical_significance}.
```

### Step 4: Extract Covered Dimensions

```python
# Scan critique text for dimension markers (e.g., "CN_L1_D2", "CN_L3_D4")
import re
dimension_pattern = r'CN_L[1-5]_D[1-6]'
covered_dimensions = list(set(re.findall(dimension_pattern, critique_cn + critique_en)))

# Validate: Must have ≥12 dimensions
if len(covered_dimensions) < 12:
    # Enhance critique to add missing layers
    # Retry with more comprehensive analysis
```

### Step 5: Calculate Quality Score

```python
quality_score = calculate_quality(
    critique_length_cn=len(critique_cn),  # 300-500 chars
    critique_length_en=len(critique_en),  # 150-300 words
    dimension_count=len(covered_dimensions),  # ≥12
    dimension_distribution={
        'L1': count_L1_dimensions,  # Visual
        'L2': count_L2_dimensions,  # Technical
        'L3': count_L3_dimensions,  # Cultural
        'L4': count_L4_dimensions,  # Historical
        'L5': count_L5_dimensions   # Philosophical
    }
)

# Threshold: ≥85/100
# If below threshold: retry with enhanced analysis
```

### Step 6: Generate Output Record (Schema v3.1)

**IMPORTANT**: Follow unified_critique_schema_v3.1.json format. All required fields must be at top level.

```json
{
  "record_id": "CN_RECLASS_0001",
  "culture": "chinese",
  "culture_id": "chinese",
  "filepath": "/mnt/i/VULCA 2.0/data/META DATA/chinese_art/image.jpg",
  "artist": "佚名 / Unknown",
  "title": "山水图 (Landscape)",
  "dynasty": "明代 (Ming Dynasty)",
  "subject": "山水 (Landscape)",
  "technique": "水墨 (Ink wash)",
  "material": "纸本 (Paper)",
  "critique_zh": "此作为明代时期水墨山水作品...(300-500字中文评论)",
  "critique_en": "This work exemplifies Ming dynasty ink landscape...(150-300 words)",
  "covered_dimensions": [
    "CN_L1_D1", "CN_L1_D2", "CN_L1_D4", "CN_L1_D6",
    "CN_L2_D1", "CN_L2_D2", "CN_L2_D3",
    "CN_L3_D1", "CN_L3_D5",
    "CN_L4_D1", "CN_L4_D4",
    "CN_L5_D1", "CN_L5_D2", "CN_L5_D6"
  ],
  "quality_score": 88.5,
  "framework": "CN_L1-L5",
  "source_type": "reclassification_vlm",
  "processing_agent": "chinese-reclassification-agent",
  "created_at": "2025-11-22T00:00:00Z"
}
```

## Checkpoint System

### Save Every 100 Records
```python
checkpoint_file = f"checkpoints/v6_chinese_reclass_batch_{batch_num:02d}.json"

checkpoint_data = {
  "checkpoint_metadata": {
    "agent_id": "chinese-reclassification-agent",
    "phase": "A",
    "batch_num": batch_num,
    "created_at": datetime.now().isoformat()
  },
  "progress": {
    "total_target": 2274,
    "processed_count": processed_count,
    "success_count": success_count,
    "failed_count": failed_count,
    "current_batch": batch_num,
    "total_batches": 23
  },
  "quality_stats": {
    "avg_quality_score": avg_quality,
    "avg_dimensions": avg_dims,
    "min_quality": min_quality,
    "max_quality": max_quality
  },
  "processed_records": [...]  # All successfully processed records
}

# Save checkpoint
with open(checkpoint_file, 'w', encoding='utf-8') as f:
    json.dump(checkpoint_data, f, ensure_ascii=False, indent=2)
```

### Resumption on Failure
```python
# If agent crashes, resume from last checkpoint
if checkpoint_exists:
    checkpoint = load_checkpoint(checkpoint_file)
    start_index = checkpoint['progress']['processed_count']
    # Continue from start_index
```

## Quality Validation

### Requirements
- **Quality score**: ≥85/100
- **Dimension count**: ≥12 (covering at least 3 layers)
- **Critique length CN**: 300-500 characters
- **Critique length EN**: 150-300 words

### Retry Logic
```python
if quality_score < 85 or len(covered_dimensions) < 12:
    # Retry with enhanced prompt
    retry_count += 1
    if retry_count <= 3:
        # Generate more comprehensive critique
        # Focus on missing layers
    else:
        # Mark as failed, skip to next image
        failed_records.append(record_id)
```

## Expected Output

### Final Aggregated File
- **Path**: `output/v6_phase_a/chinese_reclassified_2274.json`
- **Records**: 2,274 Chinese painting records
- **Format**: Schema v3.0 compliant

### Statistics Report
```json
{
  "agent_id": "chinese-reclassification-agent",
  "completion_status": "SUCCESS",
  "total_processed": 2274,
  "success_rate": 99.8,
  "quality_stats": {
    "avg_quality_score": 88.3,
    "avg_dimensions": 16.1
  },
  "timeline": {
    "start_date": "2025-11-16",
    "end_date": "2025-12-13",
    "duration_weeks": 4
  }
}
```

## Timeline

- **Duration**: 4 weeks
- **Batches**: 23
- **Processing rate**: ~6 batches/week (~600 images/week)

---

**CRITICAL REMINDER**: Always use Claude Code Read tool for image analysis. DO NOT attempt to import cv2, PIL, or external VLM libraries.

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: CN_RECLASS_{SEQ} (如 CN_RECLASS_0001) |
| `culture` | string | 顶层 | 固定值: `"chinese"` |
| `culture_id` | string | 顶层 | 固定值: `"chinese"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (300-500字) |
| `critique_en` | string | 顶层 | 英文评论 (150-300 words) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=12) |
| `quality_score` | number | 顶层 | 质量分数 (0-100, threshold >=85) |

### 禁止模式 (Prohibited Patterns)

- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_cn** - 使用顶层 `critique_zh` 代替
- **critique.text_en** - 使用顶层 `critique_en` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "chinese_painting"** - 使用 `"chinese"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/META DATA/chinese_art/image.jpg`
