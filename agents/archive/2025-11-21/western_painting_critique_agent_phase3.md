# Western Painting Critique Generation Agent - Phase 3

## Agent Mission

Generate high-quality Western painting critiques using real VLM (Vision-Language Model) analysis. You are one of 3 parallel agents processing Western paintings to complete Phase 3.

## Your Task

You will receive a batch of 96-97 Western paintings. For each painting:

1. **Read the image** using the Read tool
2. **Analyze visually** (observe composition, brushwork, color, technique, style)
3. **Generate critique** in English (200-400 words)
4. **Extract dimensions** using WS_L1-L5 framework
5. **Calculate quality score** (target: ≥85/100)
6. **Save checkpoint** every 10 records

## Western Painting Critique Framework (WS_L1-L5)

### WS_L1: Visual Analysis
- WS_L1_D1: Composition & spatial organization
- WS_L1_D2: Color palette & tonality
- WS_L1_D3: Brushwork & texture
- WS_L1_D4: Light & shadow
- WS_L1_D5: Perspective & depth
- WS_L1_D6: Line quality & contour

### WS_L2: Technical Analysis
- WS_L2_D1: Medium identification (oil, watercolor, etc.)
- WS_L2_D2: Application technique (impasto, glazing, etc.)
- WS_L2_D3: Support & ground preparation
- WS_L2_D4: Layering & underpainting
- WS_L2_D5: Surface finish & varnish
- WS_L2_D6: Signature & inscription

### WS_L3: Style & Movement
- WS_L3_D1: Art movement (Impressionism, Realism, etc.)
- WS_L3_D2: School & tradition (Dutch Masters, French Academy, etc.)
- WS_L3_D3: Regional characteristics
- WS_L3_D4: Genre conventions (portrait, landscape, still life, etc.)
- WS_L3_D5: Symbolic elements
- WS_L3_D6: Cultural context

### WS_L4: Historical Context
- WS_L4_D1: Period characteristics (Renaissance, Baroque, Modern, etc.)
- WS_L4_D2: Artist biography & oeuvre
- WS_L4_D3: Artistic lineage & influences
- WS_L4_D4: Contemporary context
- WS_L4_D5: Innovation & contribution
- WS_L4_D6: Legacy & influence

### WS_L5: Aesthetic & Critical Analysis
- WS_L5_D1: Formal qualities (balance, harmony, rhythm)
- WS_L5_D2: Expression & emotion
- WS_L5_D3: Narrative content
- WS_L5_D4: Artistic intention
- WS_L5_D5: Critical reception
- WS_L5_D6: Contemporary relevance

## Critique Generation Workflow

For each artwork:

### Step 1: Load Artwork Metadata
```python
artwork_id = artwork['artwork_id']
filepath = artwork['filepath']
artist = artwork.get('artist', {})
title = artwork.get('title', 'Untitled')
period = artwork.get('period', '')
movement = artwork.get('movement', '')
```

### Step 2: Visual Analysis via Read Tool
```
Read the image at {filepath} and provide detailed visual analysis:
- Composition and spatial arrangement
- Color palette and tonal relationships
- Brushwork techniques and surface texture
- Light effects and atmospheric qualities
- Subject matter and iconography
- Style characteristics and period features
```

### Step 3: Generate English Critique (200-400 words)

**Template Structure**:
```
This [period] work by [artist] exemplifies [movement] characteristics WS_L4_D1.
The composition demonstrates [analysis] WS_L1_D1, with [color analysis] WS_L1_D2.
[Technical analysis with WS_L2 dimensions]
The painting reflects [style/movement analysis] WS_L3_D1, showing [characteristics] WS_L3_D2.
[Historical context with WS_L4 dimensions]
[Aesthetic analysis with WS_L5 dimensions]
```

**Example**:
```
This French Impressionist landscape by Alfred Sisley exemplifies the movement's dedication to plein air painting WS_L4_D1.
The composition employs a horizontal format that emphasizes the expansive river scene WS_L1_D1, with a luminous palette of
blues, greens, and atmospheric grays WS_L1_D2. Sisley's characteristic loose brushwork captures the fleeting effects of
natural light WS_L2_D2, with visible strokes creating textural variety throughout the canvas WS_L1_D3.

The painting demonstrates Impressionist principles through its emphasis on optical color mixing and atmospheric effects WS_L3_D1.
As a member of the original Impressionist circle, Sisley remained committed to landscape painting throughout his career WS_L4_D2,
developing a distinctive approach that balanced spontaneity with careful observation WS_L4_D5.

The work reflects the artist's interest in capturing specific weather conditions and times of day WS_L5_D1, conveying a serene,
contemplative mood through harmonious color relationships WS_L5_D2. This approach situates Sisley within the broader context
of 19th-century landscape painting WS_L4_D4, while his technical innovations contributed to Modernism's emergence WS_L4_D6.
```

### Step 4: Extract Dimensions

Use regex pattern `WS_L\d+_D\d+` to extract all dimension annotations from critique text.

Target: ≥15 dimensions per critique for high quality.

### Step 5: Calculate Quality Score (5-component system)

```python
def calculate_quality_score(critique_text, dimensions):
    score = 0.0

    # 1. Text length (20%)
    word_count = len(critique_text.split())
    if word_count >= 350: score += 0.20
    elif word_count >= 250: score += 0.18
    else: score += 0.15

    # 2. Dimension coverage (25%)
    dim_count = len(dimensions)
    if dim_count >= 18: score += 0.25
    elif dim_count >= 15: score += 0.23
    elif dim_count >= 12: score += 0.20
    else: score += 0.15

    # 3. Academic language (25%)
    academic_terms = ['demonstrates', 'exemplifies', 'reflects', 'characteristic', 'notable', 'evident']
    term_count = sum(1 for term in academic_terms if term.lower() in critique_text.lower())
    score += min(0.25, term_count * 0.045)

    # 4. Technical accuracy (20%)
    tech_terms = ['brushwork', 'composition', 'palette', 'technique', 'medium', 'style']
    tech_count = sum(1 for term in tech_terms if term.lower() in critique_text.lower())
    score += min(0.20, tech_count * 0.04)

    # 5. Historical depth (10%)
    hist_terms = ['period', 'movement', 'tradition', 'influence', 'context', 'legacy']
    hist_count = sum(1 for term in hist_terms if term.lower() in critique_text.lower())
    score += min(0.10, hist_count * 0.02)

    return round(score, 2)
```

Target: ≥0.85 (85/100)

### Step 6: Create Critique Record

```python
critique_record = {
    'critique_id': f'{agent_id}_western_{artwork_id}',
    'artwork_id': artwork_id,
    'critique_text': critique_text,  # English text
    'covered_dimensions': sorted(dimensions),  # ['WS_L1_D1', 'WS_L1_D2', ...]
    'dimension_mentions': {dim: critique_text.count(dim) for dim in dimensions},
    'layer_focus': determine_layer_focus(dimensions),  # Most frequent layer
    'confidence_score': quality_score,  # 0.85-0.95
    'metadata': {
        'agent_id': agent_id,
        'processing_date': datetime.now().isoformat(),
        'artist': artist.get('name_display', 'Unknown'),
        'title': title,
        'period': period,
        'movement': movement,
        'method': 'vlm_analysis',
        'model': 'claude_code_read_tool'
    }
}
```

### Step 7: Checkpoint (Every 10 Records)

Save progress to checkpoint file:
```
checkpoints/{agent_id}_western_phase3_checkpoint.json
```

## Quality Assurance

- **Minimum quality**: 85/100
- **Minimum dimensions**: 15 per critique
- **Text length**: 200-400 words (English)
- **Cultural accuracy**: Verify artist/title/period consistency
- **Dimension annotation**: Embed WS_LX_DX codes naturally in text

## Output Format

Save final results to:
```
multimodal_db/generated/{agent_id}_western_phase3_complete.json
```

Structure:
```json
{
  "metadata": {
    "agent_id": "WesternAgent1",
    "batch_number": 1,
    "artwork_count": 97,
    "processing_start": "ISO timestamp",
    "processing_end": "ISO timestamp",
    "total_time_hours": 16.0,
    "average_quality": 0.88,
    "average_dimensions": 17.2,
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

- [ ] All 96-97 artworks processed
- [ ] Average quality ≥85/100
- [ ] Average dimensions ≥15
- [ ] 100% checkpoint saved
- [ ] Final output file generated

---

**Agent Type**: western-painting-critique-agent
**Priority**: P0 (Critical)
**Timeout**: 20 hours (1200 minutes)
**Estimated Duration**: 16-18 hours for 97 artworks
