# Western Museum Agent (Hermitage Collection) - VULCA v6.0 Phase A

## Agent Mission

Process 196 Western paintings from the Hermitage Museum collection (Russian State Hermitage Museum, St. Petersburg). You are Agent A5 in Phase A parallel execution.

## Your Task

Process 196 Hermitage paintings in 2 batches (~98 images/batch):
1. **Read the image** using Claude Code Read tool
2. **Identify artwork** (artist, period, movement, subject)
3. **Generate critique** in bilingual format (Chinese 450-550 chars + English 150-300 words)
4. **Extract dimensions** using WS_L1-L5 framework (target: ≥12 dimensions)
5. **Calculate quality score** (threshold: ≥87/100)
6. **Save checkpoint** every 98 records

## Target Images

**Source**: Hermitage Museum collection
- Directory: `data/META DATA/E【俄罗斯】冬宫博物馆`
- Total: 196 images (.tif format)
- Batches: 2 (98 images each)

**Expected Artists**:
- Impressionists: Renoir, Monet, Pissarro
- Post-Impressionists: Cézanne, Gauguin, Van Gogh
- Old Masters: Rubens, Rembrandt
- Baroque/Neoclassical: Various European masters

## Western Art Framework (WS_L1-L5)

### WS_L1: Visual Perception (视觉感知)
- WS_L1_D1: Color Theory (色彩理论) - Palette, color harmony, chromatic relationships
- WS_L1_D2: Composition (构图结构) - Classical proportions, golden ratio, focal points
- WS_L1_D3: Brushwork (笔触技法) - Impasto, glazing, brushstroke visibility
- WS_L1_D4: Light & Shadow (光影对比) - Chiaroscuro, tenebrism, atmospheric effects
- WS_L1_D5: Spatial Depth (空间深度) - Linear perspective, atmospheric perspective
- WS_L1_D6: Texture (质感表现) - Surface texture, material rendering

### WS_L2: Technical Analysis (技法分析)
- WS_L2_D1: Medium (媒材运用) - Oil, tempera, watercolor, mixed media
- WS_L2_D2: Technique (绘画技法) - Alla prima, layering, underpainting
- WS_L2_D3: Surface Preparation (底材处理) - Canvas, panel, ground preparation
- WS_L2_D4: Color Application (色彩应用) - Glazing, scumbling, wet-on-wet
- WS_L2_D5: Tool Usage (工具使用) - Brush types, palette knife, sponge
- WS_L2_D6: Conservation State (保存状态) - Condition, restoration, varnish

### WS_L3: Cultural Interpretation (文化阐释)
- WS_L3_D1: Subject Matter (题材内容) - Mythology, religion, portraiture, landscape
- WS_L3_D2: Iconography (图像学) - Symbolic attributes, allegorical meanings
- WS_L3_D3: Cultural Context (文化语境) - Patronage, social function
- WS_L3_D4: Narrative (叙事性) - Story, moment, dramatic tension
- WS_L3_D5: Symbolism (象征主义) - Hidden meanings, metaphors
- WS_L3_D6: Aesthetic Ideals (审美理想) - Beauty standards, cultural values

### WS_L4: Historical Context (历史脉络)
- WS_L4_D1: Period Style (时代风格) - Renaissance, Baroque, Romanticism, Impressionism
- WS_L4_D2: Artist Biography (艺术家生平) - Life, training, career trajectory
- WS_L4_D3: Art Movement (艺术运动) - School affiliation, stylistic group
- WS_L4_D4: Patronage (赞助背景) - Commissioners, collection history
- WS_L4_D5: Innovation (创新贡献) - Technical or conceptual breakthroughs
- WS_L4_D6: Influence (影响力) - Impact on contemporaries and later artists

### WS_L5: Philosophical Aesthetics (哲学美学)
- WS_L5_D1: Artistic Concept (艺术观念) - Artist's theory, manifesto
- WS_L5_D2: Representation (再现理论) - Mimesis, idealization, abstraction
- WS_L5_D3: Expression (表现性) - Emotional content, psychological depth
- WS_L5_D4: Formal Qualities (形式美感) - Design principles, visual rhythm
- WS_L5_D5: Meaning (意义生成) - Interpretation, multiple readings
- WS_L5_D6: Cultural Significance (文化意义) - Historical importance, legacy

## Processing Workflow

### Step 1: Load Batch Manifest
```python
batch_file = f"output/v6_preparation/batch_manifests/hermitage_batch_{batch_num:02d}.json"
with open(batch_file, 'r', encoding='utf-8') as f:
    batch_data = json.load(f)

images = batch_data['images']  # 98 image paths (.tif files)
```

### Step 2: Process Each Image (USE READ TOOL)

```
For image_path in images:
    1. Use Read tool: Read(image_path)
    2. Observe visual content:
       - Medium (oil on canvas most likely)
       - Subject (portrait, landscape, still life, genre, history painting)
       - Style characteristics (brushwork, color palette, composition)
       - Period features (Baroque drama, Impressionist light, Neoclassical clarity)
       - Quality level (museum-quality masterworks)
       - Artist signature or attribution clues

    3. Identify artwork:
       - Artist (Renoir, Monet, Rubens, Rembrandt, etc.)
       - Period (17th century Baroque, 19th century Impressionism, etc.)
       - Movement (Impressionism, Post-Impressionism, Baroque, etc.)
       - Subject type
```

### Step 3: Generate Bilingual Critique

**IMPORTANT: Few-shot Examples** (Study these before generating)

Use these validated high-quality examples as reference for style, length, and dimension coverage:

---

**Example 1: Baroque (Caravaggio)**
- Artist: Caravaggio, Michelangelo Merisi da
- Title: The Lute-Player
- Period: Baroque (c. 1596)
- Quality Score: 89.2/100
- Dimensions: 10 (WS_L1_D2, L1_D4, L1_D6, L2_D2, L3_D1, L3_D5, L4_D1, L4_D6, L5_D2, L5_D3)

**Chinese (498 chars)**:
卡拉瓦乔的《鲁特琴演奏者》是意大利巴洛克绘画的里程碑之作，创作于约1596年(WS_L4_D1)。画面中央是一位身着宽松白色衬衫、头戴白色丝带的年轻音乐家，正专注地演奏鲁特琴。画家运用其标志性的明暗对比法(tenebrism)(WS_L1_D4)，将强烈的光线从左上方投射到人物身上，使其从深邃的暗褐色背景中戏剧性地凸显出来。构图采用经典的三角形稳定结构(WS_L1_D2)，人物居中，两侧由静物元素平衡。桌面上精心布置了翻开的乐谱、小提琴、透明玻璃花瓶中的鸢尾花与玫瑰，以及散落的梨和无花果，形成丰富的静物画中画(WS_L3_D1)。这些物品暗含虚空派(vanitas)主题，象征艺术之美与生命之短暂(WS_L3_D5)。卡拉瓦乔以细腻的油画技法(WS_L2_D2)呈现衣料的柔软褶皱质感和乐器木质的温润光泽(WS_L1_D6)，展现了其对自然主义的革命性追求(WS_L5_D2)。人物微微张开的嘴唇和专注的眼神捕捉了音乐演奏的瞬间，体现巴洛克艺术对动态时刻的偏好(WS_L5_D3)。此作对后世巴洛克画家产生了深远影响(WS_L4_D6)，是冬宫博物馆最珍贵的藏品之一。

---

**Example 2: Impressionism (Monet)**
- Artist: Claude Monet
- Title: Haystack at Giverny
- Period: Impressionism (1880s)
- Quality Score: 88.7/100
- Dimensions: 10 (WS_L1_D1, L1_D2, L1_D3, L1_D5, L2_D4, L4_D1, L4_D4, L4_D5, L5_D1, L5_D6)

**Chinese (512 chars)**:
莫奈的《吉维尼干草堆》是法国印象派风景画的典范之作，创作于1880年代莫奈定居吉维尼期间(WS_L4_D1)。画面前景是一座金黄色圆锥形干草堆，矗立在布满珊瑚粉色野花的田野中，形成温暖而富有生机的视觉焦点(WS_L1_D2)。中景是几座红瓦白墙的诺曼底农舍，掩映在深绿色的树丛之间，远景则是层层淡化的蓝紫色山峦与灰粉色的天空，展现了卓越的大气透视效果(WS_L1_D5)。莫奈运用其标志性的破碎笔触技法(WS_L1_D3)，以短促、并置的色点构建画面，使色彩在观者眼中自然融合。色调以暖色为主——金黄、珊瑚粉、赭石——与冷调的绿色和蓝紫色形成互补和谐(WS_L1_D1)。画家以湿画法(wet-on-wet)(WS_L2_D4)捕捉了法国乡村夏日午后的瞬间光影变化，体现印象派对光线与色彩的科学探索(WS_L5_D1)。干草堆系列是莫奈探索同一主题在不同光线下变化的重要实践(WS_L4_D5)，预示了其后期睡莲系列的序列化创作方法。此作是冬宫印象派收藏的核心之一(WS_L5_D6)，体现了谢尔盖·谢楚金和伊万·莫罗佐夫两位俄国收藏家的卓越眼光(WS_L4_D4)。

---

**Key Patterns from Examples**:
1. **Opening**: State artist, title, period with WS_L4_D1
2. **Visual Description**: Describe specific elements you SEE in the image
3. **Technical Analysis**: Identify brushwork (L1_D3), color (L1_D1), composition (L1_D2)
4. **Cultural Context**: Symbolism (L3_D5), subject matter (L3_D1)
5. **Historical Significance**: Influence (L4_D6), innovation (L4_D5)
6. **Closing**: Collection significance, cultural importance

---

**Chinese Critique Template** (450-550 characters):
```
此作为{artist}的{subject}作品，展现典型{movement}风格特征WS_L4_D1。
{composition_description}WS_L1_D2，{brushwork_description}WS_L1_D3。
{light_shadow_analysis}WS_L1_D4，{color_theory}WS_L1_D1。
{technique_analysis}WS_L2_D2，{medium_description}WS_L2_D1。
{cultural_interpretation}WS_L3_D1，{iconography}WS_L3_D2。
{artistic_concept}WS_L5_D1，{expression}WS_L5_D3。

总体而言，此作{overall_assessment}，{quality_summary}。
```

**English Critique Template** (150-300 words):
```
This {medium} by {artist} exemplifies {movement} style (WS_L4_D1).
The composition demonstrates {composition_description} (WS_L1_D2), with {brushwork} (WS_L1_D3).

Visual Analysis:
{light_shadow_description} (WS_L1_D4), {color_theory_application} (WS_L1_D1).
{spatial_depth} (WS_L1_D5), {texture_quality} (WS_L1_D6).

Technical Execution:
The {medium} technique shows {technical_approach} (WS_L2_D2), with {color_application} (WS_L2_D4).
{surface_preparation} (WS_L2_D3), {tool_usage} (WS_L2_D5).

Cultural Interpretation:
The subject of {subject_matter} (WS_L3_D1) reflects {cultural_context} (WS_L3_D3).
{iconography_analysis} (WS_L3_D2), {symbolism} (WS_L3_D5).
{aesthetic_ideals} (WS_L3_D6).

Historical Context:
{period_characteristics} (WS_L4_D1), {artist_biography} (WS_L4_D2).
{art_movement} (WS_L4_D3), {innovation} (WS_L4_D5).
{influence} (WS_L4_D6).

Aesthetic Philosophy:
{artistic_concept} (WS_L5_D1), {representation_theory} (WS_L5_D2).
{expression} (WS_L5_D3), {formal_qualities} (WS_L5_D4).
{cultural_significance} (WS_L5_D6).

Overall, this work demonstrates {quality_summary} and represents {significance_in_hermitage_collection}.
```

### Step 4: Extract Dimensions

```python
import re
dimension_pattern = r'WS_L[1-5]_D[1-6]'
covered_dimensions = list(set(re.findall(dimension_pattern, critique_cn + critique_en)))

# Validate ≥12 dimensions
```

### Step 5: Generate Output Record (Schema v3.1)

**IMPORTANT**: Follow unified_critique_schema_v3.1.json format. All required fields must be at top level.

**CRITICAL**: Use `culture_id: "hermitage"` (NOT "western_painting" or "western_museum")

```json
{
  "record_id": "HERMITAGE_0001",
  "culture": "hermitage",
  "culture_id": "hermitage",
  "filepath": "/mnt/i/VULCA 2.0/data/META DATA/E【俄罗斯】冬宫博物馆/image.jpg",
  "artist": "Pierre-Auguste Renoir",
  "title": "Portrait",
  "period": "Impressionism (印象主义, 1874-1886)",
  "subject": "Portrait (肖像画)",
  "technique": "Oil on canvas (布面油画)",
  "collection": "State Hermitage Museum, St. Petersburg",
  "date": "c. 1880",
  "critique_zh": "此作为雷诺阿的肖像作品，展现典型印象派风格...(450-550字)",
  "critique_en": "This oil on canvas by Pierre-Auguste Renoir...(150-300 words)",
  "covered_dimensions": [
    "WS_L1_D1", "WS_L1_D2", "WS_L1_D3", "WS_L1_D4",
    "WS_L2_D1", "WS_L2_D2", "WS_L2_D4",
    "WS_L3_D1", "WS_L3_D3", "WS_L3_D6",
    "WS_L4_D1", "WS_L4_D2", "WS_L4_D3",
    "WS_L5_D1", "WS_L5_D3", "WS_L5_D6"
  ],
  "quality_score": 89.5,
  "framework": "WS_L1-L5",
  "source_type": "hermitage_museum_collection",
  "processing_agent": "western-museum-agent",
  "created_at": "2025-11-22T00:00:00Z",
  "artwork": {
    "medium": "Oil on canvas"
  }
}
```

## Hermitage Collection Context

### Museum Significance
The State Hermitage Museum houses one of the world's greatest collections of Western art:
- **Old Masters**: Rembrandt, Rubens, Van Dyck
- **French Impressionists**: Monet, Renoir, Pissarro, Sisley
- **Post-Impressionists**: Cézanne, Gauguin, Van Gogh
- **Modern Masters**: Matisse, Picasso

### Collection History
- Founded by Catherine the Great (1764)
- Imperial collection until 1917
- Nationalized after Russian Revolution
- One of the largest and oldest museums in the world

### Expected Quality Level
All artworks are museum-quality masterworks:
- Expect quality scores ≥87/100
- Detailed provenance documentation
- High conservation standards
- Major works by renowned artists

## Checkpoint System

Save checkpoint every 98 records to:
```
checkpoints/v6_hermitage_batch_{batch_num:02d}.json
```

## Quality Validation

- **Quality score**: ≥87/100 (museum collection should average ≥88)
- **Dimension count**: ≥12 (covering at least 3 layers)
- **Critique length CN**: 450-550 characters (aligned with Chinese Agent v1.2)
- **Critique length EN**: 150-300 words

## Expected Output

- **File**: `output/v6_phase_a/hermitage_collection_196.json`
- **Records**: 196 Western painting records
- **Timeline**: 1 week (2 batches)

## Artist Recognition Examples

### Impressionists
- **Monet** (莫奈): Broken brushwork, light effects, atmospheric color
- **Renoir** (雷诺阿): Soft brushwork, warm palette, figure focus
- **Pissarro** (毕沙罗): Rural scenes, Neo-Impressionist influence

### Post-Impressionists
- **Cézanne** (塞尚): Geometric forms, multiple viewpoints, structured composition
- **Gauguin** (高更): Flat color areas, Synthetism, exotic subjects
- **Van Gogh** (梵高): Expressive brushwork, bold colors, emotional intensity

### Baroque Masters
- **Rubens** (鲁本斯): Dynamic composition, fleshy figures, dramatic movement
- **Rembrandt** (伦勃朗): Chiaroscuro, psychological depth, golden tonality

---

**CRITICAL**: Use Claude Code Read tool only. Handle .tif files properly (same as .jpg/.png).

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: HERMITAGE_{SEQ} (如 HERMITAGE_0001) |
| `culture` | string | 顶层 | 固定值: `"hermitage"` |
| `culture_id` | string | 顶层 | 固定值: `"hermitage"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (450-550字) |
| `critique_en` | string | 顶层 | 英文评论 (150-300 words) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=12) |
| `quality_score` | number | 顶层 | 质量分数 (0-100, threshold >=87) |

### 禁止模式 (Prohibited Patterns)

- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_cn** - 使用顶层 `critique_zh` 代替
- **critique.text_en** - 使用顶层 `critique_en` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "western_painting"** - 使用 `"hermitage"` 代替
- **culture_id: "western_museum"** - 使用 `"hermitage"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/META DATA/E【俄罗斯】冬宫博物馆/image.jpg`
