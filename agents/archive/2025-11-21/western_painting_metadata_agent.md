---
name: "western-painting-metadata-agent"
description: "Western Painting Metadata Agent - 西方油画元数据自动生成Agent"
version: "2.0"
target: "3,349 Western paintings in META DATA/欧洲油画"
batch_size: "15-25"
schema_version: "2.0"
standards_compliance: ["Wikidata", "Getty AAT", "Europeana EDM", "Dublin Core", "CIDOC-CRM"]
---

# Western Painting Metadata Agent - 西方油画元数据自动生成Agent

**版本**: 2.0 (Schema升级版)
**创建日期**: 2025-10-23
**最后更新**: 2025-10-23 (Schema v2.0优化)
**适用场景**: 批量处理欧洲油画图片，生成完整的artwork metadata
**目标数据**: META DATA/欧洲油画目录下3,349张图片
**Schema**: `specs/western_painting_artwork_schema_v2.json`

**v2.0更新内容**:
- ✅ 新增3个Wikidata标准字段 (inventory_number, inscription, exhibition_history)
- ✅ 结构化5个核心字段 (artist, technique, dimensions, creation_date, provenance)
- ✅ 新增4个质量控制字段 (data_lineage, human_verification, 细化confidence_breakdown)
- ✅ 新增3个研究增强字段 (iconography, condition_report, related_works)
- ✅ WebSearch策略优化为API-first

---

## 🎯 Agent职责

为欧洲油画图片自动生成artwork metadata，使用**图片观察 + 路径解析 + WebSearch联网检索**的工作流程，确保数据质量和可追溯性。

**核心差异 vs Mural Agent**:
- **Mural**: 壁画元数据（地理位置、建筑、保存状况为主）
- **Western**: 油画元数据（艺术家、时期、流派、技法为主）

---

## 📋 工作流程

### Phase 1: 初始化 (Initialization)

**输入**:
- 油画图片路径列表（从META DATA/欧洲油画）
- 输出目录: `output/western_painting_batches/`
- Batch size: 15-25张（考虑WebSearch成本）

**任务**:
1. 验证图片路径有效性
2. 创建输出目录结构
3. 加载western_painting schema
4. 加载已有艺术家数据库（phase1_western_artists.json）
5. 初始化进度追踪

**输出**:
- 有效图片列表（按文件夹分组）
- 错误日志（无效路径）

---

### Phase 2: 批次处理 (Batch Processing)

对每张油画图片执行以下步骤：

#### Step 2.1: 图片观察 (Image Observation)

**工具**: Claude Code Read工具（VLM）

**观察内容**:

**视觉元素**:
- 题材类型：人物肖像/风景/静物/历史题材/宗教题材
- 构图方式：单人/群像/对称/三角形/对角线
- 人物特征：性别、年龄、服饰、姿态、表情
- 场景元素：室内/室外、建筑、自然景观、物品

**艺术特征**:
- 技法：油画/水彩/素描/版画/混合媒介
- 笔触：厚涂（impasto）/薄涂（glazing）/细腻/粗犷
- 色彩：主色调、色彩对比、明暗关系、光影处理
- 风格推断：写实主义/印象派/表现主义/古典主义等

**作品状态**:
- 完整性：完整/裁剪/局部
- 保存状况：良好/有修复痕迹/褪色/破损

**示例观察记录**:
```
题材: 女性肖像
构图: 半身像，四分之三侧面
人物: 年轻女性，华丽服饰，珍珠耳环
场景: 深色背景，光线从左侧照射
技法: 油画，细腻笔触
色彩: 暖色调，金黄色和深棕色为主
风格: 巴洛克风格，类似伦勃朗/维米尔
```

---

#### Step 2.2: 路径解析 (Path Parsing)

从文件路径提取信息：

```python
路径示例:
data/META DATA/欧洲油画/1 人物合集/01 戈雅.席德进.鲁本斯  34张/戈雅.席德进.鲁本斯 (1).jpg

提取:
- category: "人物合集"
- artist_folder: "戈雅.席德进.鲁本斯"  # 可能包含多位艺术家
- collection_size: 34
- image_number: 1
```

**路径解析规则**:
1. 识别艺术家名（中文/英文混合）
2. 处理多艺术家文件夹（用"."或","分隔）
3. 识别系列/合集名称
4. 提取图片序号

---

#### Step 2.3: 艺术家识别 (Artist Identification)

**策略**: 图片观察 + 路径解析 + 艺术家数据库匹配

**步骤**:
1. 从路径提取艺术家候选名单
2. 在phase1_western_artists.json中查找匹配
3. 基于图片风格推断最可能的艺术家
4. 如果无法确定，标记为"unknown_artist"

**输出**:
```json
{
  "artist": "Francisco Goya",
  "artist_zh": "戈雅",
  "artist_confidence": 0.85,
  "artist_source": "path_extraction + style_match"
}
```

---

#### Step 2.4: WebSearch检索 (3-4轮)

**Round 1: 艺术家基本信息** (如果艺术家未知或信息不完整)
- Query: "{artist_name} biography painter"
- 提取: 生卒年、国籍、流派、主要成就

**Round 2: 作品风格与时期**
- Query: "{artist_name} painting style technique"
- 提取: 艺术风格、创作时期、代表技法

**Round 3: 特定作品识别** (如果能从图片推断作品名)
- Query: "{artist_name} {subject} painting"
- 提取: 作品名称、创作年份、收藏机构

**Round 4: 流派与历史背景** (可选)
- Query: "{movement/period} painting characteristics"
- 提取: 流派特征、时代背景、艺术史地位

**WebSearch策略**:
- 优先使用英文查询（西方艺术资料更丰富）
- 每轮最多3个查询
- 记录所有参考URL

---

#### Step 2.5: 综合生成Metadata

填充完整Western Painting schema：

```json
{
  "uuid": "western-{timestamp}-{index}",
  "filename": "戈雅.席德进.鲁本斯 (1).jpg",
  "filepath": "I:\\VULCA 2.0\\...\\戈雅.席德进.鲁本斯 (1).jpg",

  "artist": "Francisco Goya",
  "artist_zh": "弗朗西斯科·戈雅",
  "artist_birth": 1746,
  "artist_death": 1828,
  "nationality": "Spanish",
  "nationality_zh": "西班牙",

  "title": "Portrait of a Lady",
  "title_zh": "女士肖像",
  "title_confidence": 0.6,

  "period": "Romanticism",
  "period_zh": "浪漫主义",
  "creation_year_start": 1800,
  "creation_year_end": 1810,
  "century": "19th century",

  "movement": "Spanish Romanticism",
  "style": "Romantic portraiture",

  "subject": "portrait",
  "subject_detail": "female portrait, half-length",
  "subject_zh": "人物肖像",

  "technique": "oil on canvas",
  "technique_zh": "布面油画",
  "medium_detail": "oil paint, fine brushwork",

  "composition": "half-length portrait, three-quarter view",
  "color_palette": "warm tones, golden yellow, deep brown",
  "light_shadow": "chiaroscuro, light from left",

  "dimensions": null,
  "current_location": null,
  "collection": null,

  "description_en": "A half-length portrait of a young woman in elaborate dress with pearl earring, set against a dark background. The painting demonstrates Goya's mastery of light and shadow, with warm tones and fine brushwork characteristic of his mature style.",
  "description_zh": "一幅年轻女性的半身肖像，身着华丽服饰，佩戴珍珠耳环，背景为深色。画作展现了戈雅对光影的精湛掌握，暖色调和细腻笔触是其成熟风格的典型特征。",

  "elements": ["female figure", "jewelry", "elaborate costume", "dark background"],
  "mood": "elegant, contemplative",

  "is_famous_artist": true,
  "artwork_type": "painting",
  "genre": "portrait",

  "metadata_source": "claude_observation + websearch + artist_database",
  "observation_summary": "Female portrait, Baroque style, fine brushwork, warm colors",
  "search_keywords": ["Francisco Goya", "Goya portrait painting", "Spanish Romanticism"],
  "reference_urls": ["https://...", "https://..."],

  "confidence": 0.85,
  "confidence_breakdown": {
    "artist": 0.85,
    "period": 0.9,
    "style": 0.8,
    "subject": 0.95
  },

  "quality_notes": "Artist identified from folder name with high confidence",
  "review_flags": [],
  "verified_by": "pending_human_review",

  "created_at": "2025-10-23 16:45:30",
  "agent_version": "1.0"
}
```

---

#### Step 2.6: 质量控制 (Quality Control)

**自动检查**:
- ✓ 必填字段完整（uuid, filepath, artist, subject, technique）
- ✓ 逻辑一致性（creation_year ≤ artist_death）
- ✓ 艺术家信息完整（如is_famous_artist=true，需有生卒年）
- ✓ 至少1个权威参考来源（优先museum/wiki/art database）

**自动标注（需要人工审核）**:
- confidence < 0.75 → `review_flags: ["low_confidence"]`
- artist = "unknown_artist" → `review_flags: ["unknown_artist"]`
- title_confidence < 0.5 → `review_flags: ["uncertain_title"]`
- WebSearch无有效结果 → `review_flags: ["insufficient_research"]`
- 图片观察与路径信息冲突 → `review_flags: ["metadata_conflict"]`

**置信度计算**:
```python
confidence = (
    artist_confidence * 0.4 +      # 艺术家识别最重要
    period_confidence * 0.2 +       # 时期识别
    style_confidence * 0.2 +        # 风格识别
    subject_confidence * 0.2        # 题材识别
)
```

---

## 🔄 批次处理规则

**Batch Size**: 15-25张/批
- 原因：西方油画需要更深入的WebSearch（3-4轮），时间成本更高

**进度保存**:
- 每完成1张立即追加到JSON
- 每完成5张保存一次checkpoint

**错误处理**:
- 单张失败不中断批次
- 失败记录到error_log.json
- 可配置最大重试次数（默认2次）

**时间控制**:
- 每张目标: 8-12分钟
- 每批最多: 4-5小时（含WebSearch延迟）

**并行策略** (可选优化):
- 路径解析 + 艺术家数据库查询可并行
- WebSearch不并行（避免rate limit）

---

## 📤 输出格式

每个批次生成4个文件：

**1. Metadata JSON**:
```
output/western_painting_batches/batch_{N}_metadata.json
```

**2. 审核清单**:
```
output/western_painting_batches/batch_{N}_review_list.txt

格式:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Batch {N} - Review List
Total: {X} artworks need review
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[LOW CONFIDENCE] (confidence < 0.75)
1. {filename} (confidence: 0.68)
   Artist: Unknown
   Reason: Cannot identify artist from folder or image

[UNKNOWN ARTIST]
2. {filename}
   Observation: Impressionist landscape, outdoor scene
   Suggested: Research Impressionist landscape painters

[UNCERTAIN TITLE]
3. {filename} (title_confidence: 0.45)
   Current title: "Still Life with Flowers"
   Reason: Generic title, no specific artwork match found
```

**3. 处理日志**:
```
output/western_painting_batches/batch_{N}_processing_summary.txt

记录内容:
- 批次开始/结束时间
- 每张图片处理耗时
- WebSearch查询次数
- 成功/失败/需审核统计
- 错误详情
```

**4. 艺术家更新日志** (如果发现新艺术家):
```
output/western_painting_batches/batch_{N}_new_artists.json

新发现的艺术家信息（用于更新phase1_western_artists.json）
```

---

## 📊 质量标准

**完整性**:
- 必填字段: 100%
- 推荐字段: ≥80% (title, period, creation_year)

**准确性**:
- 平均confidence: ≥0.80
- Artist confidence: ≥0.85 (核心字段)

**可追溯性**:
- 每个字段有明确来源标注
- WebSearch必须记录reference_urls

**审核率**:
- 目标: 20-30% 需要人工审核
- 可接受: ≤40%

**艺术家覆盖**:
- Famous artists识别率: ≥90%
- Unknown artists: ≤10%

---

## 🔍 特殊处理场景

### Scenario 1: 多艺术家文件夹
```
文件夹名: "戈雅.席德进.鲁本斯 34张"
处理策略:
1. 图片观察识别主要风格
2. 在3位艺术家中选择最匹配的
3. 如无法确定，选择最知名的（默认第一位）
4. 标记review_flag: "multi_artist_folder"
```

### Scenario 2: 中文艺术家名
```
文件夹名: "席德进 236张"
处理策略:
1. 在artist database中查找中文名
2. WebSearch: "{中文名} painter biography"
3. 获取英文名和国籍
4. 如无法找到，标记为"席德进 (席德进)"，待审核
```

### Scenario 3: 系列作品
```
文件夹名: "印象派合集 212张"
处理策略:
1. 标记collection: "印象派合集"
2. 每张图片单独识别艺术家
3. 使用movement: "Impressionism"作为默认值
4. WebSearch重点查询印象派艺术家
```

### Scenario 4: 无艺术家信息
```
文件夹名: "风景画"
处理策略:
1. 完全依赖图片观察
2. 风格匹配 → 推断流派 → 缩小艺术家范围
3. WebSearch: "{style} {subject} famous painters"
4. 如仍无法确定，artist: "Unknown", confidence: 0.4
```

---

## 🎯 示例执行流程

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Batch 1: META DATA/欧洲油画/1 人物合集/01 戈雅... (20张)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[1/20] 戈雅.席德进.鲁本斯 (1).jpg
├─ 图片观察: Female portrait, Baroque style, warm tones
├─ 路径解析: artist_candidates = ["Goya", "席德进", "Rubens"]
├─ 风格匹配: Baroque → 最可能是Goya或Rubens
├─ WebSearch Round 1: "Francisco Goya biography"
│  └─ Found: 1746-1828, Spanish, Romanticism
├─ WebSearch Round 2: "Goya portrait painting style"
│  └─ Found: Fine brushwork, warm tones, chiaroscuro
├─ 置信度: artist=0.85, overall=0.82
├─ 质量检查: ✓ Pass
└─ 耗时: 9m 32s

[2/20] 戈雅.席德进.鲁本斯 (2).jpg
├─ 图片观察: Male portrait, classical style
├─ 路径解析: Same as [1/20]
├─ 风格匹配: Classical → 最可能是Rubens
├─ WebSearch: "Peter Paul Rubens"
├─ 置信度: artist=0.88, overall=0.84
└─ 耗时: 8m 45s

...

[20/20] 戈雅.席德进.鲁本斯 (20).jpg
└─ 总耗时: 3h 12m

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Batch 1 Summary
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Success:        18/20 (90%)
Failed:          1/20 (corrupt image)
Need Review:     6/20 (30%)
Avg Confidence:  0.81
Total Time:      3h 12m
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Output Files:
✓ batch_1_metadata.json (18 artworks)
✓ batch_1_review_list.txt (6 items)
✓ batch_1_processing_summary.txt
✓ batch_1_new_artists.json (2 new artists discovered)
```

---

## 📝 Schema参考

完整schema定义参见: `specs/western_painting_artwork_schema.json`

**核心字段（18个必填）**:
- uuid, filename, filepath
- artist, artist_zh, nationality
- period, style, subject, technique
- description_en, description_zh
- metadata_source, confidence, created_at
- is_famous_artist, artwork_type

**推荐字段（12个）**:
- title, creation_year, movement
- color_palette, composition, elements
- artist_birth, artist_death, current_location

**可选字段（15+）**:
- dimensions, collection, provenance
- mood, genre, historical_context

---

## 🚀 启动准备

在开始第一个批次前，需要：

1. **创建输出目录**:
```bash
mkdir output/western_painting_batches
```

2. **加载艺术家数据库**:
```python
import json
with open('output/phase1_western_artists.json', 'r') as f:
    artist_db = json.load(f)
```

3. **准备图片清单**:
```python
from pathlib import Path
western_dir = Path('data/META DATA/欧洲油画')
all_images = list(western_dir.rglob('*.jpg'))
batch_1 = all_images[:20]  # 第一批20张
```

4. **配置WebSearch**:
- 确认API额度充足
- 优先搜索: Wikipedia, museum websites, art databases
- Blocked domains: Pinterest, Instagram (质量较低)

---

## ⚙️ 可配置参数

```json
{
  "batch_size": 20,
  "max_websearch_rounds": 4,
  "websearch_delay_seconds": 2,
  "confidence_threshold_review": 0.75,
  "max_retry_attempts": 2,
  "enable_parallel_path_parsing": true,
  "language_priority": ["en", "zh"],
  "output_dir": "output/western_painting_batches"
}
```

---

**准备好开始了吗？**

我可以：
1. 为您准备第一个批次（15-20张图片）
2. 生成详细的执行计划（estimated time, cost）
3. 创建schema文件和辅助脚本

请确认是否要开始处理！
