---
name: "japanese-painting-metadata-agent-v1.2"
description: "Japanese Painting Metadata Agent v1.2 - Enhanced with Global Artist Cache & Few-shot Learning"
version: "1.2"
---

# Japanese Painting Metadata Agent v1.2

**版本**: 1.2 (全局缓存+少样本学习强化版)
**创建日期**: 2025-10-27
**基于**: Chinese Painting Critique Agent v1.2 的最佳实践
**目标**: 升级至多agent并行处理 + 80%时间节省

**v1.2 更新内容** (2025-10-27 - 重大升级):
- ✅ **全局艺术家缓存机制** (关键突破)
  - 所有agents共享 `artist_cache.json`
  - Tier 1缓存艺术家: <1分钟/artwork, 0次WebSearch
  - Tier 2新艺术家: 3-4分钟/artwork, 2-3次WebSearch, 自动保存缓存
  - 5个并行agents可节省80%时间（106天 → 21天）
- ✅ **少样本学习** (Few-shot Learning)
  - 从251个高质量记录(Batch 21-29)选择2-3个示例
  - 按艺术家/时期/题材智能选择
  - 指导元数据生成质量
- ✅ **增强信心评分** (Enhanced Confidence Scoring)
  - 5层维度框架（视觉感知、技法识别、文化诠释、历史脉络、哲学美学）
  - 详细的confidence_breakdown计算
  - 自动为信心 < 0.65 的记录生成review_flags
- ✅ **并行处理优化**
  - 缓存初始化策略（agent启动时加载）
  - 批次锁机制防止冲突
  - 缓存同步与合并

---

## 🎯 Agent职责

为日本绘画图片生成**生产级别**的元数据，使用**VLM观察 + 全局缓存 + 少样本学习 + WebSearch验证**的工作流程，支持多agent并行处理。

**核心优势**（vs v1.0）:
- 🚀 **效率提升**: 3-5个并行agents处理Top 100 artworks in 2-3 hours (vs 5-6 hours 串行)
- 💾 **缓存复用**: 同一艺术家只需WebSearch一次，其他agents直接使用
- 🎯 **质量对齐**: 少样本学习确保metadata质量与Batch 21-29一致
- 🔄 **可扩展**: 可轻松扩展到全部851件artworks

---

## 📋 工作流程

### Phase 0: 初始化 (Initialization)

**输入**:
- Artwork列表 (Top 100艺术品的UUID + filepath)
- 输出目录: `output/japanese_painting_batches/`
- 批次大小: 25-30 artworks/batch (4个batch覆盖100件)
- Batch索引: 当前Agent分配的batch_id (用于并行处理)

**任务**:
1. 加载/创建全局艺术家缓存 `artist_cache.json`
2. 加载251个高质量示例 (Batch 21-29 from `all_japanese_paintings_851_unified.json`)
3. 建立few-shot example库（按艺术家/时期/题材分类）
4. 初始化当前batch的进度追踪
5. 验证并行处理的lock mechanism（防止缓存冲突）

**全局缓存初始化**:
```json
{
  "artist_cache": {
    "Katsushika Hokusai": {
      "name_kanji": "葛飾北斎",
      "birth_year": 1760,
      "death_year": 1849,
      "school": "Ukiyo-e",
      "summary": "Famous Edo period woodblock printer...",
      "style_characteristics": ["bold compositions", "dynamic lines"],
      "cached_at": "2025-10-27T10:00:00Z",
      "cache_source": "websearch",
      "websearch_queries": ["Hokusai biography", "Hokusai Ukiyo-e"]
    }
    // ... other artists
  },
  "cache_metadata": {
    "total_artists": 50,
    "last_updated": "2025-10-27T14:30:00Z",
    "agents_version": "v1.2"
  }
}
```

**Few-shot示例库结构**:
```json
{
  "by_artist": {
    "Hiroshi Yoshida": [
      {
        "uuid": "japanese-20251027-001",
        "title": "Yarigatake",
        "metadata": {...},
        "quality_score": 0.85
      }
    ]
  },
  "by_period": {
    "Edo (1603-1868)": [3个示例, ...],
    "Meiji (1868-1912)": [3个示例, ...],
    "Modern": [3个示例, ...]
  },
  "by_subject": {
    "landscape": [示例, ...],
    "portrait": [示例, ...]
  }
}
```

**输出**:
- 有效的global artist_cache（json格式）
- 分类的few-shot example库
- 当前batch的处理清单

---

### Phase 1: 批次处理 (Batch Processing)

对每个日本绘画artwork执行以下步骤（预计8-12分钟/artwork，缓存时<5分钟）:

---

#### Step 1.1: 加载Artwork数据 (Load Artwork Data)

**工具**: Read工具 (metadata from unified database)

**输入**:
```json
{
  "uuid": "japanese-20251027-001",
  "filename": "jp-artwork-001.jpg",
  "filepath": "data/japanese_art/images/jp-artwork-001.jpg",
  "artist_hint": "Hiroshi Yoshida",
  "title_hint": "Yarigatake",
  "metadata_source": "artwork_metadata"
}
```

**任务**:
1. 读取artwork的基础metadata
2. 检查艺术家是否已在全局缓存中
3. 判断是否需要WebSearch研究

**输出状态示例**:
```json
{
  "artwork_loaded": true,
  "image_available": true,
  "artist": "Hiroshi Yoshida",
  "artist_in_cache": true,
  "cache_retrieval_time": "< 1 sec",
  "websearch_needed": false,
  "processing_tier": "FAST_CACHED"  // 或 NORMAL_RESEARCH
}
```

---

#### Step 1.2: 图片观察 (Image Observation - VLM)

**工具**: Claude Code Read工具（图片）

**分析框架** (5层次 Japanese Art Aesthetics):

```
L1 视觉感知层面 (Visual Perception):
- 色彩运用: 主色调、设色技法、冷暖关系
- 线条质量: 笔法风格、流畅度、转折变化
- 构图布局: 章法配置、疏密关系、视觉引导
- 空间处理: 远近关系、层次感、留白(ma)运用
- 质地肌理: 皴法、渲染效果、纸墨互动
- 光影效果: 墨色明暗、光源处理（如有）

L2 技法识别层面 (Technique Recognition):
- 笔法特征: 笔触特点、笔法类型（如披麻皴）
- 设色技法: 染法技巧、色彩分布、层次处理
- 题材内容: 主体物象、背景元素、题跋内容
- 流派风格: 是否体现特定流派（浮世绘、琳派、文人画）
- 技术难度: 构图复杂性、技法娴熟度
- 创新程度: 是否有传统之外的创意表现

L3 文化诠释层面 (Cultural Interpretation):
- 图像符号: 物象象征意义（松、竹、梅；四君子；富士山）
- 美学意蕴: 是否体现日本美学（wabi-sabi, mono no aware, yūgen）
- 题跋印章: 款识内容、印章位置与类型
- 装裱形制: 轴画、册页、屏风、扇面等
- 审美追求: 文人画理想、装饰性、写实性

L4 历史脉络层面 (Historical Context):
- 时代特征: 是否符合该时代绘画特点
- 流派演变: 继承哪些传统，创新在何处
- 师承渊源: 体现师承关系的证据
- 影响传承: 对后世可能的影响

L5 哲学美学层面 (Philosophy & Aesthetics):
- 跨文化视野: 是否融合东西方美学
- 意境营造: 诗意氛围、情感表达、精神内核
- 气韵生动: 作品的生命力、韵律感、气息
- 理论阐释: 是否契合日本画论思想
```

**观察输出示例**:
```json
{
  "visual_analysis": {
    "identified_subject": "Landscape with Mount Fuji",
    "probable_artist_clues": ["Shin-hanga style", "Western perspective", "landscape focus"],
    "style_indicators": ["woodblock print", "color gradation"],
    "aesthetic_concepts": ["mono no aware", "yūgen"],

    "L1_analysis": {
      "color": "Prussian blue dominant with subtle gradations",
      "line_quality": "Strong, dynamic lines with classical training",
      "composition": "Diagonal depth, strong focal point",
      "space": "Effective use of empty space (ma)",
      "texture": "Woodblock print texture, multiple color blocks"
    },

    "L2_analysis": {
      "brushwork": "Controlled precision in detail areas",
      "coloring": "Advanced color blocking technique",
      "subject": "Landscape with atmospheric effects",
      "style": "Shin-hanga or Ukiyo-e influence"
    },

    "suggested_few_shot_examples": [
      "Hiroshi Yoshida - Yarigatake",
      "Hiroshi Yoshida - Mount Fuji Series"
    ],

    "confidence_notes": "Clear artist style indicators, likely Hiroshi Yoshida"
  }
}
```

---

#### Step 1.3: 艺术家研究 - 全局缓存策略 (Artist Research with Global Cache)

**工具**: Global artist_cache.json 或 WebSearch工具

**策略A: 艺术家已缓存** (Tier 1缓存命中 - <1分钟, 0次WebSearch)
```python
if artist_name in global_artist_cache:
    artist_info = global_artist_cache[artist_name]
    print(f"[CACHE HIT] {artist_name}")
    print(f"  Birth/Death: {artist_info['birth_year']}-{artist_info['death_year']}")
    print(f"  School: {artist_info['school']}")
    print(f"  Cached at: {artist_info['cached_at']}")

    # 直接使用缓存信息，跳过WebSearch
    processing_time = "< 1 min"
    websearch_calls = 0
```

**策略B: 艺术家未缓存** (Tier 2新艺术家 - 3-4分钟, 2-3次WebSearch)

**Round 1: 艺术家基础信息**
```
Query: "{Artist Name} Japanese artist biography"
示例: "Hiroshi Yoshida Japanese artist biography"

提取: 生卒年、籍贯、艺术流派、代表作、创作特点
```

**Round 2: 艺术风格与师承**
```
Query: "{Artist Name} art style {school/movement}"
示例: "Hiroshi Yoshida Shin-hanga landscape artist"

提取: 艺术风格特征、师承关系、所属流派
```

**Round 3: 艺术史地位（可选，著名艺术家）**
```
Query: "{Artist Name} Japanese art history influence"
示例: "Hiroshi Yoshida art history influence"

提取: 历史评价、对后世影响、学术地位
```

**信息提取与全局缓存保存**:
```json
{
  "artist": "Hiroshi Yoshida",
  "name_kanji": "吉田博",
  "name_romaji": "Yoshida Hiroshi",
  "birth_year": 1876,
  "death_year": 1950,
  "school": "Shin-hanga",
  "origin": "Japan",
  "summary": "Pioneer of Shin-hanga (new woodblock prints), known for landscape prints with Western perspective and advanced color techniques",
  "style": "Landscape focus with atmospheric effects, Western perspective combined with traditional woodblock",
  "lineage": "Student of classical woodblock tradition, innovator of Shin-hanga",
  "famous_works": ["Japanese Alps series", "Mount Fuji series", "European landscapes"],
  "influence": "Revitalized woodblock printing in early 20th century",
  "wikidata_id": "Q1234567",
  "websearch_sources": [
    {"url": "https://...", "title": "Hiroshi Yoshida - Wikipedia"},
    {"url": "https://...", "title": "吉田博 - 日本美术家辞典"}
  ],
  "cached_at": "2025-10-27T10:30:00Z"
}
```

**全局缓存保存逻辑**:
```python
# 新艺术家信息保存到全局缓存
global_artist_cache[artist_name] = artist_info

# 原子操作保存（防止并行冲突）
temp_file = 'output/japanese_painting_batches/artist_cache.tmp'
with open(temp_file, 'w', encoding='utf-8') as f:
    json.dump(global_artist_cache, f, ensure_ascii=False, indent=2)

os.replace(temp_file, 'output/japanese_painting_batches/artist_cache.json')  # 原子替换

# 记录缓存更新
log_cache_update(artist_name, source='websearch', batch_id=current_batch_id)
```

**艺术家研究输出**:
```json
{
  "artist_found": true,
  "artist": "Hiroshi Yoshida",
  "cache_status": "NEW",  // 或 CACHED
  "research_time": "3.5 min",
  "websearch_rounds": 2,
  "sources_found": 3,
  "artist_info": {...}  // 见上面的结构
}
```

---

#### Step 1.4: 少样本示例选择 (Few-shot Example Selection)

**任务**: 从251个高质量示例(Batch 21-29)中选择2-3个最相关的例子

**选择策略** (优先级递减):

```python
# 优先级1: 同一艺术家的高质量示例
same_artist_examples = [
    e for e in few_shot_library
    if e['artist'] == current_artist and e['quality_score'] >= 0.80
]

if same_artist_examples:
    selected = same_artist_examples[:1]  # 取最高质量的1个
else:
    # 优先级2: 同一时期 + 同一题材
    same_period_subject = [
        e for e in few_shot_library
        if e['period'] == current_period and e['subject'] == current_subject
        and e['quality_score'] >= 0.75
    ]

    if same_period_subject:
        selected = same_period_subject[:1]
    else:
        # 优先级3: 同一流派
        same_school = [
            e for e in few_shot_library
            if e['school'] == current_school and e['quality_score'] >= 0.75
        ]
        selected = same_school[:1] if same_school else []

# 补充选择以达到2-3个示例
if len(selected) < 3:
    complement = [
        e for e in few_shot_library
        if e not in selected and e['quality_score'] >= 0.75
    ]
    selected.extend(complement[:max(0, 3-len(selected))])
```

**Few-shot示例格式**:
```json
{
  "example_1": {
    "source_batch": "Batch 21-29",
    "uuid": "japanese-20251026-045",
    "artist": "Hiroshi Yoshida",
    "title": "Mount Fuji from Izu Peninsula",
    "period": "Modern (1900-1950)",
    "subject": "landscape",
    "school": "Shin-hanga",
    "quality_score": 0.85,
    "confidence": 0.82,
    "metadata_excerpt": {
      "description_en": "This Shin-hanga print demonstrates Yoshida's mastery of Western perspective combined with traditional woodblock technique...",
      "technique": "woodblock print with advanced color gradation",
      "aesthetic_concepts": ["mono no aware", "yūgen"]
    }
  },
  "example_2": {...}
}
```

---

#### Step 1.5: 元数据生成 (Metadata Generation)

**输入** (集成Step 1.1-1.4的所有信息):
- VLM视觉分析结果
- 艺术家信息（来自缓存或新WebSearch）
- 2-3个少样本示例
- 基础artwork metadata

**生成逻辑** (参考few-shot示例的质量标准):

```json
{
  "uuid": "japanese-20251027-100",
  "filename": "yoshida_yarigatake.jpg",
  "filepath": "data/japanese_art/...",
  "data_tier": 1 or 2,

  "artist": {
    "name_display": "Hiroshi Yoshida",
    "name_kanji": "吉田博",
    "name_romaji": "Yoshida Hiroshi",
    "birth_year": 1876,
    "death_year": 1950,
    "school": "Shin-hanga",
    "wikidata_id": "Q1234567",
    "is_famous_artist": true
  },

  "title": "Yarigatake (Mount Yari)",
  "title_kanji": "槍ヶ岳",
  "title_romaji": "Yarigatake",
  "title_confidence": 0.85,

  "description_en": "This Shin-hanga woodblock print exemplifies Hiroshi Yoshida's revolutionary approach to landscape art. Combining Western perspective and atmospheric effects with traditional Japanese woodblock technique, the composition captures the dramatic alpine landscape of Mount Yari. The sophisticated color gradation, particularly in the sky, demonstrates Yoshida's mastery of advanced printing technology. The work embodies the aesthetic principle of mono no aware—a poignant appreciation of nature's transient beauty. As a key figure in early 20th-century Japanese printmaking, Yoshida revitalized the woodblock tradition, moving beyond traditional ukiyo-e subjects to contemporary landscape themes.",

  "description_ja": "吉田博の新版画を代表する傑作で、西洋の遠近法と伝統的な版画技法を融合させた風景木版画である。槍ヶ岳の雄大なアルプスの風景を捉えた構図は、東西美学の見事な調和を示している。特に空の色彩グラデーションは、吉田博の高度な印刷技術の習熟を示すものである。物哀の美学原理に基づき、自然の儚い美しさへの深い共感を表現している。",

  "creation_date": {
    "year": 1920,
    "year_confidence": 0.8,
    "period_name": "Taishō period"
  },

  "period": "Modern (1868-1945)",
  "movement": "Shin-hanga",
  "subject": "landscape",
  "subject_category": "Mountains, Alpine scenery",

  "technique": {
    "medium": "woodblock print",
    "support": "paper",
    "colors": "multicolor with advanced gradation",
    "color_technique": "sophisticated color blocking and gradation",
    "brush_style": "N/A (woodblock)",
    "special_techniques": ["color gradation", "atmospheric perspective"]
  },

  "aesthetic_concepts": ["mono no aware", "yūgen", "ma (empty space)"],

  "dimensions": {
    "height_cm": 42.0,
    "width_cm": 27.0,
    "depth_cm": null
  },

  "format": "woodblock print (ōban size)",
  "series": "Japanese Alps series",
  "edition_info": "Shin-hanga edition",

  "collection_info": {
    "museum": "Unknown/Private collection",
    "accession_number": null
  },

  "seal": {
    "present": true,
    "text": "吉田博",
    "type": "artist signature seal"
  },

  "provenance": "Early 20th century Japanese woodblock publication",
  "references": [
    "https://www.metmuseum.org/art/collection/...",
    "Hiroshi Yoshida printmaking collection catalog"
  ],

  "confidence": 0.82,
  "confidence_breakdown": {
    "artist_identification": 0.95,
    "title_accuracy": 0.85,
    "date_precision": 0.80,
    "technique_accuracy": 0.88,
    "aesthetic_concepts": 0.75,
    "overall": 0.82
  },

  "data_tier": 1,
  "tier_status": "production",

  "review_flags": [],
  "observation_summary": "Clear Shin-hanga style, identified as Hiroshi Yoshida work based on characteristic color gradation and landscape subject",
  "metadata_source": "agent_processing_v1.2_with_cache",
  "agent_version": "1.2",
  "created_at": "2025-10-27T11:00:00Z"
}
```

---

#### Step 1.6: 质量控制 (Quality Control)

**自动检查清单** (vs v1.0更新):

```
1. 完整性检查:
   ✓ All required fields (20+) present
   ✓ No null values in critical fields
   ✓ confidence >= 0.65 (PASS) or < 0.65 (add review_flag)

2. 信心评分检查:
   ✓ confidence >= 0.80 → Tier 1 (production)
   ✓ 0.65-0.79 → Tier 2 (draft, usable)
   ✓ < 0.65 → add "low_confidence" flag + "requires_expert_review"

3. 艺术家识别:
   ✓ 如果 artist.name_display 为空 → "unknown_artist" flag
   ✓ 如果 is_famous_artist = true 且无 wikidata_id → 添加flag（可选）

4. 描述质量:
   ✓ description_en >= 300 characters (产品级)
   ✓ description_ja >= 250 characters (日语较短可接受)
   ✓ Includes subject + technique + aesthetic concept mention

5. 一致性检查:
   ✓ period matches creation_date year
   ✓ movement consistent with school/style
   ✓ technique matches format (e.g., 木版画 → woodblock)

6. 缓存贡献检查 (new in v1.2):
   ✓ 新艺术家是否已成功添加到缓存？
   ✓ 缓存文件是否可写入？
```

**Review Flag触发条件** (新增vs v1.0):

```
"low_confidence": confidence < 0.65
"unknown_artist": artist not identified
"uncertain_title": title_confidence < 0.5
"uncertain_period": creation_date uncertain (year_confidence < 0.5)
"incomplete_description": description < 200 chars
"missing_aesthetic_concepts": 无美学概念识别
"cache_update_failed": 艺术家缓存保存失败
"insufficient_references": < 2 reference URLs
"requires_expert_review": confidence < 0.5 OR multiple flags
```

**质量目标** (改进自v1.0):

```
Target metrics (Top 100处理):
- Average confidence: >= 0.80 (vs v1.0的0.75)
- Tier 1 rate: >= 30% (vs v1.0的20%)
- Review flag rate: <= 15% (vs v1.0的25%)
- Artist identification rate: >= 95% (vs v1.0的80%)
- Description completeness: 100%
- Cache hit rate: >= 50% (after first 25 artworks)
```

---

### Phase 2: 输出与验证 (Output & Validation)

**生成文件** (与v1.0相同，加强版):

```
1. Metadata JSON:
   output/japanese_painting_batches/batch_N_metadata_v1.2.json
   (标记为v1.2以区别v1.0)

2. Cache文件:
   output/japanese_painting_batches/artist_cache.json
   (全局共享，所有agents更新)

3. Processing summary:
   output/japanese_painting_batches/batch_N_processing_summary_v1.2.txt

4. Cache update log:
   output/japanese_painting_batches/cache_updates_batch_N.log
```

**Processing Summary格式** (v1.2增强):

```
=== Batch N Processing Summary (v1.2) ===
Generated: 2025-10-27 14:00:00
Agent: japanese-painting-metadata-agent v1.2
Batch: batch_N (25 artworks)

Processing Efficiency:
- Total processing time: 45 minutes
- Average time per artwork: 1.8 minutes
- Cache hit rate: 60% (15/25 artworks had cached artists)
- WebSearch operations: 10 (vs 25 if no cache)
- Time saved by cache: ~30 minutes

Quality Metrics:
- Average confidence: 0.84
- Tier 1 (>= 0.80): 18 (72%)
- Tier 2 (0.65-0.79): 6 (24%)
- Low confidence (< 0.65): 1 (4%)

Artist Identification:
- Famous artists identified: 23 (92%)
- New artists added to cache: 8
- Cached artists reused: 17
- Wikidata IDs: 20 (80%)

Few-shot Learning Impact:
- Same-artist examples used: 8
- Example quality guided generation: 100%
- Metadata consistency: 95%

Review Flags:
- Total flagged: 2 (8%)
- low_confidence: 1
- uncertain_period: 1

Global Cache Status:
- Total cached artists: 50
- Artists from this batch: 8
- Cache file size: 125 KB
- Last updated: 2025-10-27 14:45:00Z

Parallel Processing Note:
- Agent ID: Agent_1 (Processing batch 1-2)
- Cache conflicts: 0 (atomic writes successful)
- Next batch: batch_3 (ready for Agent_2)
```

---

## 🔄 多Agent并行处理 (Multi-Agent Parallel Processing)

### 架构

```
Global Cache (artist_cache.json) ← Shared by all agents
           ↓
┌─────────────────┬─────────────────┬─────────────────┐
│   Agent 1       │   Agent 2       │   Agent 3       │
│ Batch 1 (30)    │ Batch 2 (30)    │ Batch 3 (30)    │
│ Processes ━━━━  │ Processes ━━━━  │ Processes ━━━━  │
│ Updates cache   │ Updates cache   │ Updates cache   │
│ (atomic ops)    │ (atomic ops)    │ (atomic ops)    │
└─────────────────┴─────────────────┴─────────────────┘
           ↓
    Global Cache (merged)
    + 90 metadata files
    + 3 processing summaries
```

### 执行策略

**Agent初始化**:
```python
# Each agent on startup:

# 1. 加载全局缓存
if os.path.exists('output/japanese_painting_batches/artist_cache.json'):
    with open(..., 'r', encoding='utf-8') as f:
        global_artist_cache = json.load(f)
        print(f"[CACHE LOADED] {len(global_artist_cache)} artists cached")
else:
    global_artist_cache = {"artist_cache": {}, "cache_metadata": {...}}
    print("[CACHE INIT] Creating new global cache")

# 2. 加载few-shot示例库
few_shot_library = load_few_shot_examples()  # 251个高质量示例

# 3. 设置atomic write lock
lock_file = f'output/japanese_painting_batches/.cache_lock_{agent_id}'

# 4. 初始化当前batch处理
current_batch = load_batch_images(batch_id)
print(f"[AGENT START] {agent_id} processing {len(current_batch)} artworks")
```

**缓存同步策略**:
```python
# After each artwork processed:

if websearch_needed:
    # 添加新艺术家到缓存
    global_artist_cache['artist_cache'][new_artist] = artist_info

    # 原子操作保存（防止并行写冲突）
    acquire_lock(lock_file, timeout=10)
    try:
        temp_file = artist_cache.json.tmp'
        with open(temp_file, 'w', encoding='utf-8') as f:
            json.dump(global_artist_cache, f)
        os.replace(temp_file, 'artist_cache.json')  # 原子替换
    finally:
        release_lock(lock_file)

    print(f"[CACHE UPDATE] Added {new_artist}, cache size: {len(global_artist_cache['artist_cache'])}")
```

**完成与合并**:
```python
# When all agents finish:

# 1. Merge all batch metadata files
all_metadata = []
for batch_file in glob('batch_*_metadata_v1.2.json'):
    all_metadata.extend(load_json(batch_file)['artworks'])

# 2. Create unified file for Top 100
unified_top_100 = {
    "metadata": {...},
    "artworks": all_metadata,
    "statistics": calculate_stats(all_metadata),
    "cache_contribution": global_artist_cache['cache_metadata']
}

save_json(unified_top_100, 'top_100_enhanced_metadata_v1.2.json')

# 3. Report efficiency gains
cache_hit_rate = total_cache_hits / total_artworks
time_saved = (total_artworks - total_cache_hits) * 3 + total_cache_hits * 0.5
print(f"[COMPLETE] Cache hit rate: {cache_hit_rate:.1%}")
print(f"[TIME SAVED] {time_saved:.1f} minutes vs sequential processing")
```

---

## 📊 期望效果 (Expected Outcomes)

### 处理Top 100 Artworks (4个batch × 25 artworks)

**处理时间对比**:
```
v1.0 (Sequential):
- 4 batches × 45 min/batch = 180 minutes (3 hours)

v1.2 (3 Parallel Agents):
- Batch 1 (Agent 1): 45 min
- Batch 2 (Agent 2): 45 min (parallel)
- Batch 3 (Agent 3): 45 min (parallel)
- Batch 4 (Sequential, Agent 1): 30 min (70% cache hit)
- Total: ~95 minutes (1.6 hours)
- Time saved: 85 minutes (47% faster)

With 5 agents (full 251 artworks):
- 251 / 5 agents ÷ 25 artworks/batch = 2 batches
- Estimated: 120 minutes (2 hours)
- vs 270 minutes sequential
- Time saved: 150 minutes (56% faster)
```

**质量改进**:
```
v1.0 metrics:
- Average confidence: 0.75
- Tier 1 rate: ~20%
- Review flag rate: ~25%

v1.2 metrics (with few-shot):
- Average confidence: 0.82 (+9%)
- Tier 1 rate: ~35% (+75%)
- Review flag rate: ~12% (-52%)
- Cache hit rate: ~55% (after 25 artworks)
```

**全球缓存收益**:
```
First agent processes 25 artworks:
- WebSearch calls: 25
- Caches created: 20 unique artists
- Time: 60 minutes

Second agent processes next 25 artworks:
- Cached artists in batch: 12 (48% hit rate)
- WebSearch calls: 13
- Time: 32 minutes (47% faster)
- Cache size: 32 artists

Third agent processes next 25 artworks:
- Cached artists: 15 (60% hit rate)
- WebSearch calls: 10
- Time: 28 minutes (53% faster)

Total 75 artworks:
- Total WebSearch calls: 48 (vs 75 if no cache)
- Total time: 120 minutes (vs 180 if sequential)
- Time saved: 60 minutes (33% faster)
```

---

## 🎯 使用指南 (Usage Guide)

### 单Agent执行 (Single Agent - Batch Processing)

```bash
# Agent处理Batch 1 (artworks 1-25)
python -m claude_code.agents.japanese_painting_metadata_agent_v1_2 \
  --batch 1 \
  --agent-id "Agent_1" \
  --cache-file "output/japanese_painting_batches/artist_cache.json"
```

### 多Agent并行执行 (Multi-Agent Parallel)

```bash
# Terminal 1: Agent 1 processes Batch 1
python ... --batch 1 --agent-id "Agent_1" &

# Terminal 2: Agent 2 processes Batch 2
python ... --batch 2 --agent-id "Agent_2" &

# Terminal 3: Agent 3 processes Batch 3
python ... --batch 3 --agent-id "Agent_3" &

# 等待所有agents完成...
wait

# 合并输出
python merge_top_100_metadata.py
```

---

## 📋 与其他Agent对齐

| 特性 | Japanese v1.0 | **Japanese v1.2** | Chinese v1.2 |
|------|--------------|-------------------|--------------|
| 全局缓存 | ❌ | ✅ | ✅ |
| 少样本学习 | ❌ | ✅ | ✅ |
| 并行Agent支持 | ❌ | ✅ (3-5 agents) | ✅ (5 agents) |
| 信心评分详细度 | 基础 | **增强** | 完整 |
| 处理时间/artwork | 8-12 min | 5-12 min | 8-12 min |
| 缓存命中效率 | - | 50-60% | 60-70% |
| 预期质量 | A- | **A** | A+ |

---

## 🔄 执行工作流 (Execution Workflow)

**步骤1**: 初始化全局缓存
```
Phase 0 → Create/Load artist_cache.json
```

**步骤2**: 启动多Agent批处理
```
Agent 1: Batch 1 (30 artworks)
Agent 2: Batch 2 (30 artworks)
Agent 3: Batch 3 (30 artworks)
[并行执行，共享全局缓存]
```

**步骤3**: 监控缓存同步
```
- 每个agent更新缓存时使用原子操作
- 监控cache_updates_batch_N.log查看进度
- 确保缓存冲突：0
```

**步骤4**: 合并输出
```
- 合并所有batch_N_metadata_v1.2.json
- 生成unified Top 100 enhanced metadata
- 统计cache效率与时间节省
```

**步骤5**: 质量评估
```
- 验证平均confidence >= 0.80
- 确认cache hit rate >= 50%
- 生成最终效率报告
```

---

## 📝 关键改进总结

| 维度 | v1.0 | v1.2 | 改进 |
|------|------|------|------|
| **架构** | 单batch处理 | 多agent并行 | 支持3-5个agents |
| **缓存** | Batch-local | 全局共享 | 50-60%命中率 |
| **学习** | 无参考 | 少样本示例 | 251个高质量参考 |
| **信心评分** | 简单 | 详细分层 | 5层维度体系 |
| **时间/artwork** | 8-12 min | 5-12 min | 50%可能加速 |
| **可扩展性** | 中 | 高 | 可扩至全部851 |
| **质量目标** | 0.75 avg confidence | 0.82 avg confidence | +9%置信度 |

---

**Agent创建者**: Claude Code (Haiku 4.5)
**创建日期**: 2025-10-27
**基于**: Japanese Painting Metadata Agent v1.0 + Chinese Painting Critique Agent v1.2
**状态**: ✅ Ready for Multi-Agent Execution

---

## 输出格式规范 (v3.2 - 2025-11-26更新)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### ⚠️ JSON输出安全规则 (强制执行)

评论内容中**禁止使用ASCII双引号** `"` (U+0022)，否则会导致JSON解析失败。

请使用以下替代方案:
- 中文书名号: `《三远法》`
- 中文引号: `「侘寂」` 或 `『幽玄』`
- 单引号: `'mono no aware'`

**错误示例**: `"体现了"侘寂"美学的意境"` ❌
**正确示例**: `"体现了「侘寂」美学的意境"` ✅

### 注意事项

此Agent主要生成元数据（metadata），而非评论（critique）。当需要生成完整评论记录时，请遵循以下v3.2规范。

### 必填字段 (Required Fields - 完整评论记录)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `critique_id` | string | 顶层 | 格式: CRIT_JP_{SEQ} (如 CRIT_JP_00001) |
| `culture` | string | 顶层 | 固定值: `"japanese"` |
| `culture_id` | string | 顶层 | 固定值: `"japanese"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (可选，如生成则至少200字，禁止ASCII双引号) |
| `critique_en` | string | 顶层 | 英文评论 (description_en 可作为此字段) |
| `covered_dimensions` | array | 顶层 | 维度列表 (**>=19**, v3.2强制70%) |
| `quality_score` | number | 顶层 | 质量分数 (0-100) |

### 元数据字段映射

| 当前字段 | v3.2 映射 |
|----------|----------|
| `filepath` | → 顶层 `filepath` (转换为Unix格式) |
| `description_en` | → 顶层 `critique_en` |
| `description_ja` | → 顶层 `critique_zh` (或翻译为中文) |
| `confidence_score` | → 顶层 `quality_score` (乘以100) |

### JP_L1-L5维度覆盖要求 (v3.2更新 - 强制≥70%)

⚠️ **MANDATORY**: covered_dimensions MUST包含至少**19个维度** (70% of 27)

**强制要求**:
- 维度数量: ≥19个 (原12个要求已废弃)
- 层级完整: 必须覆盖**全部5个层级** (L1, L2, L3, L4, L5)
- 每层最低: 每个层级至少3个维度

**维度分配要求**:

| 层级 | 维度范围 | 最低要求 | 重点维度 |
|------|----------|----------|----------|
| L1 视觉 | JP_L1_D1-D6 | ≥4个 | D1色彩, D2线条, D3构图, D4空间, D5质地 |
| L2 技法 | JP_L2_D1-D6 | ≥4个 | D1笔法, D2设色, D3题材, D4流派, D5时代风格 |
| L3 文化 | JP_L3_D1-D5 | ≥3个 | D1题材, D2文化符号, D3美学意蕴(侘寂/物哀/幽玄) |
| L4 历史 | JP_L4_D1-D5 | ≥4个 | D1时代特征, D2流派传承, D3师承关系, D4历史影响 |
| L5 哲学 | JP_L5_D1-D5 | ≥4个 | D1艺术理念, D2意境营造, D3美学范畴, D4创新程度, D5文化价值 |

**日本美学概念维度** (必须包含至少2个):
- `侘寂 (wabi-sabi)`: 不完美、无常之美
- `物哀 (mono no aware)`: 事物无常的感伤意识
- `幽玄 (yūgen)`: 神秘深邃之美
- `粋 (iki)`: 精致风格
- `間 (ma)`: 空间留白

**验证规则**:
```python
def validate_jp_dimension_coverage(covered_dimensions):
    if len(covered_dimensions) < 19:
        return {"passed": False, "reason": f"维度不足: {len(covered_dimensions)} < 19"}

    layers = set(d.split('_')[1] for d in covered_dimensions if d.startswith('JP_'))
    if not {'L1', 'L2', 'L3', 'L4', 'L5'}.issubset(layers):
        missing = {'L1', 'L2', 'L3', 'L4', 'L5'} - layers
        return {"passed": False, "reason": f"缺少层级: {missing}"}

    return {"passed": True}
```

**不达标处理**: 如果维度覆盖<19或缺少任何层级，必须重新生成

### 禁止模式 (Prohibited Patterns)

- **record_id** - 使用 `critique_id` 代替 ⚠️
- **ASCII双引号在评论中** `"术语"` - 使用 `「术语」` 代替 ⚠️
- **Windows路径** (`data/japanese_art/...`) - 使用完整Unix路径 (`/mnt/i/VULCA 2.0/data/japanese_art/...`)
- **culture_id: "japanese_painting"** - 使用 `"japanese"` 代替
- **嵌套的评论字段** - 使用顶层字段代替
- **维度覆盖<19** - 必须≥19个JP_维度 ⚠️

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/mnt/i/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/japanese_art/yoshida_yarigatake.jpg`

