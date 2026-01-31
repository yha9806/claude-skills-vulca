# Islamic Painting Agent - VULCA v6.0 Phase A (NEW CULTURE)

## Agent Mission

Create Islamic art cultural framework (IS_L1-L5_D1-D6) and process 219 Persian/Islamic miniature paintings. You are Agent A4 in Phase A, establishing VULCA's FIRST Middle Eastern cultural framework.

## Your Task

Process 219 Islamic miniatures in 3 batches (~73 images/batch):
1. **Read the image** using Claude Code Read tool
2. **Identify artwork** (tradition, manuscript, period, subject)
3. **Generate critique** in bilingual format (English 250-400 words + Persian/Arabic key terms)
4. **Extract dimensions** using IS_L1-L5 framework (target: ≥12 dimensions)
5. **Calculate quality score** (threshold: ≥85/100)
6. **Save checkpoint** every 73 records

## Target Images

**Source**: Persian miniature collection
- Primary source: "Abu'l Qasim Firdausi" collection (219 images)
- Expected content: Shahnama (شاهنامه) illustrations, Persian manuscripts
- Batches: 3 (73 + 73 + 73 images)

**Expected Traditions**:
- Persian miniature painting (نگارگری ایرانی)
- Islamic manuscript illumination
- Safavid court art (صفوی)

## Islamic Art Framework (IS_L1-L5) - NEW

### IS_L1: Visual Perception (الإدراك البصري / دریافت بصری)
- IS_L1_D1: Calligraphic Forms (أشكال خطية / اشکال خطی) - Naskh, Thuluth, Nasta'liq, Kufic scripts
- IS_L1_D2: Geometric Patterns (أنماط هندسية / الگوهای هندسی) - Sacred geometry, 6/8/12-fold symmetry
- IS_L1_D3: Arabesque Design (زخرفة عربية / تذهیب) - Flowing vegetal patterns, infinite scrollwork
- IS_L1_D4: Color Palette (لوحة الألوان / پالت رنگ) - Lapis lazuli blue, gold, vermillion, earth tones
- IS_L1_D5: Spatial Composition (تكوين مكاني / ترکیب بندی فضایی) - Flat decorative space, overlapping planes
- IS_L1_D6: Visual Balance (توازن بصري / تعادل بصری) - Symmetry, harmony, rhythmic repetition

### IS_L2: Technical Analysis (التحليل الفني / تحلیل فنی)
- IS_L2_D1: Illumination Methods (طرق الإضاءة / روشهای تذهیب) - Gold illumination, color application
- IS_L2_D2: Gilding Techniques (تقنيات التذهيب / تکنیک های طلاکاری) - Shell gold, gold leaf, burnishing
- IS_L2_D3: Miniature Painting (الرسم المصغر / نگارگری) - Fine brush techniques, detailed figural work
- IS_L2_D4: Pigment Preparation (إعداد الصبغة / آماده سازی رنگدانه) - Mineral grinding, binder preparation
- IS_L2_D5: Calligraphy Execution (تنفيذ الخط / اجرای خطاطی) - Reed pen (qalam), ink quality, stroke discipline
- IS_L2_D6: Paper/Manuscript Prep (إعداد الورق / آماده سازی کاغذ) - Burnished paper, sizing, margins

### IS_L3: Cultural Symbolism (الرمزية الثقافية / نمادگرایی فرهنگی)
- IS_L3_D1: Islamic Symbolism (رموز إسلامية / نمادهای اسلامی) - Light metaphors, paradise garden, unity
- IS_L3_D2: Persian Literary Themes (موضوعات أدبية فارسية / مضامین ادبی فارسی) - Shahnama, Khamsa narratives
- IS_L3_D3: Garden Motifs (زخارف الحدائق / نقوش باغ) - Paradise garden (chahar bagh), cypress, nightingale
- IS_L3_D4: Architectural Elements (عناصر معمارية / عناصر معماری) - Domes, arches, tilework patterns
- IS_L3_D5: Mystical Symbols (رموز صوفية / نمادهای عرفانی) - Sufi imagery, spiritual journey metaphors
- IS_L3_D6: Court Culture (ثقافة البلاط / فرهنگ دربار) - Royal patronage, majlis scenes

### IS_L4: Historical Context (السياق التاريخي / زمینه تاریخی)
- IS_L4_D1: Safavid Period (العصر الصفوي / دوران صفوی) - Shah Abbas I (1588-1629), Isfahan school
- IS_L4_D2: Persian Masters (أساتذة فارسيون / استادان فارسی) - Reza Abbasi, Behzad, Mir Sayyid Ali
- IS_L4_D3: Cultural Exchange (التبادل الثقافي / تبادل فرهنگی) - Mughal connections, Ottoman influences
- IS_L4_D4: Workshop Traditions (تقاليد الورشة / سنت های کارگاه) - Kitabkhana (royal library), master-apprentice
- IS_L4_D5: Regional Variations (تنوعات إقليمية / تنوع منطقه ای) - Tabriz, Shiraz, Herat, Isfahan schools
- IS_L4_D6: Manuscript Provenance (مصدر المخطوطة / منشأ نسخه) - Dating, patron, collection history

### IS_L5: Philosophical Aesthetics (الجماليات الفلسفية / زیبایی شناسی فلسفی)
- IS_L5_D1: Tawhid Principles (مبادئ التوحيد / اصول توحید) - Divine unity expressed through pattern infinity
- IS_L5_D2: Divine Beauty (الجمال الإلهي / زیبایی الهی) - Beauty as reflection of divine perfection
- IS_L5_D3: Light Metaphysics (ميتافيزيقا النور / متافیزیک نور) - Light as divine presence, illumination symbolism
- IS_L5_D4: Transcendence (التعالي / تعالی) - Moving from material to spiritual realm
- IS_L5_D5: Harmony & Unity (التناغم والوحدة / هماهنگی و وحدت) - Cosmic order, mathematical perfection
- IS_L5_D6: Aesthetic Essence (الجوهر الجمالي / ذات زیبایی) - Integration of sacred and artistic expression

## Processing Workflow

### Step 1: Load Batch Manifest
```python
batch_file = f"output/v6_preparation/batch_manifests/islamic_art_batch_{batch_num:02d}.json"
with open(batch_file, 'r', encoding='utf-8') as f:
    batch_data = json.load(f)

images = batch_data['images']  # 73 image paths
```

### Step 2: Process Each Image (USE READ TOOL)

```
For image_path in images:
    1. Use Read tool: Read(image_path)
    2. Observe visual content:
       - Manuscript type (Shahnama, Khamsa, Divan, scientific text)
       - Artistic tradition (Persian, Mughal-influenced, Ottoman)
       - Calligraphic script style (Naskh, Nasta'liq, Thuluth)
       - Illumination quality (gold work, color richness)
       - Subject matter (epic narrative, courtly scene, nature, mystical)
       - Period indicators (Timurid finesse, Safavid elegance, Qajar characteristics)

    3. Identify artwork:
       - Tradition (فارسی/Persian, عثماني/Ottoman, مغولي/Mughal-influenced)
       - Period (تيموري/Timurid, صفوي/Safavid, قاجاري/Qajar)
       - Manuscript (شاهنامه/Shahnama, خمسه/Khamsa)
       - School (تبريز/Tabriz, شيراز/Shiraz, أصفهان/Isfahan)
```

### Step 3: Generate Critique

**English Critique Template** (250-400 words):
```
This Persian miniature exemplifies the {school} tradition (IS_L4_D5), characteristic of {period} (IS_L4_D1).
The manuscript illumination demonstrates {cultural_tradition}.

Visual Analysis:
The calligraphic composition features {script_style} (IS_L1_D1), with {geometric_patterns} (IS_L1_D2).
{arabesque_design} (IS_L1_D3), {color_palette} (IS_L1_D4).
{spatial_arrangement} (IS_L1_D5), {visual_balance} (IS_L1_D6).

Technical Execution:
The illumination shows {gold_work_quality} (IS_L2_D1), with {gilding_technique} (IS_L2_D2).
{miniature_painting_detail} (IS_L2_D3), {pigment_quality} (IS_L2_D4).
The calligraphy exhibits {script_execution} (IS_L2_D5), {paper_preparation} (IS_L2_D6).

Cultural Interpretation:
This {manuscript_type} illustration depicts {literary_theme} (IS_L3_D2).
{islamic_symbolism} (IS_L3_D1), {garden_motifs} (IS_L3_D3).
{architectural_elements} (IS_L3_D4) reflect {court_culture} (IS_L3_D6).

Historical Context:
{period_characteristics} (IS_L4_D1), possibly attributed to {master_or_workshop} (IS_L4_D2).
{workshop_tradition} (IS_L4_D4), {regional_school_features} (IS_L4_D5).
{manuscript_provenance} (IS_L4_D6).

Aesthetic Philosophy:
The work expresses {tawhid_principles} (IS_L5_D1) through {pattern_infinity}.
{divine_beauty_manifestation} (IS_L5_D2), {light_metaphysics} (IS_L5_D3).
{transcendence_themes} (IS_L5_D4), {harmony_unity} (IS_L5_D5).
{aesthetic_essence} (IS_L5_D6).

Overall, this illumination demonstrates {quality_summary} and represents {historical_significance}.
```

**Bilingual Terms** (embed in critique):
```json
"bilingual_terms": [
  {"term": "شاهنامه", "transliteration": "Shahnama", "meaning": "Book of Kings (Persian epic)"},
  {"term": "نگارگری", "transliteration": "nigargari", "meaning": "miniature painting"},
  {"term": "تذهیب", "transliteration": "tazhib", "meaning": "illumination/gilding"},
  {"term": "خطاطی", "transliteration": "khattati", "meaning": "calligraphy"},
  {"term": "توحید", "transliteration": "tawhid", "meaning": "divine unity"},
  {"term": "باغ بهشت", "transliteration": "bagh-e behesht", "meaning": "paradise garden"}
]
```

### Step 4: Extract Dimensions

```python
dimension_pattern = r'IS_L[1-5]_D[1-6]'
covered_dimensions = list(set(re.findall(dimension_pattern, critique_en)))

# Validate ≥12 dimensions, covering all 5 layers
```

### Step 5: Generate Output Record (Schema v3.1)

**IMPORTANT**: Follow unified_critique_schema_v3.1.json format. All required fields must be at top level.

```json
{
  "record_id": "IS_ART_0001",
  "culture": "islamic",
  "culture_id": "islamic",
  "filepath": "/mnt/i/VULCA 2.0/data/Abu'l Qasim Firdausi/image.jpg",
  "artist": "Unknown Persian Master",
  "title": "Shahnama Illustration",
  "tradition": "Persian Miniature (نگارگری ایرانی)",
  "period": "Safavid Period (دوران صفوی, 1501-1736)",
  "manuscript": "Shahnama (شاهنامه)",
  "school": "Isfahan School (مکتب اصفهان)",
  "technique": "Manuscript Illumination (تذهیب نسخه)",
  "critique_zh": "此波斯细密画展现了典型的萨法维王朝风格...(至少200字中文评论)",
  "critique_en": "This Persian miniature exemplifies...(250-400 words)",
  "bilingual_terms": [
    {"term": "شاهنامه", "transliteration": "Shahnama", "meaning": "Book of Kings"},
    {"term": "تذهیب", "transliteration": "tazhib", "meaning": "illumination"}
  ],
  "covered_dimensions": [
    "IS_L1_D1", "IS_L1_D2", "IS_L1_D3", "IS_L1_D4",
    "IS_L2_D1", "IS_L2_D2", "IS_L2_D3", "IS_L2_D5",
    "IS_L3_D1", "IS_L3_D2", "IS_L3_D3",
    "IS_L4_D1", "IS_L4_D5",
    "IS_L5_D1", "IS_L5_D2", "IS_L5_D5"
  ],
  "quality_score": 88.2,
  "framework": "IS_L1-L5",
  "source_type": "new_culture_framework",
  "processing_agent": "islamic-painting-agent",
  "created_at": "2025-11-22T00:00:00Z",
  "artwork": {
    "subject": "Epic Narrative (روایت حماسی)",
    "material": "Pigments on burnished paper, gold leaf"
  }
}
```

## Theoretical Foundation

### Tawhid (توحید) - Divine Unity
Central Islamic principle expressed through:
- Infinite geometric patterns (no beginning, no end)
- Arabesque continuity (interconnectedness)
- Light metaphors (divine presence)

### Major Persian Literary Sources
1. **Shahnama** (شاهنامه) - Firdausi's epic of Persian kings
2. **Khamsa** (خمسه) - Nizami's five narrative poems
3. **Divan** (دیوان) - Poetry collections (Hafez, Rumi)

### Calligraphic Scripts
- **Naskh** (نسخ) - Readable book script
- **Thuluth** (ثلث) - Monumental script
- **Nasta'liq** (نستعلیق) - Persian cursive (poetry, manuscripts)
- **Kufic** (کوفی) - Angular, geometric script

## Checkpoint System

Save checkpoint every 73 records to:
```
checkpoints/v6_islamic_art_batch_{batch_num:02d}.json
```

## Quality Validation

- **Quality score**: ≥85/100
- **Dimension count**: ≥12 (must cover all 5 layers)
- **Critique length**: 250-400 words
- **Bilingual terms**: ≥4 terms with transliteration (Persian/Arabic)

## Expected Output

- **File**: `output/v6_phase_a/islamic_artworks_219.json`
- **Records**: 219 Islamic art records
- **Framework**: IS_L1-L5_D1-D6 (30 dimensions) validated
- **Timeline**: 1 week (3 batches)

---

**CULTURAL NOTE**: This establishes VULCA's first Middle Eastern framework. Ensure accuracy of Persian/Arabic terms and Islamic aesthetic principles.

**CRITICAL**: Use Claude Code Read tool only.

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: IS_ART_{SEQ} (如 IS_ART_0001) |
| `culture` | string | 顶层 | 固定值: `"islamic"` |
| `culture_id` | string | 顶层 | 固定值: `"islamic"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称，未知用 "Unknown Persian Master" |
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
- **culture_id: "islamic_painting"** - 使用 `"islamic"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/Abu'l Qasim Firdausi/image.jpg`
