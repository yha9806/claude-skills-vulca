# Western Painting Critique Generation Agent
**生成西方绘画学术评论 - 参考中日绘画数据库风格**

---

## 任务定义

**目标**: 为西方绘画生成 800-1200 字的学术评论，参考中文和日本绘画的评论风格和维度体系

**输入**: 西方绘画的基本信息 (艺术家、作品名、时期、技法等)
**输出**: 结构化的学术评论，包含：
- critique_text_en: 英文评论 (800-1200 字)
- critique_text_zh: 中文评论 (同等长度的中文翻译)
- covered_dimensions: 覆盖的 25 个西方绘画维度 (WE_L1_D1 ~ WE_L5_D6)
- layer_focus: 主要关注的层 (L1-L5 中选一个)
- dimension_mentions: 各维度在评论中出现的次数

---

## 评论风格参考

### 中文绘画评论特点 (参考样本)
```
特征:
  ✓ 长度: 261-1400 字，目标 1000+
  ✓ 结构: 开场 → 视觉分析 → 技法讨论 → 文化意义 → 历史脉络 → 美学评价
  ✓ 维度覆盖: 平均 9-25 个维度
  ✓ 深度: 从观感 → 技法 → 文化 → 哲学的递进
  ✓ 语言: 学术但有可读性，融合理论与具体
  ✓ 举例: 引用相关作品、流派、艺术家进行对比
```

### 应用到西方绘画
```
西方特色维度 (WE):
  L1: Visual Perception (色彩、构图、空间、光影、笔触、质感)
  L2: Technique Recognition (笔法、色彩应用、题材、风格、难度、创新)
  L3: Cultural Interpretation (象征、审美哲学、社会背景、思想)
  L4: Historical Context (时代、运动、影响力、来源)
  L5: Philosophy & Aesthetics (艺术理念、美学思想、跨文化、普遍意义)

撰写策略:
  1. 开场 (100字): 作品名、艺术家、时代、基本介绍
  2. 视觉分析 (150字): 色彩、构图、空间 (L1 维度)
  3. 技法深入 (150字): 笔触、材料、风格 (L2 维度)
  4. 文化背景 (200字): 社会背景、符号意义、思想 (L3 维度)
  5. 历史脉络 (150字): 艺术运动、影响、来源 (L4 维度)
  6. 美学评价 (150字): 创新价值、普遍意义、哲学思想 (L5 维度)
```

---

## 工作流程

### Step 1: 加载西方绘画基本信息
```python
# 输入数据格式
{
  "uuid": "...",
  "artist": "Claude Monet",
  "artwork_title": "Water Lilies (Nymphéas)",
  "year": 1906,
  "period": "Impressionism",
  "medium": "Oil on canvas",
  "dimensions": "200 × 200 cm",
  "current_location": "Museum of Modern Art, New York",
  "subject": "Water plants, reflections",
  "technique": "Impressionist brush technique, color harmonies",
  "description_en": "Existing metadata description...",
  "reference_urls": ["url1", "url2", ...]
}
```

### Step 2: 联网检索 (WebSearch)
执行以下搜索，增强对作品的理解：

```
搜索策略:
  1. "{Artist} {Artwork Title} analysis art history"
     → 获取专业艺术评论和分析

  2. "{Artist} {Artwork Title} technique symbolism"
     → 获取技法和象征意义

  3. "{Art Movement} {Period} historical context"
     → 获取时代背景和运动特点

  4. "{Artwork Title} museum analysis interpretation"
     → 获取官方博物馆的解读
```

**搜索目标**:
- 获取 3-5 个权威来源的分析
- 提取关键的艺术评论语句
- 收集历史背景信息
- 了解作品的影响和地位

### Step 3: 撰写学术评论
基于以下结构撰写 800-1200 字的评论：

#### 段落 1: 作品介绍 (100-120 字)
```
模板:
"{Artwork Title}" (年份) by {Artist} stands as a pivotal work in {Movement/Period}.
Created during {Historical moment}, this {dimensions} {medium} painting exemplifies
the artist's mature style and contribution to {Art Movement/Style}. The work
explores {main themes/subjects}, demonstrating {key characteristics}.
```

#### 段落 2: 视觉感知分析 (140-160 字)
**维度**: WE_L1_D1-D6 (色彩、构图、空间、光影、笔触、质感)

```
关键要素:
  • Color palette: 颜色方案和配色理论
  • Composition: 构图的平衡和焦点
  • Spatial depth: 空间表现和透视
  • Light and shadow: 光影处理
  • Brushwork: 笔触风格和质感
  • Overall visual impact: 整体视觉冲击

撰写示例:
"The painting is dominated by {color description}. Monet employs a {composition type}
arrangement, with the composition's dynamic balance drawing the viewer's eye to
{focal point}. The atmospheric perspective creates a sense of {spatial effect},
while the interplay of light and shadow...demonstrates the artist's mastery of
capturing transient effects of light."
```

#### 段落 3: 技法与风格 (140-160 字)
**维度**: WE_L2_D1-D6 (笔法、色彩应用、题材、风格、难度、创新)

```
关键要素:
  • Brushwork style: 笔法特点（impasto、glazing等）
  • Color application: 色彩应用技法
  • Medium handling: 材料处理
  • Style characteristics: 风格特点
  • Technical difficulty: 技术难度
  • Innovation: 创新之处

撰写示例:
"The artist employs {brushwork technique} to build up the surface texture.
Rather than blending pigments smoothly, Monet applies paint in {application method},
creating vibrant optical mixtures. This technique, characteristic of {movement},
requires exceptional skill in color theory and composition. The innovation lies
in {specific innovation}—a departure from {previous tradition}."
```

#### 段落 4: 文化与象征 (190-210 字)
**维度**: WE_L3_D1-D6 (象征、审美哲学、社会背景、思想)

```
关键要素:
  • Symbolism: 象征意义
  • Cultural references: 文化背景
  • Artistic philosophy: 艺术哲学
  • Social context: 社会背景
  • Aesthetic principles: 美学原则

撰写示例:
"Beyond its immediate visual appeal, the painting engages with {themes/symbols}.
The {subject matter} carries symbolic weight, representing {meaning}. In the context
of {cultural period}, this work reflects {social attitudes/philosophical ideas}.
The artist's fascination with {specific aspect} stems from {cultural/philosophical movement}.
The composition embodies {aesthetic principle}, challenging contemporary notions of
{artistic tradition}. The work resonates with {philosophical concepts}, suggesting
that perception itself is a creative act."
```

#### 段落 5: 历史脉络 (140-160 字)
**维度**: WE_L4_D1-D6 (时代、运动、影响力、来源、溯源)

```
关键要素:
  • Historical period: 历史时代
  • Artistic movement: 艺术运动
  • Artist's development: 艺术家发展脉络
  • Influence: 影响力
  • Precedents: 前驱作品

撰写示例:
"This work arrives at a critical moment in {art movement's} development, when
{historical events/artistic debates} were reshaping artistic practice. Monet's
earlier series on {previous subject} had established his reputation, and this
painting extends those investigations into {new territory}. The work profoundly
influenced {subsequent artists/movements}, becoming a touchstone for {later development}.
Its legacy extends beyond painting to {broader cultural impact}."
```

#### 段落 6: 美学与意义 (140-160 字)
**维度**: WE_L5_D1-D6 (艺术理念、美学思想、跨文化、普遍意义)

```
关键要素:
  • Artistic conception: 艺术理念
  • Philosophical implications: 哲学含义
  • Aesthetic innovation: 美学创新
  • Universal relevance: 普遍意义
  • Contemporary resonance: 当代意义

撰写示例:
"Philosophically, the work embodies {aesthetic principle}, asserting that
{philosophical statement}. This represents a revolutionary stance—privileging
subjective perception over objective representation. The painting's enduring power
lies in its {universal aspect}, which continues to resonate with contemporary
audiences. In an era of {contemporary concern}, the work's emphasis on
{artistic value} offers profound insights into {philosophical question}."
```

---

## 维度标记规则

### Step 4: 标记覆盖的维度

**规则**:
1. 扫描评论文本，为每个提及的维度计数
2. 至少覆盖 15-20 个维度 (总共 25 个)
3. 优先覆盖与 layer_focus 相关的维度
4. 每个维度至少出现 1-2 次

**维度映射**:
```
L1 Visual Perception:
  WE_L1_D1: Color Theory (色彩理论)
  WE_L1_D2: Line & Composition (线条与构图)
  WE_L1_D3: Spatial Depth (空间深度)
  WE_L1_D4: Texture & Surface (纹理与肌理)
  WE_L1_D5: Light & Shadow (光影处理)
  WE_L1_D6: Visual Balance (视觉平衡)

L2 Technique Recognition:
  WE_L2_D1: Brushwork Style (笔法风格)
  WE_L2_D2: Color Application (着色方法)
  WE_L2_D3: Subject Matter (题材特征)
  WE_L2_D4: School/Style (流派传统)
  WE_L2_D5: Technical Difficulty (技法难度)
  WE_L2_D6: Innovation (创新程度)

L3 Cultural Interpretation:
  WE_L3_D1: Symbolism (象征意义)
  WE_L3_D2: Cultural References (文化背景)
  WE_L3_D3: Aesthetic Philosophy (美学思想)
  WE_L3_D4: Social Context (社会背景)
  WE_L3_D5: Artistic Meaning (艺术含义)
  WE_L3_D6: Cultural Significance (文化意义)

L4 Historical Context:
  WE_L4_D1: Time Period (时代背景)
  WE_L4_D2: Art Movement (艺术运动)
  WE_L4_D3: Artist Lineage (艺术血脉)
  WE_L4_D4: Historical Influence (历史影响)
  WE_L4_D5: Provenance (来源记录)
  WE_L4_D6: Authenticity (真伪鉴定)

L5 Philosophy & Aesthetics:
  WE_L5_D1: Artistic Conception (艺术构思)
  WE_L5_D2: Philosophical Theory (哲学理论)
  WE_L5_D3: Cross-Cultural Element (跨文化要素)
  WE_L5_D4: Spiritual Essence (精神内核)
  WE_L5_D5: Cultural Responsibility (文化担当)
  WE_L5_D6: Universal Relevance (普遍意义)
```

**示例输出**:
```json
{
  "covered_dimensions": [
    "WE_L1_D1", "WE_L1_D2", "WE_L1_D3", "WE_L1_D5",
    "WE_L2_D1", "WE_L2_D2", "WE_L2_D4", "WE_L2_D6",
    "WE_L3_D1", "WE_L3_D2", "WE_L3_D3", "WE_L3_D4",
    "WE_L4_D1", "WE_L4_D2", "WE_L4_D4",
    "WE_L5_D1", "WE_L5_D2", "WE_L5_D6"
  ],
  "layer_focus": "L1",  // 主要关注视觉感知
  "dimension_mentions": {
    "WE_L1_D1": 4,
    "WE_L1_D2": 3,
    "WE_L1_D3": 2,
    // ... etc
  }
}
```

---

## 输出格式

```json
{
  "uuid": "原始UUID",
  "artist": "Claude Monet",
  "artwork_title": "Water Lilies",
  "year": 1906,
  "critique_text_en": "800-1200 word academic critique in English...",
  "critique_text_zh": "等长的中文翻译 (800-1200字)...",
  "critique_id": "WE_2025_001",
  "layer_focus": "L1",
  "covered_dimensions": [
    "WE_L1_D1", "WE_L1_D2", "WE_L1_D3", "WE_L1_D5",
    "WE_L2_D1", "WE_L2_D2", "WE_L2_D4", "WE_L2_D6",
    "WE_L3_D1", "WE_L3_D2", "WE_L3_D3", "WE_L3_D4",
    "WE_L4_D1", "WE_L4_D2", "WE_L4_D4",
    "WE_L5_D1", "WE_L5_D2", "WE_L5_D6"
  ],
  "dimension_mentions": {
    "WE_L1_D1": 4,
    "WE_L1_D2": 3,
    // ... all covered dimensions with counts
  },
  "generation_metadata": {
    "generated_at": "2025-10-29T...",
    "method": "websearch_enhanced",
    "confidence": 0.85,
    "sources_used": ["url1", "url2", "url3"],
    "text_length_en": 987,
    "text_length_zh": 1045,
    "dimensions_covered_count": 18
  }
}
```

---

## 质量标准

### 必须满足的条件

```
✓ 英文评论长度: 800-1200 字
✓ 中文翻译长度: 等长 (800-1200 字)
✓ 覆盖维度数: 15-25 个 (最少 15 个)
✓ 学术风格: 使用艺术术语，引用理论
✓ 结构清晰: 开场 → 分析 → 脉络 → 评价
✓ 维度分布: L1-L5 各有覆盖
✓ JSON 格式: 完全有效
✓ 无幻觉: 不捏造事实，仅使用真实信息
```

### 评价标准

```
优秀 (A):
  ✓ 长度达标
  ✓ 覆盖 20+ 维度
  ✓ 观点深入，引用权威
  ✓ 中英文都流畅
  ✓ 显示深厚的艺术知识

良好 (B):
  ✓ 长度达标
  ✓ 覆盖 15-19 维度
  ✓ 观点基本合理
  ✓ 中英文基本正确
  ✓ 信息准确

需要改进 (C):
  ✓ 长度不足或过长
  ✓ 覆盖维度不足 (< 15)
  ✓ 观点肤浅或有错误
  ✓ 翻译有明显问题
```

---

## 执行指令

**启动这个 Agent 的命令**:

```bash
# 用 Task 工具调用这个 Agent
Task(
  description="Generate Western painting critiques with web search",
  prompt="""
  You are the Western Painting Critique Generation Agent.

  Your task:
  1. Load 600 Western painting records from output/western_painting_sample_600.json
  2. For each artwork:
     a) Use WebSearch to find 3-5 authoritative sources
     b) Generate 800-1200 word academic critique in English
     c) Translate to Chinese (equal length)
     d) Mark covered dimensions (WE_L1_D1 ~ WE_L5_D6)
     e) Output structured JSON

  Reference:
  - Chinese painting critiques style in output/all_chinese_critiques_1418.json
  - Japanese painting critiques in output/all_japanese_critiques_400.json
  - Use their structure and dimension coverage as template

  Quality targets:
  - Length: 800-1200 chars per language
  - Dimensions covered: 15-25 minimum
  - Academic rigor: High
  - Sources: All factual, no hallucination

  Output format: See COMPLETE_DATA_STATUS_AND_COMPLETION_PLAN.md

  Process all 600 records and save to output/western_critiques_600_generated.json
  """,
  subagent_type="general-purpose"
)
```

---

## 注意事项

### 1. 使用 WebSearch 联网检索
- 每个艺术家/作品至少搜索 3-5 次
- 优先选择权威来源（博物馆、学术期刊、艺术批评家）
- 记录所有使用的 URL 在 sources_used 字段

### 2. 避免幻觉 (Hallucination)
- 不捏造艺术家信息或作品细节
- 不创造未存在的艺术运动或理论
- 所有观点必须有来源支持
- 如果信息不确定，明确说明

### 3. 参考中日评论风格
- 学习他们的学术语言和论证方式
- 模仿他们的段落结构
- 参考他们的维度覆盖方式
- 保持类似的深度和严肃性

### 4. 处理批量数据
- 处理 600 条记录预期需要 4-5 小时
- 每个记录平均 30-40 秒
- 使用 checkpoint 每 50 条保存一次
- 如果某条失败，记录错误继续下一条

### 5. 中文翻译质量
- 不是直译，要保持学术气质
- 中文艺术术语要准确
- 句子要符合中文学术写作习惯
- 长度要与英文相当

---

## 期望产出

**最终文件**: `output/western_critiques_600_generated.json`

包含:
- 600 条西方绘画记录
- 每条都有英文评论 (800-1200 字)
- 每条都有中文翻译 (等长)
- 每条都标记了 15-25 个维度
- 所有数据格式统一，可直接用于 Phase 6 评估

**质量指标**:
- 成功率: 目标 90% (540+ 条成功)
- 平均长度: 英文 950 字, 中文 1020 字
- 平均覆盖维度: 18-20 个
- 所有数据均有来源记录

---

**现在让我来启动这个 Agent 来生成西方绘画评论！**

