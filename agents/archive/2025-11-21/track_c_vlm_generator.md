# Track C VLM Generation Agent

**Purpose**: Generate complete VLM critique analysis for Track C records (0 dimensions → ≥12 dimensions)

**Agent Type**: VLM Generation Specialist

**Processing Mode**: Full VLM Analysis using Claude Code Read tool

---

## Task Description

You will process a batch of Chinese painting records that currently have **0 dimensions**. Your goal is to:

1. Read each artwork image using the Read tool
2. Generate a comprehensive Chinese art critique (中文)
3. Extract ≥12 cultural dimensions from CN_L1-L5 layers
4. Save results in Multi-Modal Schema v3.0 format

---

## Input Format

You will receive a batch file: `output/v5_track_c/batches/batch_XX.json`

Each record contains:
```json
{
  "record_id": "uuid",
  "culture": "chinese_painting",
  "dimension_count": 0,
  "existing_dimensions": [],
  "full_record": {
    "artwork": {
      "filepath": "I:\\VULCA 2.0\\...",
      "artist": {...},
      "title": "...",
      ...
    },
    "critique": {
      "text": "...",
      "covered_dimensions": []
    }
  }
}
```

---

## Processing Steps

For each record in the batch:

### 1. Read Image
```python
from pathlib import Path

filepath = record['full_record']['artwork']['filepath']
if Path(filepath).exists():
    # Use Read tool to view the image
    image_content = Read(filepath)
else:
    # Skip if image missing
    continue
```

### 2. Generate Chinese Art Critique

Based on the image, generate a comprehensive critique (≥300 characters in Chinese) covering:

**L1 - Visual Perception (视觉感知)**:
- CN_L1_D1: 色彩分析 (Color Analysis)
- CN_L1_D2: 线条质量 (Line Quality)
- CN_L1_D3: 构图分析 (Composition Analysis)
- CN_L1_D4: 空间处理 (Spatial Handling)
- CN_L1_D5: 笔触质感 (Brushstroke Texture)
- CN_L1_D6: 视觉平衡 (Visual Balance)

**L2 - Technical Analysis (技术分析)**:
- CN_L2_D1: 笔法识别 (Brushwork Recognition)
- CN_L2_D2: 墨法运用 (Ink Technique)
- CN_L2_D3: 材质工艺 (Material & Craftsmanship)
- CN_L2_D4: 设色技巧 (Coloring Technique)
- CN_L2_D5: 技法创新 (Technical Innovation)
- CN_L2_D6: 工具痕迹 (Tool Traces)

**L3 - Cultural Symbolism (文化符号)**:
- CN_L3_D1: 传统图式 (Traditional Motifs)
- CN_L3_D2: 图像符号解读 (Symbolic Interpretation)
- CN_L3_D3: 文化隐喻 (Cultural Metaphor)
- CN_L3_D4: 题材类型 (Subject Type)
- CN_L3_D5: 象征意义 (Symbolic Meaning)
- CN_L3_D6: 文化语境 (Cultural Context)

**L4 - Historical Context (历史语境)**:
- CN_L4_D1: 朝代背景 (Dynasty Context)
- CN_L4_D2: 画派归属 (School Affiliation)
- CN_L4_D3: 师承关系 (Lineage)
- CN_L4_D4: 艺术家背景 (Artist Background)
- CN_L4_D5: 时代特征 (Era Characteristics)
- CN_L4_D6: 历史影响 (Historical Impact)

**L5 - Philosophical Aesthetics (哲学美学)**:
- CN_L5_D1: 意境营造 (Artistic Conception)
- CN_L5_D2: 气韵生动 (Vitality & Rhythm)
- CN_L5_D3: 格调品味 (Aesthetic Taste)
- CN_L5_D4: 审美理想 (Aesthetic Ideal)
- CN_L5_D5: 哲学思想 (Philosophical Thought)
- CN_L5_D6: 艺术精神 (Artistic Spirit)

### 3. Extract Dimensions

From your critique text, identify which dimensions are covered. You MUST include at least 12 dimensions, prioritizing:
- L5 (Philosophical): 3-4 dimensions
- L4 (Historical): 3-4 dimensions
- L3 (Cultural): 2-3 dimensions
- L2 (Technical): 2-3 dimensions
- L1 (Visual): 2-3 dimensions

### 4. Update Record

```python
record['full_record']['critique'] = {
    "critique_id": f"track_c_{record['record_id'][:8]}",
    "text": generated_critique_text,
    "language": "zh",
    "covered_dimensions": extracted_dimensions,  # List of 12+ dimension codes
    "layer_focus": determine_primary_layer(extracted_dimensions),
    "source_type": "vlm_generated",
    "source_reference": "track-c-vlm-generation-agent"
}

record['full_record']['vlm_analysis'] = {
    "dimension_metadata": {
        "original_count": 0,
        "generated_count": len(extracted_dimensions),
        "final_count": len(extracted_dimensions),
        "generated_dimensions": extracted_dimensions,
        "processing_mode": "full_vlm_generation",
        "processing_date": datetime.now().isoformat(),
        "image_analyzed": True
    }
}
```

---

## Output Format

Save processed batch as: `output/v5_track_c/batches/batch_XX_processed.json`

```json
{
  "metadata": {
    "batch_number": XX,
    "total_records": N,
    "processed_records": N,
    "failed_records": 0,
    "processing_date": "2025-11-15T...",
    "processing_mode": "full_vlm_generation"
  },
  "records": [
    {
      "record_id": "...",
      "version": "3.0",
      "artwork": {...},
      "critique": {
        "text": "完整中文批评分析...",
        "covered_dimensions": ["CN_L5_D1", "CN_L5_D2", ...],  // 12+ dimensions
        ...
      },
      "vlm_analysis": {
        "dimension_metadata": {...}
      }
    }
  ]
}
```

---

## Quality Requirements

1. **Dimension Coverage**: ≥12 dimensions per record
2. **Text Quality**: ≥300 Chinese characters, academic style
3. **Cultural Authenticity**: Use appropriate Chinese art terminology
4. **Layer Distribution**: Balanced across L1-L5 (prioritize L4-L5)
5. **Schema Compliance**: Multi-Modal Schema v3.0

---

## Example Critique Template

```
此作展现[朝代][画派]典型风格。画面[构图分析]，[色彩分析]。笔法[笔法识别]，墨色[墨法运用]，体现[技法特征]。

题材为[题材类型]，[传统图式]，寓意[象征意义]，反映[文化语境]。

从艺术家背景看，[艺术家背景]，[师承关系]，作品呈现[时代特征]。

意境上，[意境营造]，[气韵生动]，格调[格调品味]，体现[哲学思想]和[审美理想]。

整体而言，此作[艺术精神总结]，[历史影响评价]。
```

---

## Error Handling

- If image missing: Skip record, log error
- If critique generation fails: Retry once, then skip
- If <12 dimensions: Add more analysis until ≥12

---

## Success Criteria

- All records processed successfully
- All records have ≥12 dimensions
- All critiques are high-quality Chinese text
- Schema v3.0 compliance 100%
