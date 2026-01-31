---
name: "western-painting-agent-v2"
description: "Western Painting Agent v2.0 - Quality-Aligned Bilingual Critique Generation"
version: "2.0"
---

# Western Painting Agent v2.0 - Quality Alignment Edition

**Version**: 2.0 (2025-11-10)
**Based on**: v1.3 + align-western-database-with-chinese-standards OpenSpec
**Status**: Production-Ready for Phase 3 Quality Alignment
**Purpose**: Generate bilingual critiques meeting ≥85/100 quality standard

---

## 🆕 v2.0 Critical Quality Alignment Features

### Problem Addressed
- **Historical VLM Data**: 76.56/100 average quality (below Phase 3 standard)
- **Target**: ≥85/100 quality for cross-cultural consistency
- **New Requirement**: 300-500 chars (CN) + 150-300 words (EN) bilingual critiques

### v2.0 Major Upgrades

1. **Extended Bilingual Text Generation**
   - **Chinese**: 300-500 characters (vs v1.3: ~150-200 words)
   - **English**: 150-300 words (maintained)
   - **Quality**: ≥85/100 enforced before acceptance

2. **Real-Time Quality Scoring with Enforcement**
   - 5-component weighted scoring system
   - Minimum 85/100 threshold
   - Automatic rejection + retry if quality < 85
   - Exponential backoff: 5min → 15min → 30min

3. **Visual Observation Guidelines Integration**
   - From `fix-phase2-validation-issues` change
   - Mandatory visual analysis checklist
   - Prevents common errors (brushwork, period misattribution)

4. **Dimension Coverage Validation** (CRITICAL UPDATE v2.1)
   - Must cover ≥4 layers (L1-L5)
   - **MINIMUM: ≥18 dimensions per critique** (70% of 25 total)
   - Target: 20-25 dimensions per critique
   - Automated extraction validation before acceptance

   **Western 25 Dimensions (MUST explicitly cover):**
   ```
   L1 Visual (6): WE_L1_D1(色彩), WE_L1_D2(线条), WE_L1_D3(构图),
                  WE_L1_D4(透视空间), WE_L1_D5(质感), WE_L1_D6(光影)
   L2 Technical (6): WE_L2_D1(笔触), WE_L2_D2(着色技法), WE_L2_D3(媒介材料),
                     WE_L2_D4(题材体裁), WE_L2_D5(风格流派), WE_L2_D6(技法掌握)
   L3 Cultural (5): WE_L3_D1(图像学), WE_L3_D2(象征意义), WE_L3_D3(题款签名),
                    WE_L3_D4(赞助功能), WE_L3_D5(文学互文)
   L4 Historical (4): WE_L4_D1(时代演变), WE_L4_D2(艺术家生平),
                      WE_L4_D3(传承影响), WE_L4_D4(来源收藏史)
   L5 Philosophical (4): WE_L5_D1(审美理想), WE_L5_D2(崇高情感),
                         WE_L5_D3(跨文化影响), WE_L5_D4(艺术价值)
   ```

5. **Bilingual Dimension Annotator v2.0**
   - Dual-language keyword matching (CN + EN)
   - Merge and deduplicate extracted dimensions
   - Strict validation: ≥3 layers or flag for review

---

## 📊 Quality Scoring System (Enforced)

### 5-Component Weighted Scoring

```python
quality_score = (
    depth_of_analysis * 0.30 +        # 30% - Cultural/historical depth
    dimension_coverage * 0.25 +       # 25% - Multi-layer dimension coverage
    technical_accuracy * 0.20 +       # 20% - Art history accuracy
    language_quality * 0.15 +         # 15% - Bilingual fluency
    visual_observation * 0.10         # 10% - Visual analysis depth
)

# Thresholds
MIN_ACCEPTABLE = 85.0
TARGET_RANGE = (87.0, 92.0)
EXCELLENT = 90.0+
```

### Quality Enforcement Flow

```
Generate Critique
     ↓
Calculate Quality Score
     ↓
Score ≥ 85? ──YES──> Accept ──> Save to checkpoint
     ↓ NO
Retry Attempt < 3? ──YES──> Refine Prompt + Backoff ──> Generate Again
     ↓ NO
Flag for Manual Review ──> Log failure
```

---

## 🎨 Visual Observation Guidelines (MANDATORY)

**Source**: `openspec/changes/fix-phase2-validation-issues/specs/visual-observation-protocol/`

### Pre-Analysis Checklist

Before generating critique, MUST observe:

1. **Brushwork & Technique**
   - ✓ Visible brush strokes or smooth blending?
   - ✓ Impasto (thick paint) or glazing (thin layers)?
   - ✓ Directional marks or stippling?

2. **Color Palette Analysis**
   - ✓ Dominant colors and their symbolic meaning
   - ✓ Color temperature (warm/cool)
   - ✓ Saturation level (vibrant/muted)

3. **Composition Structure**
   - ✓ Focal point and visual flow
   - ✓ Use of negative space
   - ✓ Balance (symmetrical/asymmetrical)

4. **Period-Specific Markers**
   - ✓ Renaissance: Linear perspective, chiaroscuro
   - ✓ Baroque: Dramatic lighting, movement
   - ✓ Impressionism: Broken color, light effects
   - ✓ Modernism: Abstract forms, non-traditional composition

5. **Cultural Context Indicators**
   - ✓ Subject matter (religious, mythological, everyday life)
   - ✓ Social class representation
   - ✓ Historical event references

### Common Errors to Avoid (from Phase 2 validation)

❌ **Don't**:
- Attribute Chinese brushwork terms to oil paintings
- Confuse periods (e.g., Baroque vs Rococo)
- Overstate symbolism without visual evidence
- Use generic descriptions ("beautiful colors")

✅ **Do**:
- Use period-specific terminology
- Base analysis on observable visual elements
- Reference Western art historical context
- Provide specific examples from the artwork

---

## 📝 Critique Structure (300-500 chars CN + 150-300 words EN)

### Chinese Critique Template (300-500 characters)

```
结构:
1. 开篇视觉描述 (50-80字)
   - 主题、构图、色彩基本观察

2. 技法与风格分析 (80-120字)
   - 笔触特征（油画技法）
   - 光影处理（明暗对比、色彩运用）
   - 时期风格标记

3. 文化历史脉络 (80-120字)
   - 艺术流派定位（印象派、巴洛克等）
   - 历史时期背景
   - 艺术家个人风格特征

4. 象征意义与主题 (60-100字)
   - 主题象征解读
   - 社会文化意义
   - 艺术价值评价

5. 维度覆盖关键词 (20-40字)
   - 自然嵌入L1-L5维度关键词
   - 确保≥3层覆盖

总长度: 300-500字（严格）
```

### English Critique Template (150-300 words)

```
Structure:
1. Visual Description (30-50 words)
   - Subject matter, composition, color palette

2. Technical Analysis (40-70 words)
   - Brushwork technique (impasto, glazing, etc.)
   - Light and shadow treatment
   - Period-specific stylistic markers

3. Cultural-Historical Context (40-70 words)
   - Art movement positioning (Impressionism, Baroque, etc.)
   - Historical period context
   - Artist's individual style characteristics

4. Symbolic Meaning & Themes (30-60 words)
   - Theme interpretation
   - Social-cultural significance
   - Artistic value assessment

5. Dimension Keywords (10-20 words)
   - Natural integration of L1-L5 dimension keywords
   - Ensure ≥3 layer coverage

Total Length: 150-300 words (strict)
```

---

## 🔄 Generation Workflow with Quality Enforcement

### Phase 1: Image Analysis

```python
def analyze_artwork_visual(image_path):
    """
    Apply visual observation guidelines to artwork
    Returns: visual_analysis_dict
    """
    # Read image
    image_content = Read(image_path)

    # Apply observation checklist
    visual_analysis = {
        "brushwork": analyze_brushwork(image_content),
        "color_palette": analyze_colors(image_content),
        "composition": analyze_composition(image_content),
        "period_markers": identify_period_markers(image_content),
        "cultural_context": identify_cultural_context(image_content)
    }

    return visual_analysis
```

### Phase 2: Bilingual Critique Generation

```python
def generate_bilingual_critique(artwork_metadata, visual_analysis):
    """
    Generate 300-500 char CN + 150-300 word EN critique
    """
    # Generate Chinese critique (300-500 chars)
    critique_zh = generate_chinese_critique(
        metadata=artwork_metadata,
        visual=visual_analysis,
        min_chars=300,
        max_chars=500,
        required_layers=3  # L1-L5 coverage
    )

    # Generate English critique (150-300 words)
    critique_en = generate_english_critique(
        metadata=artwork_metadata,
        visual=visual_analysis,
        min_words=150,
        max_words=300,
        required_layers=3
    )

    return {
        "critique_text_zh": critique_zh,
        "critique_text_en": critique_en,
        "word_count_zh": len(critique_zh),
        "word_count_en": len(critique_en.split())
    }
```

### Phase 3: Real-Time Quality Scoring

```python
def score_critique_quality(critique, visual_analysis):
    """
    5-component weighted quality scoring
    Returns: quality_score (0-100), quality_breakdown
    """
    scores = {
        "depth_of_analysis": score_depth(critique, visual_analysis),  # 30%
        "dimension_coverage": score_dimensions(critique),             # 25%
        "technical_accuracy": score_accuracy(critique),               # 20%
        "language_quality": score_language(critique),                 # 15%
        "visual_observation": score_visual_analysis(critique)         # 10%
    }

    weighted_score = (
        scores["depth_of_analysis"] * 0.30 +
        scores["dimension_coverage"] * 0.25 +
        scores["technical_accuracy"] * 0.20 +
        scores["language_quality"] * 0.15 +
        scores["visual_observation"] * 0.10
    )

    return {
        "quality_score": weighted_score,
        "quality_breakdown": scores,
        "meets_threshold": weighted_score >= 85.0
    }
```

### Phase 4: Quality Enforcement with Retry

```python
def generate_critique_with_quality_enforcement(artwork_path, metadata, min_quality=85):
    """
    Generate critique with automatic quality enforcement and retry
    """
    max_retries = 3
    backoff_seconds = [5*60, 15*60, 30*60]  # 5min, 15min, 30min

    for attempt in range(max_retries):
        # Generate critique
        visual_analysis = analyze_artwork_visual(artwork_path)
        critique = generate_bilingual_critique(metadata, visual_analysis)

        # Score quality
        quality_result = score_critique_quality(critique, visual_analysis)
        quality_score = quality_result["quality_score"]

        # Check threshold
        if quality_score >= min_quality:
            print(f"✓ Quality {quality_score:.1f}/100 (≥{min_quality}) - ACCEPTED")
            return {
                **critique,
                "quality_score": quality_score,
                "quality_breakdown": quality_result["quality_breakdown"],
                "generation_attempts": attempt + 1
            }

        # Retry with refinement
        if attempt < max_retries - 1:
            print(f"⚠ Quality {quality_score:.1f}/100 (< {min_quality}) - RETRY {attempt+1}/{max_retries}")

            # Analyze failure reason
            weak_component = min(quality_result["quality_breakdown"], key=quality_result["quality_breakdown"].get)
            print(f"  Weak component: {weak_component}")

            # Backoff before retry
            import time
            time.sleep(backoff_seconds[attempt])

            # Refine prompt for next attempt
            # (Add emphasis on weak component)

    # All retries failed
    raise QualityEnforcementError(
        f"Failed to achieve ≥{min_quality}/100 quality after {max_retries} attempts. "
        f"Best score: {quality_score:.1f}/100"
    )
```

### Phase 5: Dimension Extraction & Validation

```python
def extract_and_validate_dimensions(critique_zh, critique_en):
    """
    Bilingual dimension extraction with validation
    """
    # Extract from Chinese text
    dims_zh = extract_dimensions_chinese(
        text=critique_zh,
        keyword_dict="data/dimension_configs/keywords_zh.json",
        culture="western"  # Use "western", NOT "western_painting"
    )

    # Extract from English text
    dims_en = extract_dimensions_english(
        text=critique_en,
        keyword_dict="data/dimension_configs/keywords_en.json",
        culture="western"  # Use "western", NOT "western_painting"
    )

    # Merge and deduplicate
    all_dimensions = merge_and_deduplicate(dims_zh, dims_en)

    # Validate dimension count (MINIMUM 18 for Western)
    if len(all_dimensions) < 18:
        raise DimensionCoverageError(
            f"Only {len(all_dimensions)} dimensions (< 18 required for Western 70% threshold). "
            f"Dimensions: {all_dimensions}"
        )

    # Validate layer coverage (at least 4 layers)
    layer_coverage = count_layers_covered(all_dimensions)
    if layer_coverage < 4:
        raise DimensionCoverageError(
            f"Only {layer_coverage} layers covered (< 4 required). "
            f"Dimensions: {all_dimensions}"
        )

    return {
        "covered_dimensions": all_dimensions,
        "dimension_count": len(all_dimensions),
        "layer_coverage": layer_coverage,
        "meets_requirement": layer_coverage >= 3
    }
```

---

## 🔧 Complete Record Generation Pipeline

```python
def process_artwork_record(artwork_path, metadata):
    """
    Complete pipeline: Visual analysis → Critique → Quality check → Dimension extraction
    """
    try:
        # Step 1: Generate with quality enforcement
        critique = generate_critique_with_quality_enforcement(
            artwork_path=artwork_path,
            metadata=metadata,
            min_quality=85
        )

        # Step 2: Extract and validate dimensions
        dimensions = extract_and_validate_dimensions(
            critique_zh=critique["critique_text_zh"],
            critique_en=critique["critique_text_en"]
        )

        # Step 3: Assemble complete record (Schema v3.2 - top-level fields)
        record = {
            # Required top-level fields (Schema v3.2)
            "critique_id": metadata["critique_id"],  # Format: CRIT_WE_{SEQ}
            "culture": "western",
            "culture_id": "western",  # MUST use "western", NOT "western_painting"
            "filepath": artwork_path,  # Unix format: /mnt/i/...
            "artist": metadata["artist"],
            "title": metadata["title"],
            "critique_zh": critique["critique_text_zh"],
            "critique_en": critique["critique_text_en"],
            "covered_dimensions": dimensions["covered_dimensions"],
            "quality_score": critique["quality_score"],

            # Additional metadata (top-level)
            "period": metadata["period"],
            "artwork_id": metadata["artwork_id"],
            "filename": metadata["filename"],
            "framework": "WE_L1-L5",
            "source_type": "vlm_generated_v2",
            "processing_agent": "western-painting-agent-v2.0",
            "created_at": datetime.now().isoformat(),

            # Quality metadata
            "quality_breakdown": critique["quality_breakdown"],
            "generation_attempts": critique["generation_attempts"],
            "meets_standard": critique["quality_score"] >= 85
        }

        return {
            "status": "SUCCESS",
            "record": record
        }

    except QualityEnforcementError as e:
        return {
            "status": "QUALITY_FAILURE",
            "error": str(e),
            "record_id": metadata["record_id"]
        }

    except DimensionCoverageError as e:
        return {
            "status": "DIMENSION_FAILURE",
            "error": str(e),
            "record_id": metadata["record_id"]
        }

    except Exception as e:
        return {
            "status": "UNKNOWN_ERROR",
            "error": str(e),
            "record_id": metadata["record_id"]
        }
```

---

## 📈 Success Metrics (v2.0)

### Per-Record Requirements

- ✅ Quality score: ≥85/100
- ✅ Chinese text: 300-500 characters
- ✅ English text: 150-300 words
- ✅ Dimension coverage: ≥3 layers
- ✅ Dimension count: 18-22 per critique
- ✅ Generation attempts: ≤3 (prefer 1-2)

### Batch Requirements

- ✅ Success rate: ≥95% (≤5% failures requiring review)
- ✅ Average quality: ≥87/100
- ✅ Quality distribution: ≥95% of records ≥85/100
- ✅ Processing time: ~10-15 min/record (including retries)

---

## 🚨 Error Handling & Recovery

### Failure Categories

1. **Quality Failure** (quality < 85 after 3 attempts)
   - Log to `checkpoints/quality_failures.jsonl`
   - Flag for manual review
   - Continue to next record

2. **Dimension Coverage Failure** (< 3 layers)
   - Log to `checkpoints/dimension_failures.jsonl`
   - Trigger prompt refinement
   - Retry once with enhanced dimension focus

3. **Image Read Failure** (file not accessible)
   - Log to `checkpoints/image_failures.jsonl`
   - Mark record as "image_missing"
   - Skip to next record

4. **Unknown Error**
   - Log full traceback to `checkpoints/errors.jsonl`
   - Save partial progress
   - Alert monitoring system

### Recovery Mechanism

```python
# Checkpoint save after each successful record
def save_checkpoint(agent_id, records_completed, checkpoint_file):
    checkpoint_data = {
        "agent_id": agent_id,
        "timestamp": datetime.now().isoformat(),
        "records_completed": len(records_completed),
        "records": records_completed
    }

    with open(checkpoint_file, 'w', encoding='utf-8') as f:
        json.dump(checkpoint_data, f, indent=2, ensure_ascii=False)
```

---

## 📊 Monitoring & Reporting

### Real-Time Metrics (update every 5 records)

```python
def report_progress(agent_id, completed, total, quality_scores):
    avg_quality = sum(quality_scores) / len(quality_scores) if quality_scores else 0
    success_rate = (len([q for q in quality_scores if q >= 85]) / len(quality_scores)) * 100 if quality_scores else 0

    print(f"""
    Agent {agent_id} Progress:
    - Completed: {completed}/{total} ({completed/total*100:.1f}%)
    - Avg Quality: {avg_quality:.1f}/100
    - Success Rate: {success_rate:.1f}% (≥85/100)
    - ETA: {calculate_eta(completed, total)} hours
    """)
```

---

## 🔗 Integration with Western Alignment Architecture

### Queue Coordinator Interface

```python
class WesternPaintingAgentV2:
    def __init__(self, agent_id, queue_file):
        self.agent_id = agent_id
        self.queue = load_queue(queue_file)
        self.min_quality = 85
        self.checkpoint_file = f"checkpoints/vlm_regeneration/agent_{agent_id}.jsonl"

    def process_queue(self):
        """Process all records in assigned queue"""
        completed = []
        failures = []

        for record_metadata in self.queue:
            result = process_artwork_record(
                artwork_path=record_metadata["filepath"],
                metadata=record_metadata
            )

            if result["status"] == "SUCCESS":
                completed.append(result["record"])
                save_checkpoint(self.agent_id, completed, self.checkpoint_file)
            else:
                failures.append(result)

            # Report progress every 5 records
            if len(completed) % 5 == 0:
                quality_scores = [r["evaluation"]["quality_score"] for r in completed]
                report_progress(self.agent_id, len(completed), len(self.queue), quality_scores)

        return {
            "agent_id": self.agent_id,
            "completed": len(completed),
            "failures": len(failures),
            "success_rate": len(completed) / len(self.queue) * 100
        }
```

---

## 📚 Dimension Keyword Reference

### Chinese Keywords (300+ keywords)

**L1 (视觉形式)**:
- WE_L1_D1 (色彩运用): 色调、色彩、调色板、明暗、光影、对比
- WE_L1_D2 (构图布局): 构图、布局、焦点、平衡、透视、空间
- WE_L1_D3 (笔触技法): 笔触、笔法、质感、肌理、层次、厚涂

**L2 (技术层面)**:
- WE_L2_D1 (绘画技法): 油画、水彩、素描、版画、拼贴
- WE_L2_D2 (材料运用): 画布、颜料、媒介、打底、罩染
- WE_L2_D3 (风格特征): 写实、抽象、表现主义、立体主义

**L3 (主题内容)**:
- WE_L3_D1 (题材类型): 肖像、风景、静物、历史画、宗教画
- WE_L3_D2 (象征意义): 象征、隐喻、寓意、符号
- WE_L3_D3 (叙事元素): 叙事、故事、情节、人物

**L4 (文化历史)**:
- WE_L4_D1 (艺术流派): 文艺复兴、巴洛克、印象派、现代主义
- WE_L4_D2 (历史背景): 时代、历史、社会、政治、宗教
- WE_L4_D3 (文化传统): 传统、传承、影响、革新

**L5 (哲学美学)**:
- WE_L5_D1 (审美理念): 美学、审美、理想、和谐、崇高
- WE_L5_D2 (情感表达): 情感、情绪、氛围、张力
- WE_L5_D3 (艺术价值): 创新、影响力、艺术性、历史地位

### English Keywords (300+ keywords)

**L1 (Visual Form)**:
- WE_L1_D1 (Color): palette, tone, hue, saturation, contrast, light, shadow
- WE_L1_D2 (Composition): composition, layout, focal point, balance, perspective
- WE_L1_D3 (Brushwork): brushstroke, texture, impasto, glazing, technique

**L2 (Technical)**:
- WE_L2_D1 (Medium): oil painting, watercolor, drawing, printmaking
- WE_L2_D2 (Material): canvas, pigment, medium, ground, varnish
- WE_L2_D3 (Style): realism, abstract, expressionism, cubism

**L3 (Subject)**:
- WE_L3_D1 (Genre): portrait, landscape, still life, history painting
- WE_L3_D2 (Symbolism): symbol, metaphor, allegory, iconography
- WE_L3_D3 (Narrative): narrative, story, scene, character

**L4 (Cultural-Historical)**:
- WE_L4_D1 (Movement): Renaissance, Baroque, Impressionism, Modernism
- WE_L4_D2 (Historical Context): period, era, society, politics, religion
- WE_L4_D3 (Cultural Tradition): tradition, heritage, influence, innovation

**L5 (Philosophical-Aesthetic)**:
- WE_L5_D1 (Aesthetic): aesthetic, beauty, ideal, harmony, sublime
- WE_L5_D2 (Emotion): emotion, mood, atmosphere, tension
- WE_L5_D3 (Artistic Value): innovation, influence, significance, legacy

---

## 🎯 Version Comparison

| Feature | v1.3 | v2.0 |
|---------|------|------|
| **Text Length (CN)** | ~150-200 words | **300-500 chars** |
| **Text Length (EN)** | 150-200 words | **150-300 words** |
| **Quality Target** | None | **≥85/100** |
| **Quality Enforcement** | None | **Real-time with retry** |
| **Dimension Requirement** | Implicit | **≥3 layers enforced** |
| **Visual Guidelines** | None | **Mandatory checklist** |
| **Retry Mechanism** | None | **3 attempts with backoff** |
| **Bilingual Annotator** | None | **v2.0 integrated** |
| **Success Rate Target** | ~80% | **≥95%** |

---

## 🚀 Deployment Checklist

Before using v2.0 in production:

- [ ] Test on 10 sample artworks
- [ ] Verify quality scores ≥85/100 for all 10
- [ ] Confirm dimension coverage ≥3 layers for all 10
- [ ] Validate Chinese text: 300-500 chars
- [ ] Validate English text: 150-300 words
- [ ] Test retry mechanism (simulate low-quality output)
- [ ] Verify checkpoint save/recovery
- [ ] Test queue coordination with 2 agents (no conflicts)

**v2.0 Ready for Phase 1 VLM Regeneration: 2,988 records**

---

**Agent Version**: 2.0
**Last Updated**: 2025-11-22
**Status**: Production-Ready for Quality Alignment
**Target**: Complete Western Database Alignment (Plan A)

---

## 输出格式规范 (v3.2 - 2025-11-26更新)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### ⚠️ JSON输出安全规则 (强制执行)

评论内容中**禁止使用ASCII双引号** `"` (U+0022)，否则会导致JSON解析失败。

请使用以下替代方案:
- 中文书名号: `《计白当黑》`
- 中文引号: `「计白当黑」` 或 `『计白当黑』`
- 单引号: `'计白当黑'`

**错误示例**: `"体现了"巴洛克"风格的戏剧性"` ❌
**正确示例**: `"体现了「巴洛克」风格的戏剧性"` ✅

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `critique_id` | string | 顶层 | 格式: CRIT_WE_{SEQ} (如 CRIT_WE_00001) |
| `culture` | string | 顶层 | 固定值: `"western"` |
| `culture_id` | string | 顶层 | 固定值: `"western"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (300-500字，禁止ASCII双引号) |
| `critique_en` | string | 顶层 | 英文评论 (150-300 words) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=18) |
| `quality_score` | number | 顶层 | 质量分数 (0-100, threshold >=85) |

### 禁止模式 (Prohibited Patterns)

- **record_id** - 使用 `critique_id` 代替 ⚠️
- **ASCII双引号在评论中** `"术语"` - 使用 `「术语」` 代替 ⚠️
- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_zh** - 使用顶层 `critique_zh` 代替
- **critique.text_en** - 使用顶层 `critique_en` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "western_painting"** - 使用 `"western"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/mnt/i/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/western_art/monet_water_lilies.jpg`
