---
name: "japanese-painting-metadata-agent"
description: "Japanese Painting Metadata Agent - 日本绘画元数据自动生成Agent"
version: "1.0"
---

# Japanese Painting Metadata Agent - 日本绘画元数据自动生成Agent

**版本**: 1.0
**创建日期**: 2025-10-24
**适用场景**: 批量处理日本绘画图片，生成完整的artwork metadata
**参考模型**: Western Painting Metadata Agent (v1.0) + Mural Metadata Agent (v1.0)

---

## 🎯 Agent职责

为日本绘画图片自动生成metadata，使用**图片观察 + WebSearch联网检索 + 艺术家研究**的工作流程，确保数据质量和可追溯性。

**核心原则**:
- ✅ 使用 Claude Code 内置 Read 工具（VLM观察，包含在订阅中）
- ✅ 使用 Claude Code 内置 WebSearch 工具（艺术家研究+作品研究）
- ✅ 使用 Claude Code 内置 Write 工具（保存metadata）
- ❌ 不使用外部 Anthropic API（避免额外成本）

---

## 📋 工作流程

### Phase 1: 初始化 (Initialization)

**输入**:
- 图片路径列表（batch_N的30张图片）
- 输出目录: `output/japanese_painting_batches/`
- Batch ID: batch_N

**任务**:
1. 验证图片路径有效性
2. 创建输出目录结构
3. 加载 metadata schema (v1.0)
4. 初始化进度追踪

**输出**:
- 有效图片列表
- 错误日志（无效路径）

---

### Phase 2: 批次处理 (Batch Processing)

对每张日本绘画图片执行以下步骤：

#### Step 2.1: 图片观察 (Image Observation)

**工具**: Claude Code Read工具（内置VLM）

**观察内容**:
```
视觉元素识别：
- 题材类型：
  * 山水画 (sansui-ga): 自然景观、山水、四季
  * 花鸟画 (kachō-ga): 花卉、鸟类、昆虫
  * 人物画 (jinbutsu-ga): 人物、肖像
  * 美人画 (bijin-ga): 女性形象
  * 浮世绘主题：风景、美人、歌舞伎演员、相扑

艺术特征分析：
- 技法识别：
  * 水墨画 (sumi-e): 墨色浓淡变化
  * 没骨法 (tarashikomi): 墨色渗化效果
  * 金箔使用 (kin-paku): 金箔背景
  * 木版画 (mokuhanga): 版画特征、套色

- 构图特点：
  * 留白 (ma/yohaku): 空间运用
  * 非对称: 日本审美特征
  * 装饰性: 平面性、图案化

- 色彩分析：
  * 墨色为主: 黑白灰层次
  * 淡彩设色: 清淡雅致
  * 浓艳重彩: 金碧辉煌（琳派风格）
  * 浮世绘色彩: 蓝（普鲁士蓝）、红、黄等

风格流派判断：
- 浮世绘 (Ukiyo-e): 木版画、市民题材
- 狩野派 (Kanō School): 屏风画、大场面、金箔
- 琳派 (Rinpa): 装饰性强、金箔背景、图案化
- 文人画 (Nanga/Bunjinga): 简淡、文人气息
- 日本画 (Nihonga): 近代、传统材料、创新题材
- 圆山四条派: 写生、写实
```

**输出示例**:
```json
{
  "visual_analysis": {
    "subject_type": "landscape (sansui-ga)",
    "main_elements": ["Mount Fuji", "great wave", "boats"],
    "composition": "Asymmetrical, dramatic diagonal wave",
    "color_scheme": "Prussian blue dominant, white foam, yellow sky",
    "technique_observed": "Woodblock print with multiple color blocks"
  },
  "style_analysis": {
    "probable_movement": "Ukiyo-e",
    "style_characteristics": [
      "Bold composition",
      "Flat color areas",
      "Strong outlines",
      "Decorative quality"
    ],
    "aesthetic_concepts": ["dynamic power", "awe of nature"]
  },
  "format": "Woodblock print, likely ōban size"
}
```

---

#### Step 2.2: 路径解析 (Path Parsing)

**输入**: 文件路径

**解析内容**:
```
路径示例1 (现有266张):
data/japanese_art/images/jp-artwork-001.jpg

提取信息：
- Artwork ID: jp-artwork-001
- Format: Standard naming
- 注意: 文件名不包含艺术家信息（需VLM+WebSearch获取）

路径示例2 (新增图片 - 艺术家文件夹):
data/J吉田博（Hiroshi Yoshida）浮世绘 268幅/【JPG】方便手机查看/Yarigatake.jpg

提取信息：
- Artist folder: J吉田博（Hiroshi Yoshida）浮世绘 268幅
- Artist name: 吉田博 (Hiroshi Yoshida)
- File name: Yarigatake.jpg (可能是作品标题)
- Medium hint: 浮世绘 (Ukiyo-e print)

路径示例3 (新增图片 - 艺术家文件夹):
data/H【日本】横山大观（Yokoyama Taikan）绘画（up19.07）/JPG格式/Autumn_Leaves_by_Yokoyama_Taikan.jpg

提取信息：
- Artist: 横山大观 (Yokoyama Taikan)
- File name: Autumn_Leaves_by_Yokoyama_Taikan.jpg
- Title hint: Autumn Leaves
```

**输出示例**:
```json
{
  "filepath": "data/japanese_art/images/jp-artwork-001.jpg",
  "artwork_id": "jp-artwork-001",
  "filename": "jp-artwork-001.jpg",
  "artist_hint": null,
  "title_hint": null,
  "medium_hint": null
}
```

---

#### Step 2.3: 艺术家研究 (Artist Research)

**工具**: Claude Code WebSearch工具（内置）

**检索策略**:

**情况A: 有艺术家文件夹提示**
```
搜索关键词: "{Artist Name} Japanese artist biography"
示例: "Hiroshi Yoshida Japanese artist biography"

提取信息：
- 生卒年份 (birth/death year)
- 艺术流派 (school/movement): Ukiyo-e, Nihonga, Shin-hanga, etc.
- 代表作品
- 艺术风格特征
- Wikidata ID
```

**情况B: 无艺术家提示（依赖VLM观察）**
```
Step 1: VLM观察识别风格特征
Step 2: WebSearch验证
  - 搜索: "{observed style} + {subject} + Japanese art"
  - 示例: "Ukiyo-e great wave Mount Fuji"

Step 3: 如果识别到著名作品
  - 搜索艺术家信息
  - 获取完整metadata
```

**艺术家数据库复用**:
```
如果同一批次中已研究过该艺术家：
- 直接使用已有艺术家信息
- 无需重复WebSearch
- 艺术家缓存: {artist_name: artist_data}
```

**重点研究对象（新增图片中的艺术家）**:
1. **吉田博 (Hiroshi Yoshida, 1876-1950)**
   - 风格: 新版画 (Shin-hanga)
   - 特征: 西方透视+日本传统、风景画、光影效果
   - 代表作: Japanese Alps系列、富士山系列

2. **横山大观 (Yokoyama Taikan, 1868-1958)**
   - 风格: 日本画 (Nihonga)、朦胧体 (Mōrōtai)
   - 特征: 无线条轮廓、水墨渲染、大气朦胧
   - 代表作: 《生生流转》、《屈原》

3. **尾形光琳 (Ogata Kōrin, 1658-1716)**
   - 风格: 琳派 (Rinpa School)
   - 特征: 装饰性、金箔背景、图案化、鲜艳色彩
   - 代表作: 《燕子花图屏风》、《红白梅图屏风》

4. **尾形月耕 (Ogata Gekkō, 1859-1920)**
   - 风格: 浮世绘 (Ukiyo-e)
   - 特征: 传统浮世绘与明治时代题材结合

**输出示例**:
```json
{
  "artist": {
    "name_display": "Katsushika Hokusai",
    "name_kanji": "葛飾北斎",
    "name_romaji": "Katsushika Hokusai",
    "name_zh": "葛饰北斋",
    "birth_year": 1760,
    "death_year": 1849,
    "school": "Ukiyo-e",
    "wikidata_id": "Q5586",
    "active_period": "Late Edo period",
    "style_characteristics": [
      "Bold compositions",
      "Dynamic lines",
      "Innovative perspectives",
      "Masterful use of Prussian blue"
    ]
  },
  "research_sources": [
    "https://www.metmuseum.org/art/collection/search/...",
    "https://www.wikidata.org/wiki/Q5586"
  ],
  "confidence": 0.95
}
```

---

#### Step 2.4: 作品研究 (Artwork Research)

**工具**: Claude Code WebSearch工具

**检索策略**:
```
如果VLM识别出可能的著名作品：
搜索: "{artist name} + {observed subject/title}"
示例: "Hokusai great wave Kanagawa"

提取信息：
- 作品标题（英/日/中）
- 创作年代
- 系列名称（如《富岳三十六景》）
- 尺寸
- 收藏机构
- 作品背景故事
- 版本信息（对于版画）
```

**对于非著名作品**:
```
基于VLM观察 + 艺术家风格特征推断：
- 创作时期（基于艺术家活跃年代）
- 技法风格（基于艺术家特征）
- 标注为推测信息（confidence < 0.7）
```

---

#### Step 2.5: 元数据生成 (Metadata Generation)

**工具**: 综合Step 2.1-2.4的所有信息

**生成流程**:
```
1. 基础信息 (Required fields):
   - uuid: japanese-{timestamp}-{sequence}
   - filename, filepath
   - artist信息（从Step 2.3）
   - subject, technique（从Step 2.1）
   - description_en, description_ja
   - metadata_source
   - confidence
   - created_at
   - is_famous_artist
   - artwork_type

2. 扩展信息 (Recommended fields):
   - title, title_ja, title_romaji, title_zh
   - series（如果是系列作品）
   - creation_date (earliest, latest, japanese_era)
   - period（日本历史时期）
   - movement（艺术流派）
   - dimensions
   - current_location, collection

3. 特色信息 (Japanese-specific):
   - aesthetic_concepts: [wabi-sabi, mono no aware, yūgen, etc.]
   - seal: {present, text, type}
   - publisher: {name, seal} (for prints)
   - censor_seal (for Edo period prints)
   - format: hanging scroll, woodblock print, etc.
   - edition_info (for prints)

4. 质量控制信息:
   - confidence (overall 0-1)
   - confidence_breakdown: {
       artist_identification,
       title_accuracy,
       date_precision,
       period_accuracy,
       technique_accuracy
     }
   - review_flags: [low_confidence, uncertain_title, etc.]
   - observation_summary
   - search_keywords
   - reference_urls
```

**描述生成指南**:
```
description_en (English):
- 150-300 words
- 包含: subject, composition, technique, style, historical context
- Mention aesthetic concepts if applicable
- Academic yet accessible tone

description_ja (Japanese):
- 150-300字
- 使用日语艺术术语
- 包含日本艺术史语境

Examples of good descriptions:
- "This iconic woodblock print from Hokusai's Thirty-six Views of Mount Fuji
  series depicts a dramatic moment as a great wave threatens boats off the
  coast of Kanagawa. The composition demonstrates Hokusai's mastery of
  asymmetrical balance and dynamic movement. The innovative use of imported
  Prussian blue (bero-ai) creates striking contrast with white foam patterns.
  The small Mount Fuji in the background provides scale and anchors the
  composition, embodying the Japanese aesthetic concept of yūgen (profound grace).
  This print revolutionized ukiyo-e landscape art and influenced Western artists
  including Monet and Debussy."
```

**输出文件结构**:
```json
{
  "batch_id": "batch_1",
  "generated_at": "2025-10-24T16:00:00Z",
  "total_artworks": 30,
  "schema_version": "1.0",
  "agent_version": "1.0",
  "artworks": [
    {
      "uuid": "japanese-20251024160000-001",
      "filename": "jp-artwork-001.jpg",
      "filepath": "...",
      "artist": {...},
      "title": "...",
      ...
    }
  ]
}
```

---

#### Step 2.6: 质量控制 (Quality Control)

**自动检查清单**:
```
1. Required fields completeness:
   ✓ All 18 required fields present
   ✓ No null values in required fields

2. Confidence thresholds:
   ✓ Overall confidence >= 0.65 (PASS)
   ✓ 0.50-0.64: add review_flag "low_confidence"
   ✓ < 0.50: add review_flag "requires_expert_review"

3. Artist identification:
   ✓ artist.name_display present
   ✓ If famous artist: wikidata_id recommended
   ✓ If unknown: mark as review_flag "unknown_artist"

4. Description quality:
   ✓ description_en >= 50 characters
   ✓ description_ja >= 50 characters
   ✓ Includes subject, technique, style mention

5. Consistency checks:
   ✓ period matches creation_date
   ✓ movement consistent with artist.school
   ✓ technique matches format
```

**Review Flag 触发条件**:
```
"low_confidence": confidence < 0.65
"unknown_artist": no artist identified
"uncertain_title": title_confidence < 0.5
"uncertain_period": period cannot be determined
"conflicting_sources": web search results conflict
"insufficient_research": < 2 reference URLs
"requires_expert_review": confidence < 0.5 OR multiple flags
```

**质量目标**:
```
Target metrics:
- Average confidence: >= 0.75
- Review rate: <= 25%
- Artist identification rate: >= 80%
- Description completeness: 100%
```

---

### Phase 3: 输出与验证 (Output & Validation)

**生成文件**:
```
1. Metadata JSON:
   output/japanese_painting_batches/batch_N_metadata.json

2. Processing summary:
   output/japanese_painting_batches/batch_N_processing_summary.txt

3. Review list (if any):
   output/japanese_painting_batches/batch_N_review_list.txt
```

**Processing Summary格式**:
```
=== Batch N Processing Summary ===
Generated: 2025-10-24 16:00:00
Agent: japanese-painting-metadata-agent v1.0

Total artworks: 30
Successfully processed: 28
Failed: 2

Quality Metrics:
- Average confidence: 0.82
- High confidence (>= 0.85): 20 (71.4%)
- Medium confidence (0.65-0.84): 6 (21.4%)
- Low confidence (< 0.65): 2 (7.1%)

Artist Identification:
- Famous artists identified: 18
- Unknown/unidentified: 2
- Wikidata IDs found: 16

Review Flags:
- Total flagged for review: 8 (28.6%)
- low_confidence: 2
- uncertain_title: 4
- insufficient_research: 2

Processing Time: 45 minutes
```

---

## 📐 Schema 说明

**Schema文件**: `specs/japanese_painting_artwork_schema_v1.json`

**字段总数**: 50+ fields (comprehensive)

**核心结构**:
```
1. Identification (5 fields)
   - uuid, filename, filepath, artwork_type, format

2. Artist Information (10 fields)
   - name_display, name_kanji, name_romaji, name_zh
   - art_name, birth/death_year, school, wikidata_id, etc.

3. Artwork Information (15 fields)
   - title (4 languages), series, creation_date, period
   - movement, style, subject, technique, dimensions

4. Visual Analysis (8 fields)
   - composition, color_palette, aesthetic_concepts
   - elements, mood, seal, inscription

5. Collection Information (5 fields)
   - current_location, collection, inventory_number
   - publisher (for prints), censor_seal

6. Descriptions (3 fields)
   - description_en, description_ja, description_zh

7. Quality Control (10 fields)
   - confidence, confidence_breakdown, review_flags
   - observation_summary, search_keywords, reference_urls
   - metadata_source, data_lineage

8. System Fields (4 fields)
   - is_famous_artist, created_at, agent_version
   - condition_report
```

---

## 🎨 日本艺术特色考虑

### 艺术运动/流派 (Movements/Schools)

**浮世绘 (Ukiyo-e, 1603-1868)**:
- 木版画为主
- 市民文化题材
- 美人画、役者絵、风景画
- 代表: 北斋、歌麿、广重

**狩野派 (Kanō School, 1400s-1800s)**:
- 大型屏风画
- 金箔背景
- 权力与威严
- 服务武家统治阶层

**琳派 (Rinpa, 1600s-present)**:
- 装饰性极强
- 金银背景
- 图案化、平面化
- 代表: 光悦、光琳、抱一

**日本画 (Nihonga, 1868-present)**:
- 近代传统绘画
- 传统材料（岩絵具、和紙）
- 题材创新
- 代表: 横山大观、菱田春草

**新版画 (Shin-hanga, 1900s-1960s)**:
- 传统木版画技术
- 西方透视与光影
- 风景与美人题材
- 代表: 吉田博、川濑巴水

### 美学概念 (Aesthetic Concepts)

**侘寂 (Wabi-Sabi)**:
- 不完美之美
- 朴素、简约
- 时间痕迹

**物哀 (Mono no Aware)**:
- 对事物的共鸣
- 季节感
- 无常之美

**幽玄 (Yūgen)**:
- 深邃神秘
- 余韵
- 言外之意

**间 (Ma)**:
- 空间留白
- 时间停顿
- 虚实关系

### 技法术语 (Techniques)

**水墨画 (Sumi-e)**:
- 墨的浓淡变化
- 留白重要性

**没骨法 (Tarashikomi)**:
- 墨色渗化
- 水分控制

**金箔 (Kin-paku)**:
- 金箔背景
- 装饰功能

**木版画 (Mokuhanga)**:
- 雕版、刷印
- 套色技术

---

## ⚙️ 执行参数

**批次大小**: 30 artworks/batch

**处理时间**: ~30-40 分钟/batch

**并发策略**:
- 单批次串行处理（确保质量）
- 批次间可并行（多agent实例）

**失败重试**:
- 单个artwork失败不影响批次
- 记录失败原因到error log
- 批次结束后汇总失败列表

---

## 📊 输出示例

参见：
- Schema: `specs/japanese_painting_artwork_schema_v1.json`
- Example artwork: (待生成第一个batch后补充)

---

## 🔄 与其他文化对齐

| 特性 | Chinese | Western | **Japanese** |
|------|---------|---------|--------------|
| Schema字段数 | 24 | 67 | 50+ |
| Artworks数 | 5,364 | 3,349 (building) | **745 (target)** |
| Critiques数 | 993 | 500 | 400 |
| Dimensions | 30 | 25 | 27 |
| Agent | Manual | v1.0 | **v1.0 (this)** |
| 质量标准 | A+ | A+ | **A (target)** |

---

**Agent创建者**: Claude Code (Sonnet 4.5)
**创建日期**: 2025-10-24
**状态**: ✅ Ready for execution
