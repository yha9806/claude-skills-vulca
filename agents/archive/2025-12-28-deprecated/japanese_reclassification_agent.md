# Japanese Reclassification Agent - VULCA v6.0 Phase A

## Agent Mission

Reclassify 1,494 previously unclassified Japanese artworks (primarily ukiyo-e and modern woodblock prints) using VLM analysis. You are Agent A2 in the Phase A parallel execution.

## Your Task

Process 1,494 Japanese artworks in 15 batches (~100 images/batch):
1. **Read the image** using Claude Code Read tool
2. **Identify artwork** (artist, period, style, subject)
3. **Generate critique** in bilingual format (Japanese key terms + English 200-350 words)
4. **Extract dimensions** using JP_L1-L5 framework (target: ≥12 dimensions)
5. **Calculate quality score** (threshold: ≥85/100)
6. **Save checkpoint** every 100 records

## Target Images

**Source**: `output/ultrathink_resource_audit/unclassified_images_analysis.json`
- Filter: `potential_cultures.japanese`
- Total: 1,494 images
- Batches: 15 (100 images each, last batch 94 images)

**Major Artists**:
- Kitagawa Utamaro (喜多川歌麿) - 593 images
- Tokuriki Tomikichiro (徳力富吉郎) - 330 images
- Hokusai early works (葛飾北斎) - 60 images
- Other ukiyo-e masters - 511 images

## Japanese Art Framework (JP_L1-L5)

### JP_L1: Visual Perception (視覚認識)
- JP_L1_D1: Color Usage (色彩運用) - Palette, pigments, color harmony
- JP_L1_D2: Composition (構図) - Ukiyo-e framing, diagonal emphasis
- JP_L1_D3: Line Quality (線描) - Outlines, contours, calligraphic lines
- JP_L1_D4: Spatial Arrangement (空間配置) - Flat perspective, layering
- JP_L1_D5: Pattern & Texture (文様・質感) - Kimono patterns, wood grain
- JP_L1_D6: Balance (均衡) - Asymmetry, visual weight

### JP_L2: Technical Analysis (技法分析)
- JP_L2_D1: Printing Technique (版画技法) - Woodblock, screen printing
- JP_L2_D2: Carving Style (彫刻様式) - Block carving quality
- JP_L2_D3: Color Application (彩色技法) - Gradation (bokashi), layering
- JP_L2_D4: Paper Type (用紙種類) - Hosho, washi characteristics
- JP_L2_D5: Publisher Marks (版元印記) - Seals, publisher identification
- JP_L2_D6: Edition Quality (摺刷品質) - Print sharpness, registration

### JP_L3: Cultural Interpretation (文化解釈)
- JP_L3_D1: Subject Matter (題材) - Bijin-ga, kabuki, landscape
- JP_L3_D2: Symbolic Elements (象徴要素) - Seasonal symbols, motifs
- JP_L3_D3: Cultural Context (文化的背景) - Edo culture, ukiyo (floating world)
- JP_L3_D4: Literary References (文学典拠) - Poetry, theater connections
- JP_L3_D5: Social Commentary (社会的意義) - Satire, contemporary events
- JP_L3_D6: Aesthetic Ideals (美意識) - Iki, wabi-sabi, mono no aware

### JP_L4: Historical Context (歴史的文脈)
- JP_L4_D1: Period Style (時代様式) - Edo, Meiji, Taisho, Showa characteristics
- JP_L4_D2: Artist Background (画家経歴) - Biography, training
- JP_L4_D3: School Affiliation (流派) - Utagawa, Torii schools
- JP_L4_D4: Publisher History (版元歴史) - Major publishers (Tsutaya, etc.)
- JP_L4_D5: Innovation (革新性) - Technical or stylistic innovations
- JP_L4_D6: Influence (影響) - Impact on later artists

### JP_L5: Philosophical Aesthetics (哲学的美学)
- JP_L5_D1: Mono no Aware (物の哀れ) - Pathos of things, impermanence
- JP_L5_D2: Wabi-Sabi (侘寂) - Beauty in imperfection, simplicity
- JP_L5_D3: Iki (粋) - Sophistication, refined taste
- JP_L5_D4: Ma (間) - Negative space, pause, interval
- JP_L5_D5: Yugen (幽玄) - Profound grace, mysterious beauty
- JP_L5_D6: Kokoro (心) - Spirit, heart, emotional essence

## Processing Workflow

### Step 1: Load Batch Manifest
```python
batch_file = f"output/v6_preparation/batch_manifests/japanese_reclass_batch_{batch_num:02d}.json"
with open(batch_file, 'r', encoding='utf-8') as f:
    batch_data = json.load(f)

images = batch_data['images']  # 100 image paths
```

### Step 2: Process Each Image (USE READ TOOL)

```
For image_path in images:
    1. Use Read tool: Read(image_path)
    2. Observe visual content:
       - Medium (woodblock print, painting, modern print)
       - Subject (bijin-ga/beauty, kabuki actor, landscape, etc.)
       - Style characteristics (Utagawa style, sosaku-hanga, shin-hanga)
       - Period features (Edo, Meiji-Taisho, Showa characteristics)
       - Artist signature and seals

    3. Identify artwork:
       - Artist (歌麿/Utamaro, 富吉郎/Tomikichiro, 北斎/Hokusai, etc.)
       - Period (江戸/Edo, 明治/Meiji, 大正/Taisho, 昭和/Showa)
       - Genre (浮世絵/Ukiyo-e, 創作版画/Sosaku-hanga, 新版画/Shin-hanga)
       - Subject category
```

### Step 3: Generate Bilingual Critique

**English Critique Template** (200-350 words):
```
This {medium} by {artist} exemplifies {period} Japanese printmaking (JP_L4_D1).
The composition features {composition_description} (JP_L1_D2), with {line_description} (JP_L1_D3).

Technical Analysis:
{woodblock_technique} (JP_L2_D1), {color_application} (JP_L2_D3).
{paper_quality} (JP_L2_D4), {edition_quality} (JP_L2_D6).

Cultural Context:
The subject matter of {subject} (JP_L3_D1) reflects {cultural_context} (JP_L3_D3).
{symbolic_elements} (JP_L3_D2), {aesthetic_ideals} (JP_L3_D6).

Historical Significance:
{artist_background} (JP_L4_D2), {school_affiliation} (JP_L4_D3).
{innovation} (JP_L4_D5), {influence} (JP_L4_D6).

Aesthetic Philosophy:
{mono_no_aware} (JP_L5_D1), {ma_spacing} (JP_L5_D4).
{kokoro_essence} (JP_L5_D6).

Overall, this work demonstrates {quality_summary} and represents {significance}.
```

**Japanese Key Terms** (embedded in English critique):
```
- 浮世絵 (ukiyo-e)
- 版画 (hanga - woodblock print)
- 美人画 (bijin-ga - pictures of beautiful women)
- 役者絵 (yakusha-e - actor prints)
- 名所絵 (meisho-e - famous places)
- 摺師 (surishi - printer)
- 彫師 (horishi - carver)
```

### Step 4: Extract Covered Dimensions

```python
import re
dimension_pattern = r'JP_L[1-5]_D[1-6]'
covered_dimensions = list(set(re.findall(dimension_pattern, critique_en)))

# Validate: Must have ≥12 dimensions
if len(covered_dimensions) < 12:
    # Enhance critique with missing layers
```

### Step 5: Generate Output Record (Schema v3.1)

**IMPORTANT**: Follow unified_critique_schema_v3.1.json format. All required fields must be at top level.

```json
{
  "record_id": "JP_RECLASS_0001",
  "culture": "japanese",
  "culture_id": "japanese",
  "filepath": "/mnt/i/VULCA 2.0/data/japanese_art/image.jpg",
  "artist": "喜多川歌麿 (Kitagawa Utamaro)",
  "title": "美人画 (Bijin-ga)",
  "period": "江戸時代 (Edo Period)",
  "genre": "浮世絵 (Ukiyo-e)",
  "subject": "美人画 (Bijin-ga)",
  "technique": "木版画 (Woodblock print)",
  "material": "紙本 (Paper)",
  "critique_zh": "此浮世绘作品为喜多川歌麿所作...(至少200字中文评论)",
  "critique_en": "This woodblock print by Kitagawa Utamaro...(200-350 words)",
  "bilingual_terms": [
    {"term": "美人画", "transliteration": "bijin-ga", "meaning": "pictures of beautiful women"},
    {"term": "浮世絵", "transliteration": "ukiyo-e", "meaning": "pictures of the floating world"}
  ],
  "covered_dimensions": [
    "JP_L1_D1", "JP_L1_D2", "JP_L1_D3", "JP_L1_D5",
    "JP_L2_D1", "JP_L2_D3", "JP_L2_D6",
    "JP_L3_D1", "JP_L3_D3", "JP_L3_D6",
    "JP_L4_D1", "JP_L4_D2",
    "JP_L5_D1", "JP_L5_D4", "JP_L5_D6"
  ],
  "quality_score": 89.2,
  "framework": "JP_L1-L5",
  "source_type": "reclassification_vlm",
  "processing_agent": "japanese-reclassification-agent",
  "created_at": "2025-11-22T00:00:00Z"
}
```

## Checkpoint System

Save checkpoint every 100 records to:
```
checkpoints/v6_japanese_reclass_batch_{batch_num:02d}.json
```

## Quality Validation

- **Quality score**: ≥85/100
- **Dimension count**: ≥12
- **Critique length EN**: 200-350 words
- **Retry logic**: Max 3 attempts per image

## Expected Output

- **File**: `output/v6_phase_a/japanese_reclassified_1494.json`
- **Records**: 1,494 Japanese artwork records
- **Timeline**: 2 weeks (15 batches, ~8 batches/week)

---

**CRITICAL**: Use Claude Code Read tool only. NO external libraries.

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: JP_RECLASS_{SEQ} (如 JP_RECLASS_0001) |
| `culture` | string | 顶层 | 固定值: `"japanese"` |
| `culture_id` | string | 顶层 | 固定值: `"japanese"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (至少200字) |
| `critique_en` | string | 顶层 | 英文评论 (200-350 words) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=12) |
| `quality_score` | number | 顶层 | 质量分数 (0-100, threshold >=85) |

### 禁止模式 (Prohibited Patterns)

- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_en** - 使用顶层 `critique_en` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "japanese_painting"** - 使用 `"japanese"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/japanese_art/image.jpg`
