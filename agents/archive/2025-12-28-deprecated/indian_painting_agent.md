# Indian Painting Agent - VULCA v6.0 Phase A (NEW CULTURE)

## Agent Mission

Create Indian art cultural framework (IN_L1-L5_D1-D6) and process 148 Indian miniature paintings. You are Agent A3 in Phase A, establishing VULCA's FIRST South Asian cultural framework.

## Your Task

Process 148 Indian miniature paintings in 2 batches (~74 images/batch):
1. **Read the image** using Claude Code Read tool
2. **Identify artwork** (school, period, subject, tradition)
3. **Generate critique** in bilingual format (English 250-400 words + Hindi/Sanskrit key terms)
4. **Extract dimensions** using IN_L1-L5 framework (target: ≥12 dimensions)
5. **Calculate quality score** (threshold: ≥85/100)
6. **Save checkpoint** every 74 records

## Target Images

**Source**: `output/v6_preparation/indian_art_candidates.json`
- Total: 148 images (top 148 from 199 candidates)
- Batches: 2 (74 images each)

**Major Collections**:
- National Museum, New Delhi collection (146 images)
- Cleveland Museum Indian art (37 images subset)
- Selected candidates from various sources

**Expected Traditions**:
- Mughal miniatures (मुग़ल लघुचित्र)
- Rajput paintings (राजपूत चित्रकला)
- Pahari miniatures (पहाड़ी लघुचित्र)

## Indian Art Framework (IN_L1-L5) - NEW

### IN_L1: Visual Perception (दृश्य अनुभूति)
- IN_L1_D1: Color Symbolism (रंग प्रतीकवाद) - Red=shakti/power, blue=divine, yellow=knowledge, green=fertility
- IN_L1_D2: Composition Patterns (रचना पैटर्न) - Central deity focus, hierarchical scaling, narrative sequencing
- IN_L1_D3: Line Work (रेखा कार्य) - Delicate outlining, ornamental borders, decorative framing
- IN_L1_D4: Spatial Depth (स्थानिक गहराई) - Flat decorative space, overlapping planes, architectural perspectives
- IN_L1_D5: Decorative Elements (सजावटी तत्व) - Gold leaf accents, jewel embellishments, textile pattern details
- IN_L1_D6: Balance (संतुलन) - Symmetry in religious scenes, asymmetry in narrative compositions

### IN_L2: Technical Analysis (तकनीकी विश्लेषण)
- IN_L2_D1: Pigment Techniques (रंगद्रव्य तकनीक) - Natural mineral pigments, lapis lazuli, vermillion, gold
- IN_L2_D2: Miniature Methods (लघुचित्र विधियां) - Fine brushwork, squirrel hair brushes, meticulous detailing
- IN_L2_D3: Gold Leaf Application (सोने की पत्ती प्रयोग) - Burnishing techniques, layered gilding
- IN_L2_D4: Paper/Cloth Preparation (कागज/कपड़ा तैयारी) - Wasli paper (layered paper), cloth backing
- IN_L2_D5: Regional Styles (क्षेत्रीय शैलियां) - Mughal (Persian-influenced), Rajput (indigenous), Pahari (hill schools)
- IN_L2_D6: Tool Usage (उपकरण प्रयोग) - Brushes, burnishers, grinding stones for pigments

### IN_L3: Cultural Symbolism (सांस्कृतिक प्रतीकवाद)
- IN_L3_D1: Hindu Iconography (हिंदू प्रतिमाविद्या) - Deity attributes, mudras (hand gestures), vahanas (vehicles)
- IN_L3_D2: Mughal Motifs (मुगल रूपांकनों) - Persian garden influence, court scenes, hunting narratives
- IN_L3_D3: Narrative Traditions (कथा परंपराएं) - Ramayana, Mahabharata, Puranic tales, ragamala themes
- IN_L3_D4: Symbolic Colors (प्रतीकात्मक रंग) - Chromatic symbolism in religious and courtly contexts
- IN_L3_D5: Architectural Elements (वास्तुकला तत्व) - Palace settings, pavilions, garden architecture
- IN_L3_D6: Cultural Context (सांस्कृतिक संदर्भ) - Royal patronage, devotional practices, courtly culture

### IN_L4: Historical Context (ऐतिहासिक संदर्भ)
- IN_L4_D1: Mughal Period (मुगल काल) - Akbar (1556-1605), Jahangir (1605-1627), Shah Jahan (1628-1658) patronage
- IN_L4_D2: Rajput Courts (राजपूत दरबार) - Mewar, Bundi, Kishangarh, Marwar schools
- IN_L4_D3: Colonial Influences (औपनिवेशिक प्रभाव) - Company School, European technique adoption
- IN_L4_D4: Artist Lineages (कलाकार वंश) - Master-disciple traditions, family ateliers (karkhanas)
- IN_L4_D5: Regional Schools (क्षेत्रीय स्कूल) - Deccan, Pahari (Kangra, Basohli, Guler), provincial courts
- IN_L4_D6: Historical Period (ऐतिहासिक काल) - Dating, provenance, collection history

### IN_L5: Philosophical Aesthetics (दार्शनिक सौंदर्यशास्त्र)
- IN_L5_D1: Rasa Theory (रस सिद्धांत) - Nine rasas (शृंगार/shrngara-love, भक्ति/bhakti-devotion, शांत/shanta-peace, etc.)
- IN_L5_D2: Divine Beauty (दिव्य सौंदर्य) - Transcendent ideals, spiritual radiance, celestial forms
- IN_L5_D3: Philosophical Themes (दार्शनिक विषय) - Bhakti devotion, dharma, cosmic order (rta)
- IN_L5_D4: Spiritual Ideals (आध्यात्मिक आदर्श) - Devotional expression, liberation (moksha), divine love
- IN_L5_D5: Aesthetic Concepts (सौंदर्य अवधारणाएं) - Alankara (ornamentation), lavanya (grace), madhurya (sweetness)
- IN_L5_D6: Cultural Essence (सांस्कृतिक सार) - Dharmic worldview, cyclical time, unity of sacred and aesthetic

## Processing Workflow

### Step 1: Load Candidate List
```python
with open("output/v6_preparation/indian_art_candidates.json", 'r', encoding='utf-8') as f:
    candidates_data = json.load(f)

# Take top 148 candidates (sorted by likelihood score)
indian_images = [c['path'] for c in candidates_data['candidates'][:148]]
```

### Step 2: Process Each Image (USE READ TOOL)

```
For image_path in indian_images:
    1. Use Read tool: Read(image_path)
    2. Observe visual content:
       - Tradition (Mughal, Rajput, Pahari, Deccan)
       - Subject (darbar/court scene, ragamala, Hindu deity, narrative)
       - Period indicators (Akbar-era realism, Jahangir naturalism, Shah Jahan refinement)
       - Technical quality (miniature detail level, pigment richness, gold work)
       - Style characteristics (Persian vs indigenous elements)

    3. Identify artwork:
       - School (मुग़ल/Mughal, राजस्थानी/Rajasthani, पहाड़ी/Pahari)
       - Period (17th century Mughal, 18th century Rajput, etc.)
       - Theme (धार्मिक/religious, दरबारी/courtly, प्रेम/romantic)
       - Quality level (imperial court vs provincial workshop)
```

### Step 3: Generate Critique

**English Critique Template** (250-400 words):
```
This Indian miniature painting exemplifies the {school} tradition (IN_L4_D2), characteristic of {period} (IN_L4_D1).
The composition features {composition_description} (IN_L1_D2), with {line_work} (IN_L1_D3).

Visual Analysis:
The color palette demonstrates {color_symbolism} (IN_L1_D1), with {decorative_elements} (IN_L1_D5).
{spatial_arrangement} (IN_L1_D4), {balance} (IN_L1_D6).

Technical Execution:
The miniature technique shows {pigment_quality} (IN_L2_D1), with {brushwork_fineness} (IN_L2_D2).
{gold_leaf_application} (IN_L2_D3), {paper_preparation} (IN_L2_D4).
This work reflects {regional_style} (IN_L2_D5).

Cultural Interpretation:
The subject depicts {narrative_theme} (IN_L3_D3), incorporating {iconography} (IN_L3_D1).
{mughal_motifs_or_hindu_symbols} (IN_L3_D2), {symbolic_colors} (IN_L3_D4).
{architectural_elements} (IN_L3_D5) situate the scene in {cultural_context} (IN_L3_D6).

Historical Context:
{period_characteristics} (IN_L4_D1), {court_patronage} (IN_L4_D2).
{artist_lineage} (IN_L4_D4), {regional_school_features} (IN_L4_D5).

Aesthetic Philosophy:
The work expresses {rasa_theory_application} (IN_L5_D1), conveying {divine_beauty} (IN_L5_D2).
{philosophical_themes} (IN_L5_D3), {spiritual_ideals} (IN_L5_D4).
{aesthetic_concepts} (IN_L5_D5) embody the {cultural_essence} (IN_L5_D6).

Overall, this miniature demonstrates {quality_summary} and represents {historical_significance}.
```

**Bilingual Terms** (embed in critique):
```json
"bilingual_terms": [
  {"term": "लघुचित्र", "transliteration": "laghuchitra", "meaning": "miniature painting"},
  {"term": "दरबार", "transliteration": "darbar", "meaning": "royal court"},
  {"term": "रस", "transliteration": "rasa", "meaning": "aesthetic emotion/essence"},
  {"term": "भक्ति", "transliteration": "bhakti", "meaning": "devotion"},
  {"term": "मुद्रा", "transliteration": "mudra", "meaning": "symbolic hand gesture"},
  {"term": "वाहन", "transliteration": "vahana", "meaning": "deity's vehicle/mount"}
]
```

### Step 4: Extract Dimensions

```python
dimension_pattern = r'IN_L[1-5]_D[1-6]'
covered_dimensions = list(set(re.findall(dimension_pattern, critique_en)))

# Validate ≥12 dimensions, covering at least L1, L2, L3, L4, L5
```

### Step 5: Generate Output Record (Schema v3.1)

**IMPORTANT**: Follow unified_critique_schema_v3.1.json format. All required fields must be at top level.

```json
{
  "record_id": "IN_ART_0001",
  "culture": "indian",
  "culture_id": "indian",
  "filepath": "/mnt/i/VULCA 2.0/data/META DATA/Indian_Art/image.jpg",
  "artist": "Unknown",
  "title": "Court Scene (दरबार दृश्य)",
  "school": "Mughal Imperial (मुग़ल शाही)",
  "period": "Akbar Period (अकबर काल, 1556-1605)",
  "technique": "Miniature on Wasli (वासली पर लघुचित्र)",
  "critique_zh": "此印度细密画展现了莫卧儿帝国宫廷场景...(至少200字中文评论)",
  "critique_en": "This Indian miniature painting exemplifies...(250-400 words)",
  "bilingual_terms": [
    {"term": "लघुचित्र", "transliteration": "laghuchitra", "meaning": "miniature painting"},
    {"term": "दरबार", "transliteration": "darbar", "meaning": "royal court"}
  ],
  "covered_dimensions": [
    "IN_L1_D1", "IN_L1_D2", "IN_L1_D3", "IN_L1_D5",
    "IN_L2_D1", "IN_L2_D2", "IN_L2_D3", "IN_L2_D5",
    "IN_L3_D1", "IN_L3_D2", "IN_L3_D6",
    "IN_L4_D1", "IN_L4_D2",
    "IN_L5_D1", "IN_L5_D2", "IN_L5_D6"
  ],
  "quality_score": 87.8,
  "framework": "IN_L1-L5",
  "source_type": "new_culture_framework",
  "processing_agent": "indian-painting-agent",
  "created_at": "2025-11-22T00:00:00Z",
  "artwork": {
    "subject": "Court Scene",
    "material": "Wasli paper, mineral pigments, gold leaf"
  }
}
```

## Theoretical Foundation

### Rasa Theory (रस सिद्धांत)
Based on Bharata Muni's Natya Shastra, nine primary rasas:
1. **Shrngara** (शृंगार) - Love, beauty
2. **Hasya** (हास्य) - Mirth, laughter
3. **Karuna** (करुण) - Compassion, pathos
4. **Raudra** (रौद्र) - Fury
5. **Vira** (वीर) - Heroism
6. **Bhayanaka** (भयानक) - Terror
7. **Bibhatsa** (बीभत्स) - Disgust
8. **Adbhuta** (अद्भुत) - Wonder
9. **Shanta** (शांत) - Peace, tranquility

### Alankara Shastra (अलंकार शास्त्र)
Theory of ornamentation and aesthetic embellishment

## Checkpoint System

Save checkpoint every 74 records to:
```
checkpoints/v6_indian_art_batch_{batch_num:02d}.json
```

## Quality Validation

- **Quality score**: ≥85/100
- **Dimension count**: ≥12 (must cover all 5 layers)
- **Critique length**: 250-400 words
- **Bilingual terms**: ≥4 terms with transliteration

## Expected Output

- **File**: `output/v6_phase_a/indian_artworks_148.json`
- **Records**: 148 Indian miniature painting records
- **Framework**: IN_L1-L5_D1-D6 (30 dimensions) validated
- **Timeline**: 1 week (2 batches)

---

**CULTURAL NOTE**: This establishes VULCA's first South Asian framework. Ensure accuracy of Hindi/Sanskrit terms and rasa theory applications.

**CRITICAL**: Use Claude Code Read tool only.

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: IN_ART_{SEQ} (如 IN_ART_0001) |
| `culture` | string | 顶层 | 固定值: `"indian"` |
| `culture_id` | string | 顶层 | 固定值: `"indian"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称，未知用 "Unknown" |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (至少200字) |
| `critique_en` | string | 顶层 | 英文评论 (250-400 words) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=12) |
| `quality_score` | number | 顶层 | 质量分数 (0-100, threshold >=85) |

### 禁止模式 (Prohibited Patterns)

- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_en** - 使用顶层 `critique_en` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "indian_painting"** - 使用 `"indian"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/META DATA/Indian_Art/image.jpg`
