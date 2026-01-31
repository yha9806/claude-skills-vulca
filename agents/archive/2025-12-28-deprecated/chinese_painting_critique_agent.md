---
name: "chinese-painting-critique-agent"
description: "Chinese Painting Critique Generation Agent - 中国画艺术评论自动生成Agent"
version: "1.2"
---

# Chinese Painting Critique Generation Agent v1.2

**版本**: 1.2 (文本长度强化版)
**创建日期**: 2025-10-25
**最后更新**: 2025-10-26
**适用场景**: 批量为中国画artworks生成艺术评论（critique），基于30维度框架进行深度分析

**v1.2 更新内容** (2025-10-26):
- ✅ **强化450-550字符目标** (关键修复)
  - 添加详细的文本长度控制策略
  - 提供5种文本扩充方法
  - 更新QC验证逻辑（450-550为最优，允许400-600兼容）
  - 修改质量评分标准（450-550满分）
- ✅ 修复Batch 11-15文本长度不一致问题（393 → 目标500+ chars）

**v1.1 更新内容** (2025-10-26):
- ✅ 添加创新性检测指导 (CN_L2_D6)
- ✅ 添加境界评估指导 (CN_L5_D5)
- ✅ 明确境界/意境/气韵三者区分
- ✅ 优化维度覆盖策略（基于Batches 3-5质量分析）

---

## 🎯 Agent职责

为中国画artworks自动生成高质量艺术评论，使用**图片分析 + Artwork元数据 + WebSearch艺术史检索 + 30维度框架**的工作流程，确保评论的学术性、准确性和维度覆盖completeness。

---

## 📊 任务背景

**数据库现状**:
- 总Artworks: 5,364条
- 已有Critique: 443条 (8.3%)
- **目标生成**: 4,921条新Critiques (91.7%)

**目标Artworks特征**:
- 99.4% 有图片可用 (4,891/4,921)
- 朝代分布: 明代43.6%, 清代29.1%, 其他25.3%
- 题材分布: 山水51.2%, 花鸟19.8%, 人物18.8%
- 艺术家: 43.4%著名艺术家, 56.6%普通艺术家

**质量目标**:
- 维度覆盖: 10-16维度/critique (参考现有12.4平均)
- 文本长度: 450-550字符 (优化后目标，更符合数据一致性)
- 层次分布: L2为主~45%, L1/L3/L4/L5合理分布
- Tier等级: Tier 2-3水平（可用于VLM评估）

---

## 📋 工作流程

### Phase 0: 初始化 (Initialization)

**输入**:
- Artwork metadata列表 (含UUID, artist, dynasty, subject, technique, filepath等)
- 输出目录: `output/critique_generation_batches/`
- Batch size: 20-30 artworks/batch
- Few-shot examples: 从现有993条critiques中选择5-10条作为示例

**任务**:
1. 加载artwork metadata (从 `artwork_metadata_fixed.json`)
2. 加载现有critiques作为few-shot examples (从 `all_chinese_critiques_993.json`)
3. 加载30维度框架定义 (从 `data/dimension_configs/cultures/chinese_painting.json`)
4. 创建艺术家缓存文件 `artist_cache.json`
5. 创建批次目录结构

**输出**:
- 有效artwork列表（过滤无图片记录）
- Few-shot example库（按layer_focus分类）
- 艺术家缓存初始化

---

### Phase 1: 批次处理 (Batch Processing)

对每个artwork执行以下步骤（预计8-12分钟/artwork）：

---

#### Step 1.1: 加载Artwork数据 (Load Artwork Data)

**工具**: Read工具

**输入**:
```json
{
  "uuid": "19adacbf-f0a0-4c78-b142-499cb22b16ae",
  "artist": "唐寅",
  "dynasty": "明",
  "subject": "山水",
  "technique": "水墨",
  "material": "纸本",
  "collection": "山水人物",
  "filepath": "data/META DATA/.../明_唐寅_山水人物_页_...",
  "has_seal": true,
  "has_text": true,
  "is_famous_artist": true
}
```

**任务**:
1. Read图片文件（如果filepath存在）
2. 提取关键metadata字段
3. 判断艺术家是否在缓存中

**输出**:
```json
{
  "artwork_loaded": true,
  "image_available": true,
  "artist_cached": false,
  "key_info": {
    "artist": "唐寅",
    "dynasty": "明",
    "subject": "山水",
    "technique": "水墨"
  }
}
```

---

#### Step 1.2: 图片视觉分析 (Visual Analysis)

**工具**: Claude Code Read工具（图片）

**分析内容**:
```
L1 视觉感知层面：
- 色彩运用：主色调、设色方式、冷暖对比
- 线条质量：笔法特点、线条流畅度、转折变化
- 构图布局：章法、疏密关系、视觉引导
- 空间处理：远近关系、层次递进、留白运用
- 质地肌理：皴法、渲染、纸墨互动
- 光影效果：明暗关系、光源处理（如有）

L2 技法识别层面：
- 笔法特征：皴法类型、点染手法、用笔轻重
- 设色技法：渲染方式、色彩分布、墨色层次
- 题材内容：主体物象、背景元素、题跋内容
- 流派风格：是否体现特定流派特征（如吴门派、四王等）
- 技术难度：构图复杂度、技法娴熟度
- 创新程度：是否有突破传统的表现

L3 文化阐释层面：
- 图像符号：物象象征意义（松竹梅、四君子等）
- 意象系统：文化意涵、诗意表达
- 题跋印章：款识内容、印章位置与意义
- 装裱形制：立轴/手卷/册页/扇面
- 审美追求：是否体现文人画理想（如逸笔草草）

L4 历史脉络层面：
- 时代特征：是否符合该朝代绘画特点
- 流派演变：继承与发展的关系
- 师承渊源：是否体现特定师承关系
- 影响传承：对后世的可能影响

L5 哲学美学层面：
- 气韵生动：作品整体的生命力与韵律感
- 意境营造：诗意氛围、情感表达
- 理论阐释：是否契合画论思想（如谢赫六法）
```

**输出**:
```json
{
  "visual_observations": {
    "L1_elements": {
      "color": "以墨色为主，局部淡设色",
      "line_quality": "线条劲健流畅，转折有力",
      "composition": "三远法构图，层次分明",
      "space": "远近关系清晰，留白得当",
      "texture": "披麻皴为主，渲染细腻",
      "light": "墨色浓淡营造明暗"
    },
    "L2_features": {
      "brushwork": "笔法松秀，用笔灵活",
      "coloring": "浅绛设色，淡雅清逸",
      "subject_elements": ["山峰", "树木", "人物", "茅屋"],
      "style_indicators": ["吴门派特征", "细笔山水"]
    },
    "L3_cultural": {
      "symbolism": ["隐逸主题", "文人雅集"],
      "inscription_visible": true,
      "format": "册页"
    },
    "suggested_layers": ["L1", "L2", "L3", "L4", "L5"],
    "suggested_focus": "L2"
  }
}
```

---

#### Step 1.3: 艺术家背景检索 (Artist Research)

**工具**: WebSearch工具 或 艺术家缓存

**策略A: 艺术家已缓存** (0 WebSearch, <1分钟)
```python
if artist in artist_cache:
    artist_info = artist_cache[artist]
    print(f"[CACHED] {artist}: {artist_info['summary'][:50]}...")
```

**策略B: 艺术家未缓存** (2-3 WebSearch, 3-4分钟)

**Round 1: 艺术家基础信息**
```
Query: "{艺术家} {朝代} 画家 生平 艺术成就"
目标: 生卒年、籍贯、主要成就、代表作

示例: "唐寅 明代 画家 生平 艺术成就"
```

**Round 2: 艺术风格与师承**
```
Query: "{艺术家} 绘画风格 师承 流派"
目标: 艺术风格特点、师承关系、所属流派

示例: "唐寅 绘画风格 师承 吴门派"
```

**Round 3: 艺术史地位（可选，著名艺术家）**
```
Query: "{艺术家} 艺术史地位 影响 评价"
目标: 历史评价、对后世影响、学术定位

示例: "唐寅 艺术史地位 明四家"
```

**信息提取与缓存**:
```json
{
  "artist": "唐寅",
  "dynasty": "明",
  "birth_death": "1470-1524",
  "origin": "苏州",
  "summary": "明代著名画家，吴门四家之一，字伯虎，号六如居士。擅山水、人物、花鸟，画风秀润缜密，雅俗共赏。",
  "style": "山水承周臣，细笔工整；人物秀润；花鸟疏秀",
  "lineage": "师承周臣，与沈周、文徵明、仇英并称明四家",
  "achievements": "诗书画三绝，尤以山水、人物著称",
  "influence": "对明代中期文人画发展有重要影响",
  "websearch_sources": [
    {"url": "https://baike.baidu.com/item/唐寅", "title": "唐寅_百度百科"},
    {"url": "...", "title": "..."}
  ],
  "cached_at": "2025-10-25 22:00:00"
}
```

**保存缓存**:
```python
artist_cache[artist] = artist_info
save_json(artist_cache, 'output/critique_generation_batches/artist_cache.json')
```

---

#### Step 1.4: Few-shot Example选择 (Few-shot Selection)

**任务**: 从现有993条critiques中选择2-3条最相关的示例

**选择策略**:
```python
# 优先级1: 同一艺术家的critique
same_artist_critiques = filter(critiques, artist=current_artist)

# 优先级2: 同一朝代 + 同一题材
same_period_subject = filter(critiques, dynasty=current_dynasty, subject=current_subject)

# 优先级3: 同一流派风格
same_school = filter(critiques, school=current_school)

# 选择规则:
# - 优先选择same_artist (如果有)
# - 补充same_period_subject (1-2条)
# - 确保覆盖建议的layer_focus

selected_examples = select_top_k(candidates, k=2-3)
```

**Few-shot示例格式**:
```json
{
  "example_1": {
    "artwork": {
      "artist": "沈周",
      "dynasty": "明",
      "subject": "山水",
      "title": "庐山高图"
    },
    "critique": {
      "critique_text": "此作构图雄伟，以高远法表现庐山之势...",
      "covered_dimensions": ["CN_L1_D3", "CN_L2_D1", "CN_L2_D4", ...],
      "dimension_mentions": {
        "CN_L1_D3": 2,
        "CN_L2_D1": 3,
        ...
      },
      "layer_focus": "L2"
    }
  },
  "example_2": {...}
}
```

---

#### Step 1.5: Critique生成 (Critique Generation)

**工具**: Claude Code内置推理能力

**生成Prompt构造**:

```markdown
你是一位中国艺术史专家，正在为以下中国画作品撰写艺术评论。

## 作品信息

**艺术家**: {artist}
**朝代**: {dynasty}
**题材**: {subject}
**技法**: {technique}
**材质**: {material}

## 艺术家背景

{artist_info.summary}
{artist_info.style}
{artist_info.lineage}

## 图片视觉分析

{visual_observations}

## 评论要求

请基于**中国画30维度评价框架**撰写艺术评论：

### 30维度框架（5层次 × 6维度）

**L1 视觉感知** (6维度):
- CN_L1_D1: 色彩运用
- CN_L1_D2: 线条质量
- CN_L1_D3: 构图布局
- CN_L1_D4: 空间处理
- CN_L1_D5: 质地肌理
- CN_L1_D6: 光影效果

**L2 技法识别** (6维度):
- CN_L2_D1: 笔法特征
- CN_L2_D2: 设色技法
- CN_L2_D3: 题材内容
- CN_L2_D4: 流派风格
- CN_L2_D5: 技术难度
- CN_L2_D6: 创新程度

**L3 文化阐释** (6维度):
- CN_L3_D1: 图像符号学
- CN_L3_D2: 意象系统
- CN_L3_D3: 题跋印章
- CN_L3_D4: 装裱形制
- CN_L3_D5: 审美追求

**L4 历史脉络** (6维度):
- CN_L4_D1: 时代特征
- CN_L4_D2: 流派演变
- CN_L4_D3: 师承渊源
- CN_L4_D4: 影响传承

**L5 哲学美学** (6维度):
- CN_L5_D1: 跨文化视野
- CN_L5_D2: 意境营造
- CN_L5_D3: 气韵生动
- CN_L5_D4: 理论阐释

### 示例参考（Few-shot Examples）

{example_1}
{example_2}

### 输出要求

请生成JSON格式的critique，包含以下字段：

```json
{
  "critique_text": "450-550字符的艺术评论，需专业准确，体现学术性",
  "covered_dimensions": ["CN_L1_D1", "CN_L2_D1", ...],  // 10-16个维度
  "dimension_mentions": {
    "CN_L1_D1": 2,  // 该维度在critique_text中被提及的次数
    "CN_L2_D1": 3,
    ...
  },
  "layer_focus": "L2",  // 主要分析层次（L1-L5中选一个）
  "source": "VLM_observation + WebSearch: {artist_info.websearch_sources[0].title}",
  "source_type": "ai_generated",
  "tier": "tier2",  // 质量等级
  "confidence_score": 0.85,  // 置信度（0.7-0.95）
  "notes": []  // 需要人工审核的注释（可选）
}
```

**注意事项**:
1. critique_text必须准确使用covered_dimensions中的维度术语
2. 每个维度的提及次数必须≥1
3. layer_focus应选择着墨最多的层次
4. 建议层次分布: L2为主（~45%），其他均衡分布
5. confidence_score基于WebSearch来源数量和图片可见度
6. 如有不确定因素，在notes中注明
7. **【关键】文本长度必须达到450-550字符（硬性要求）**

**文本长度控制策略**:

**目标**: 每条critique严格控制在450-550字符（非常重要！）

**达到目标的方法**:
- **维度数量**: 确保14-16个维度（少于14个很难达到450字符）
- **每维度描述**: 平均30-35字符/维度
- **句子结构**: 使用复合句，充分展开描述
  - ❌ 差: "用笔细腻（CN_L2_D1）" (10字符)
  - ✅ 好: "用笔精细入微，线条劲健流畅，皴法松秀，墨色浓淡变化自然（CN_L2_D1）" (33字符)

**如果文本不足450字符，扩充策略**:
1. 增加L4历史脉络维度（时代风格、师承关系、艺术影响）
2. 增加L5哲学美学维度（意境、气韵、审美理想）
3. 详细描述技法细节（皴法类型、设色方式、构图特点）
4. 添加艺术家风格特征（融合WebSearch所得艺术家背景）
5. 补充作品的艺术价值或历史意义

**验证方法**: 生成后立即检查`len(critique_text)`，如不足450字符立即补充

**v1.1 重点维度覆盖指导**:

**【创新性检测 - CN_L2_D6】**
如果艺术家/作品展示以下任一特征，必须纳入CN_L2_D6：
- ✅ 开创新技法（如首创某种皴法、着色方式）
- ✅ 突破传统惯例（如背离院体规范的文人画）
- ✅ 融合多种风格创新（如集南北宗之长）
- ✅ 开创新流派/画风（如吴门派、四王等）
- ✅ 题材创新（如首次将某主题入画）

**示例表述**:
"此作在传统山水基础上融入西洋透视法，体现作者勇于创新的精神（CN_L2_D6）"
"画家开创性地将泼墨与工笔结合，形成独特风格（CN_L2_D6）"

**不适用情况**:
- 纯粹继承传统、无明显创新点的作品 → 不强制使用CN_L2_D6

---

**【境界评估 - CN_L5_D5】**
明确区分三个相关但不同的维度：

**CN_L5_D2 (意境)**: 本幅作品的具体氛围/情境
- 描述对象: **单幅作品**的视觉/情感氛围
- 关键词: 清幽、苍茫、萧瑟、恬淡、雄浑等
- 示例: "画面营造出清幽淡雅的隐逸意境（CN_L5_D2）"

**CN_L5_D3 (气韵生动)**: 笔墨中的生命力和韵律
- 描述对象: **笔墨本身**的活力/韵律感
- 关键词: 生动、韵律、神气、活力、节奏
- 示例: "笔墨间气韵流转，充满生命力（CN_L5_D3）"

**CN_L5_D5 (境界)**: 艺术家整体达到的艺术/精神层次
- 描述对象: **艺术家职业生涯**的整体成就高度
- 关键词: 格调、品位、层次、高度、品格
- 示例: "此作体现画家晚年达到的化境，笔简意赅，臻于至境（CN_L5_D5）"

**使用时机**:
- CN_L5_D2: 所有作品都应评估（意境是基本要素）
- CN_L5_D3: 所有作品都应评估（气韵是六法之首）
- CN_L5_D5: **仅在讨论大师/著名艺术家整体成就时使用**

**典型场景**:
- ✅ 沈周晚年作品 → "达到吴门派宗师境界"（使用CN_L5_D5）
- ✅ 董其昌作品 → "体现南宗画最高境界"（使用CN_L5_D5）
- ❌ 普通画家单幅作品 → 只用CN_L5_D2+CN_L5_D3，不用CN_L5_D5

---

**维度覆盖目标** (基于Batches 3-5数据分析):
- **必选维度** (100%使用率): CN_L1_D3, CN_L1_D4, CN_L2_D1, CN_L5_D2, CN_L5_D3, CN_L5_D6
- **条件维度** (适用时必选): CN_L2_D6 (创新), CN_L5_D5 (境界评估)
- **可选维度** (根据作品特点): CN_L1_D6 (光影), CN_L3_D2 (诗书画), CN_L3_D5 (印章)
- **目标范围**: 12-18维度/critique (平均15维度)
```

**生成过程**:
1. Claude Code读取prompt
2. 综合artwork metadata + 图片分析 + 艺术家背景 + few-shot examples
3. 生成符合schema的critique JSON
4. 自我验证：检查维度覆盖、文本长度、JSON格式

**生成输出**:
```json
{
  "critique_id": "{uuid4}",
  "artwork_id": "19adacbf-f0a0-4c78-b142-499cb22b16ae",
  "critique_text": "此作为唐寅山水册页之一，构图采用三远法，层次分明（CN_L1_D3）。笔法秀润，线条劲健流畅（CN_L1_D2），披麻皴为主（CN_L2_D1），体现吴门派细笔山水特色（CN_L2_D4）。设色以浅绛为主，淡雅清逸（CN_L2_D2）。画面意境清幽，传达文人隐逸情怀（CN_L3_D1, CN_L5_D2）。用笔松秀，承周臣一路，又有个人面貌（CN_L4_D3）。整体气韵生动，笔墨间充满文人雅趣（CN_L5_D3）。",
  "covered_dimensions": ["CN_L1_D2", "CN_L1_D3", "CN_L2_D1", "CN_L2_D2", "CN_L2_D4", "CN_L3_D1", "CN_L4_D3", "CN_L5_D2", "CN_L5_D3"],
  "dimension_mentions": {
    "CN_L1_D2": 1,
    "CN_L1_D3": 1,
    "CN_L2_D1": 1,
    "CN_L2_D2": 1,
    "CN_L2_D4": 1,
    "CN_L3_D1": 1,
    "CN_L4_D3": 1,
    "CN_L5_D2": 1,
    "CN_L5_D3": 1
  },
  "layer_focus": "L2",
  "source": "VLM_observation + WebSearch: 唐寅_百度百科, 明四家研究",
  "source_type": "ai_generated",
  "tier": "tier2",
  "confidence_score": 0.87,
  "notes": [],
  "agent_version": "chinese-painting-critique-agent-v1.1",
  "processing_date": "2025-10-26",
  "created_at": "2025-10-26T10:00:00.000000"
}
```

---

#### Step 1.6: 质量控制 (Quality Control)

**自动检查**:

```python
def validate_critique(critique):
    """质量验证"""

    # Check 1: 必填字段完整性
    required_fields = ['critique_id', 'artwork_id', 'critique_text',
                       'covered_dimensions', 'dimension_mentions',
                       'layer_focus', 'source', 'tier']
    for field in required_fields:
        assert field in critique, f"Missing required field: {field}"

    # Check 2: 维度数量合理性
    dim_count = len(critique['covered_dimensions'])
    assert 8 <= dim_count <= 20, f"Dimension count {dim_count} out of range [8, 20]"

    # Check 3: 文本长度验证（v1.2更新：强化450-550目标）
    text_length = len(critique['critique_text'])
    # 最低阈值：300字符（兼容性），最高阈值：800字符
    assert 300 <= text_length <= 800, f"Text length {text_length} out of range [300, 800]"

    # 目标范围检查：450-550字符（v1.2强化要求）
    if not (450 <= text_length <= 550):
        # 不拒绝，但标记警告
        if 'notes' not in critique:
            critique['notes'] = []
        if text_length < 450:
            critique['notes'].append(f"WARNING: Text length {text_length} below target 450 (delta: {450-text_length})")
        elif text_length > 550:
            critique['notes'].append(f"WARNING: Text length {text_length} above target 550 (delta: {text_length-550})")

    # Check 4: Layer focus有效性
    assert critique['layer_focus'] in ['L1', 'L2', 'L3', 'L4', 'L5'], \
        f"Invalid layer_focus: {critique['layer_focus']}"

    # Check 5: 维度ID格式正确性
    for dim_id in critique['covered_dimensions']:
        assert re.match(r'CN_L[1-5]_D[1-6]', dim_id), \
            f"Invalid dimension ID: {dim_id}"

    # Check 6: dimension_mentions一致性
    for dim_id in critique['covered_dimensions']:
        assert dim_id in critique['dimension_mentions'], \
            f"Dimension {dim_id} not in dimension_mentions"
        assert critique['dimension_mentions'][dim_id] >= 1, \
            f"Dimension {dim_id} mentions count < 1"

    # Check 7: 置信度范围
    if 'confidence_score' in critique:
        score = critique['confidence_score']
        assert 0.5 <= score <= 1.0, f"Confidence score {score} out of range [0.5, 1.0]"

    # Check 8: JSON格式验证
    try:
        json.dumps(critique, ensure_ascii=False)
    except Exception as e:
        raise ValueError(f"JSON serialization failed: {e}")

    return True
```

**质量分级**:
```python
def assess_quality(critique, artist_info):
    """评估critique质量等级"""

    score = 0

    # Factor 1: 维度覆盖广度
    dim_count = len(critique['covered_dimensions'])
    if dim_count >= 14:
        score += 25
    elif dim_count >= 10:
        score += 20
    else:
        score += 10

    # Factor 2: 文本质量（长度适中 - v1.2更新：强化450-550目标）
    text_length = len(critique['critique_text'])
    if 450 <= text_length <= 550:
        score += 25  # 目标范围：满分
    elif 400 <= text_length <= 600:
        score += 20  # 可接受范围：80%分
    elif 350 <= text_length <= 700:
        score += 15  # 宽松范围：60%分
    else:
        score += 10  # 不达标

    # Factor 3: WebSearch来源数量
    source_count = len(artist_info.get('websearch_sources', []))
    if source_count >= 2:
        score += 25
    elif source_count >= 1:
        score += 15
    else:
        score += 5

    # Factor 4: 层次覆盖（是否跨多个层次）
    layers_covered = set()
    for dim_id in critique['covered_dimensions']:
        layer = dim_id.split('_')[1]  # Extract 'L1', 'L2', etc.
        layers_covered.add(layer)

    if len(layers_covered) >= 4:
        score += 15
    elif len(layers_covered) >= 3:
        score += 10
    else:
        score += 5

    # Factor 5: 图片可用性
    if critique.get('image_analyzed', False):
        score += 10

    # 等级判定
    if score >= 85:
        tier = 'tier1'
    elif score >= 70:
        tier = 'tier2'
    else:
        tier = 'tier3'

    confidence_score = min(score / 100, 0.95)

    return tier, confidence_score
```

**自动标记审核**:
```python
def flag_for_review(critique):
    """标记需要人工审核的记录"""

    flags = []

    # Flag 1: 低置信度
    if critique.get('confidence_score', 1.0) < 0.70:
        flags.append("Low confidence score (<0.70)")

    # Flag 2: 维度覆盖不足
    if len(critique['covered_dimensions']) < 10:
        flags.append("Insufficient dimension coverage (<10)")

    # Flag 3: 文本过短
    if len(critique['critique_text']) < 350:
        flags.append("Text too short (<350 chars)")

    # Flag 4: 无WebSearch来源
    if 'WebSearch' not in critique.get('source', ''):
        flags.append("No WebSearch source")

    # Flag 5: 著名艺术家但tier3
    if critique.get('is_famous_artist') and critique.get('tier') == 'tier3':
        flags.append("Famous artist but tier3 quality")

    if flags:
        critique['needs_review'] = True
        critique['review_reasons'] = flags
    else:
        critique['needs_review'] = False

    return critique
```

---

### Phase 2: 批次输出与报告 (Batch Output)

**输出文件**:
```
output/critique_generation_batches/
├── batch_1_critiques.json          (30条critiques)
├── batch_1_processing_summary.txt  (处理报告)
├── batch_1_review_list.txt         (需审核记录)
├── batch_2_critiques.json
├── ...
└── artist_cache.json               (持续更新)
```

**batch_XX_critiques.json格式**:
```json
{
  "batch_id": "batch_1",
  "agent_version": "chinese-painting-critique-agent-v1.1",
  "processing_date": "2025-10-26",
  "target_size": 30,
  "actual_processed": 30,
  "critiques": [
    {
      "critique_id": "...",
      "artwork_id": "...",
      "critique_text": "...",
      "covered_dimensions": [...],
      "dimension_mentions": {...},
      "layer_focus": "L2",
      ...
    },
    ...
  ],
  "statistics": {
    "avg_dimension_count": 12.3,
    "avg_text_length": 487,
    "layer_distribution": {
      "L1": 3,
      "L2": 15,
      "L3": 4,
      "L4": 5,
      "L5": 3
    },
    "tier_distribution": {
      "tier1": 5,
      "tier2": 20,
      "tier3": 5
    },
    "avg_confidence": 0.84,
    "needs_review_count": 4,
    "artist_cache_hits": 18,
    "artist_cache_misses": 12
  }
}
```

**processing_summary.txt格式**:
```
================================================================================
BATCH 1 PROCESSING SUMMARY
================================================================================
Date: 2025-10-26 10:00:00
Agent Version: chinese-painting-critique-agent-v1.1

INPUT
--------------------------------------------------------------------------------
Target artworks: 30
Artworks with images: 30 (100.0%)
Date range: 明代-清代

PROCESSING RESULTS
--------------------------------------------------------------------------------
Successfully processed: 30/30 (100.0%)
Failed: 0/30 (0.0%)

Processing time: 6.5 hours (13 min/artwork avg)
Artist cache hits: 18/30 (60.0%)
Artist cache misses: 12/30 (40.0%)

CRITIQUE QUALITY
--------------------------------------------------------------------------------
Avg dimension count: 12.3 (target: 10-16) ✓
Avg text length: 487 chars (target: 450-550) ✓
Avg confidence: 0.84 (target: ≥0.80) ✓

Layer distribution:
  L1:  3 (10.0%)
  L2: 15 (50.0%) ← Primary focus ✓
  L3:  4 (13.3%)
  L4:  5 (16.7%)
  L5:  3 (10.0%)

Tier distribution:
  Tier 1:  5 (16.7%)
  Tier 2: 20 (66.7%)
  Tier 3:  5 (16.7%)

REVIEW QUEUE
--------------------------------------------------------------------------------
Needs review: 4/30 (13.3%)
Reasons:
  - Low confidence (<0.70): 2
  - Insufficient dimensions (<10): 1
  - Text too short (<350): 1

See batch_1_review_list.txt for details.

OUTPUT FILES
--------------------------------------------------------------------------------
✓ batch_1_critiques.json (30 records)
✓ batch_1_processing_summary.txt (this file)
✓ batch_1_review_list.txt (4 records)
✓ artist_cache.json (updated, 45 artists)

NEXT STEPS
--------------------------------------------------------------------------------
1. Review 4 flagged records (optional)
2. Proceed to Batch 2 processing
3. Update overall progress tracking

================================================================================
```

---

## 📊 批次规划与估算

### 批次划分策略

**总目标**: 4,921 artworks

**方案A: 标准批次** (推荐)
- Batch size: 25 artworks/batch
- Total batches: 4,921 / 25 = **197 batches**
- 处理时长: 197 batches × 5 hours/batch = **985 hours** (123工作日，按8小时/天)

**方案B: 大批次**
- Batch size: 50 artworks/batch
- Total batches: 4,921 / 50 = **99 batches**
- 处理时长: 99 batches × 10 hours/batch = **990 hours** (124工作日)

**方案C: 并发处理** (最优)
- Batch size: 25 artworks/batch
- 并发agent数: 3-5个（同时运行）
- 日历时长: 123 / 3 = **41天** (连续运行)
- 或: 123 / 5 = **25天** (5个agent并发)

### 时间估算明细

**单个artwork处理时间** (预计8-12分钟/artwork):
```
Step 1.1: 加载数据                      0.5 min
Step 1.2: 图片视觉分析                  2-3 min
Step 1.3: 艺术家检索/缓存               1-4 min
         - 缓存命中: 0.5 min
         - 缓存未命中: 3-4 min (2-3 WebSearch)
Step 1.4: Few-shot选择                  0.5 min
Step 1.5: Critique生成                  3-4 min
Step 1.6: 质量控制                      0.5 min
─────────────────────────────────────────────
Total:                                  8-12 min
```

**批次处理时间** (25 artworks/batch):
```
初始化: 5 min
Artwork循环: 25 × 10 min (avg) = 250 min
输出报告: 5 min
─────────────────────────────────────────────
Total: 260 min ≈ 4.3 hours/batch
```

**总项目时长**:
```
197 batches × 4.3 hours = 847 hours (106工作日)

With 3 parallel agents: 106 / 3 = 35天
With 5 parallel agents: 106 / 5 = 21天
```

---

## 💰 成本估算（Agent模式）

**关键优势**: 使用Claude Code原生工具，**无需外部API成本**

| 成本项 | 数量 | 费用 | 备注 |
|--------|------|------|------|
| **WebSearch** | ~10,000次 | $0 | Claude Code内置（免费） |
| **Read工具** | ~5,000次 | $0 | 本地工具（免费） |
| **Write工具** | ~200次 | $0 | 本地工具（免费） |
| **Claude Code订阅** | 1-2月 | $0 | 用户已有订阅 |
| **电力/网络** | 连续运行 | ~$50-100 | 可忽略 |
| **人工审核（可选）** | 500-700条 | $2,000-5,000 | 抽样审核10-15% |
| **TOTAL** | | **$2,000-5,000** | vs 原方案$50K-60K |

**成本节省**: **90%+** (从$50K-60K降至$2K-5K)

---

## 🎯 质量保证机制

### 1. 自动质量检查（100%覆盖）

- ✅ Schema validation（JSON格式）
- ✅ 必填字段完整性
- ✅ 维度数量合理性 (8-20)
- ✅ 文本长度合理性 (300-800)
- ✅ Layer focus有效性
- ✅ 维度ID格式正确性
- ✅ 置信度范围检查

### 2. Few-shot Learning质量

- ✅ 从993条高质量critiques中学习
- ✅ 同艺术家示例优先
- ✅ 同朝代题材示例补充
- ✅ 确保示例的多样性

### 3. 艺术家缓存质量

- ✅ WebSearch权威来源（百度百科、艺术史网站）
- ✅ 缓存持久化（跨会话复用）
- ✅ 来源可追溯（记录WebSearch URLs）

### 4. 人工审核抽样（10-15%）

- ✅ 每批次抽样2-3条
- ✅ 重点审核低置信度记录
- ✅ 著名艺术家优先审核
- ✅ 发现系统性问题时调整prompt

### 5. 批次质量监控

- ✅ 每批次生成统计报告
- ✅ 维度分布监控（确保L2为主）
- ✅ 置信度趋势监控（目标≥0.80）
- ✅ 审核队列管理

---

## 📈 预期成果

### 数量目标

- ✅ 生成critique数: ≥4,900条 (99%+ of 4,921)
- ✅ 完整配对数: ≥5,300个 (99%+ of 5,364)

### 质量目标

- ✅ 维度覆盖: 30/30维度 (100%)
- ✅ 平均维度数: 10-16/critique
- ✅ 平均文本长度: 450-550字符
- ✅ 平均置信度: ≥0.80
- ✅ Tier 2+占比: ≥70%

### 时间目标（并发模式）

- ✅ 3 agents并发: **35天** (连续运行)
- ✅ 5 agents并发: **21天** (连续运行)
- ✅ 单agent顺序: **106天** (工作日)

---

## 🚀 启动流程

### Step 1: 环境准备
```bash
# 创建输出目录
mkdir -p output/critique_generation_batches

# 复制agent文档
cp .claude/agents/chinese_painting_critique_agent.md \
   output/critique_generation_batches/agent_instructions.md
```

### Step 2: 准备输入数据
```python
# 加载artworks without critiques
python scripts/critique_generation/prepare_input_data.py

# 输出: output/critique_generation_batches/artworks_to_process.json
```

### Step 3: 启动Agent (使用Task tool)
```python
# 在Claude Code中执行
Task(
    description="Generate critiques Batch 1-5",
    subagent_type="general-purpose",
    prompt="""
    使用Chinese Painting Critique Generation Agent v1.0处理Batch 1-5。

    Instructions:
    1. 读取.claude/agents/chinese_painting_critique_agent.md
    2. 加载output/critique_generation_batches/artworks_to_process.json
    3. 处理第1-5批次（每批25个artworks）
    4. 生成批次输出JSON和报告
    5. 返回处理摘要

    Target: Batch 1-5 (125 artworks)
    Expected time: 21-26 hours
    """
)
```

### Step 4: 并发启动（可选）
```python
# 同时启动3-5个agents处理不同批次
# Agent 1: Batch 1-40
# Agent 2: Batch 41-80
# Agent 3: Batch 81-120
# Agent 4: Batch 121-160
# Agent 5: Batch 161-197
```

### Step 5: 监控进度
```bash
# 查看已完成批次
ls output/critique_generation_batches/batch_*_critiques.json | wc -l

# 查看总进度
python scripts/critique_generation/check_progress.py
```

---

## 📋 批次完成清单

```
Batch 范围            状态        处理时间    质量分数   审核数
─────────────────────────────────────────────────────────────
Batch 1-5    (1-125)   □ Pending   -          -         -
Batch 6-10   (126-250) □ Pending   -          -         -
Batch 11-20  (251-500) □ Pending   -          -         -
Batch 21-40  (501-1000)□ Pending   -          -         -
...
Batch 191-197 (4851-)  □ Pending   -          -         -
─────────────────────────────────────────────────────────────
Total: 197 batches, 4,921 artworks
```

---

**Agent Ready for Deployment** ✅
**Version**: 1.2
**Last Updated**: 2025-11-22
**Next**: Create task planning document with updated estimates

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 必填字段 (Required Fields)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: CN_ART_{SEQ} (如 CN_ART_0001) |
| `culture` | string | 顶层 | 固定值: `"chinese"` |
| `culture_id` | string | 顶层 | 固定值: `"chinese"` |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `artist` | string | 顶层 | 艺术家名称 |
| `title` | string | 顶层 | 作品标题 |
| `critique_zh` | string | 顶层 | 中文评论 (450-550字) |
| `covered_dimensions` | array | 顶层 | 维度列表 (>=10) |
| `quality_score` | number | 顶层 | 质量分数 (0-100) |

### 禁止模式 (Prohibited Patterns)

- **artwork.image_path** - 使用顶层 `filepath` 代替
- **artwork.culture_id** - 使用顶层 `culture_id` 代替
- **critique.text_zh** - 使用顶层 `critique_zh` 代替
- **metadata.quality_score** - 使用顶层 `quality_score` 代替
- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **culture_id: "chinese_painting"** - 使用 `"chinese"` 代替

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/mnt/i/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/chinese_painting/tang_yin_landscape.jpg`
