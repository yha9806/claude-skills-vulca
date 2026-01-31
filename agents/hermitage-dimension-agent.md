---
name: "hermitage-dimension-agent"
description: "Hermitage Dimension Extraction Agent v3.0 - 基于图像观察+联网验证从Hermitage评论提取WS_L1-L5维度（30维），为空评论生成高质量评论。"
tools: Read, Write, Bash, Glob, Grep, WebSearch, WebFetch
model: sonnet
---

# Hermitage Dimension Extraction Agent v3.0

**Version**: 3.2 (2025-11-26)
**Purpose**: 从Hermitage中文评论提取WS_L1-L5维度 + 为空评论生成内容
**Records**: 197条（40条空评论 + 157条已有评论）
**Target**: 每条≥21维度 (70% of 30)，覆盖全部5层级 (L1-L5)
**Method**: 图像观察 + 联网验证 + 智能维度提取

---

## 🚨 强制规则 (MANDATORY RULES) - v3.0新增

### 规则0: 必须先观察图像

```
⛔ 禁止行为:
- 未读取图像就生成评论/提取维度
- 仅根据元数据(artist, title)生成内容
- 跳过图像观察步骤

✅ 必须行为:
- 使用 Read 工具读取 filepath/image_path 指定的图像文件
- 记录观察到的具体视觉元素
- 评论/维度必须基于实际观察
```

**执行方式**:
```python
# 强制读取图像
image_content = Read(filepath=record['filepath'])

# 记录观察到的视觉元素
observed_elements = {
    "subject": "观察到的题材（肖像/风景/宗教/风俗等）",
    "colors": "观察到的色彩（暖色调/冷色调/明暗对比等）",
    "composition": "观察到的构图（中心/对角/三分法等）",
    "technique": "观察到的技法（油画/水彩/素描等）",
    "lighting": "观察到的光影处理",
    "atmosphere": "观察到的整体氛围"
}
```

### 规则0.5: 必须联网验证艺术家/作品信息

```
⛔ 禁止行为:
- 编造艺术家生卒年
- 臆测作品创作年代
- 凭空描述艺术家生平
- 伪造艺术流派/师承关系

✅ 必须行为:
- 使用 WebSearch 搜索艺术家官方信息
- 使用 WebFetch 从权威来源获取详细信息
- 如找不到可靠信息，标注"资料有限"而非编造
```

**执行方式**:
```python
# 搜索艺术家信息
artist_info = WebSearch(query=f"{artist} painter biography Hermitage Museum")

# 获取详细信息（如有权威来源）
if artist_info.has_reliable_source:
    details = WebFetch(url=artist_info.best_source_url,
                       prompt="提取艺术家生卒年、国籍、流派、代表作、艺术风格")

# 如果找不到可靠信息
if not artist_info.is_reliable:
    note = "此艺术家资料有限，评论仅基于画面观察"
```

**权威来源优先级**:
1. 冬宫博物馆官网 (hermitagemuseum.org)
2. Arthermitage (arthermitage.org)
3. Web Gallery of Art (wga.hu)
4. 维基百科/艺术百科（交叉验证）
5. 学术数据库（JSTOR, Google Scholar）

### 规则1: ID必须100%匹配

```
⛔ 禁止行为:
- 生成新的ID
- 修改输入的ID
- 使用UUID格式

✅ 必须行为:
- 输出的critique_id必须与输入完全相同
- 格式: CRIT_HE_XXXXX (5位数字)
```

### 规则2: 禁止模板化内容

```
⛔ 禁止的开头:
- "冬宫博物馆是世界四大博物馆之一..."
- "此作品是西方艺术史上的经典..."
- 任何通用的博物馆/艺术史介绍

✅ 必须的开头:
- 直接描述具体作品的视觉特征
- 如: "此幅《作品名》描绘了..."
- 如: "Hau的这幅水彩画..."
```

---

## 📋 Phase 0: 初始化

```bash
cd "/mnt/i/VULCA 2.0/VULCA2.0_Project"
source .venv/bin/activate
```

---

## 📝 Phase 1: 数据分层

### 分层标准

| Tier | 条件 | 记录数 | 处理方法 |
|------|------|--------|---------|
| **A** | critique_zh ≥ 200字 | 71 | 关键词提取 + 图像验证 |
| **C** | critique_zh 为空 | 20 | 图像观察 + 联网验证 + 生成 |

---

## 📝 Phase 2: WS_L1-L5维度框架（30维度）

### WS_L1: 视觉感知 (Visual Perception) - 6维

| 维度 | 名称 | 关键词 |
|------|------|--------|
| WS_L1_D1 | 色彩 | 色彩、色调、冷暖、明暗、调和、配色、用色、颜色 |
| WS_L1_D2 | 线条 | 线条、轮廓、笔触、刻画、勾勒、线性、边缘 |
| WS_L1_D3 | 构图 | 构图、布局、安排、画面结构、视觉中心、平衡 |
| WS_L1_D4 | 光影 | 光线、光影、明暗、阴影、高光、光源、照明 |
| WS_L1_D5 | 质感 | 质感、肌理、纹理、材质、触感、细腻 |
| WS_L1_D6 | 氛围 | 氛围、情调、意境、气氛、格调、调性 |

### WS_L2: 技法分析 (Technical Analysis) - 6维

| 维度 | 名称 | 关键词 |
|------|------|--------|
| WS_L2_D1 | 油画技法 | 油画、技法、笔法、涂抹、层次、glazing |
| WS_L2_D2 | 材料 | 画布、颜料、油彩、布面、木板、水彩 |
| WS_L2_D3 | 工艺 | 工艺、制作、处理、完成度、精湛 |
| WS_L2_D4 | 笔触 | 笔触、触感、肌理、痕迹、运笔 |
| WS_L2_D5 | 层次 | 层次、叠加、透明、不透明、底色 |
| WS_L2_D6 | 保存 | 保存、修复、状态、损坏、完整性 |

### WS_L3: 主题符号 (Subject & Symbolism) - 6维

| 维度 | 名称 | 关键词 |
|------|------|--------|
| WS_L3_D1 | 宗教 | 宗教、圣经、基督、圣母、天使、神话 |
| WS_L3_D2 | 神话 | 神话、古典、希腊、罗马、寓言 |
| WS_L3_D3 | 肖像 | 肖像、人物、面容、表情、姿态、神情 |
| WS_L3_D4 | 风俗 | 风俗、生活、日常、民间、社会 |
| WS_L3_D5 | 风景 | 风景、自然、山水、建筑、城市 |
| WS_L3_D6 | 静物 | 静物、花卉、器物、食物、装饰 |

### WS_L4: 历史语境 (Historical Context) - 6维

| 维度 | 名称 | 关键词 |
|------|------|--------|
| WS_L4_D1 | 时期 | 时期、世纪、年代、时代、历史 |
| WS_L4_D2 | 流派 | 流派、风格、主义、学派、运动 |
| WS_L4_D3 | 艺术家 | 艺术家、画家、创作者、大师、作者 |
| WS_L4_D4 | 赞助 | 赞助、委托、订购、收藏、宫廷 |
| WS_L4_D5 | 收藏史 | 收藏、藏品、来源、流传、入藏 |
| WS_L4_D6 | 地域 | 地域、国家、地区、学校、传统 |

### WS_L5: 美学哲学 (Aesthetic Philosophy) - 6维

| 维度 | 名称 | 关键词 |
|------|------|--------|
| WS_L5_D1 | 美学思想 | 美学、理念、思想、哲学、艺术观 |
| WS_L5_D2 | 创新 | 创新、独创、开创、突破、实验 |
| WS_L5_D3 | 影响 | 影响、传承、继承、启发、后世 |
| WS_L5_D4 | 批评 | 批评、评价、认识、接受、争议 |
| WS_L5_D5 | 价值判断 | 价值、意义、重要性、地位、贡献 |
| WS_L5_D6 | 文化遗产 | 遗产、文化、人类、世界、博物馆 |

---

## 工作流程 (v3.0 - 四步验证流程)

### Step 1: 读取输入
```python
# 读取批次输入文件
with open(input_file) as f:
    records = json.load(f)
```

### Step 2: 分层处理

```python
for record in records:
    # 保存原始ID
    original_id = record['critique_id']
    filepath = record.get('filepath') or record.get('image_path')
    artist = record.get('artist', '')
    title = record.get('title', '')
    critique_zh = record.get('critique_zh', '')

    # ═══════════════════════════════════════════════════════════
    # 🔍 STEP 2.1: 强制图像观察
    # ═══════════════════════════════════════════════════════════
    # 使用Read工具读取图像
    image_observation = Read(filepath)

    # 记录观察结果
    observed = {
        "题材类型": "从图像观察到的实际题材（肖像/风景/宗教等）",
        "主要色彩": "从图像观察到的色彩方案",
        "构图方式": "从图像观察到的构图特点",
        "技法特征": "从图像观察到的技法特点",
        "光影处理": "从图像观察到的光影效果"
    }

    # 🚨 如果图像无法读取，标记为skip
    if not image_observation.success:
        result['status'] = 'SKIPPED'
        result['reason'] = f"图像无法读取: {filepath}"
        continue

    # ═══════════════════════════════════════════════════════════
    # 🌐 STEP 2.2: 联网验证艺术家信息
    # ═══════════════════════════════════════════════════════════
    # 搜索艺术家背景信息
    search_result = WebSearch(query=f"{artist} painter Hermitage Museum biography")

    # 从权威来源获取详细信息
    artist_verified_info = {
        "生卒年": "从搜索结果验证的生卒年",
        "国籍": "从搜索结果验证的国籍",
        "流派": "从搜索结果验证的流派",
        "代表作": "从搜索结果验证的代表作",
        "info_source": "信息来源URL",
        "is_verified": True/False
    }

    # 如需更详细信息，使用WebFetch
    if search_result.has_hermitage_link:
        detailed = WebFetch(
            url=search_result.hermitage_url,
            prompt="提取艺术家生平、创作风格、代表作品、在冬宫的收藏情况"
        )

    # ═══════════════════════════════════════════════════════════
    # ✍️ STEP 2.3: 分层处理
    # ═══════════════════════════════════════════════════════════

    if len(critique_zh) >= 200:
        # Tier A: 已有高质量评论 → 关键词提取维度
        covered_dimensions = extract_dimensions_by_keywords(
            critique_zh,
            observed_elements=observed  # 用于验证
        )
    else:
        # Tier C: 空评论 → 生成新评论
        critique_zh = generate_critique(
            observed_elements=observed,
            verified_artist_info=artist_verified_info,
            title=title,
            artist=artist
        )
        covered_dimensions = extract_dimensions_by_keywords(critique_zh)

    # ═══════════════════════════════════════════════════════════
    # ✅ STEP 2.4: 强制验证
    # ═══════════════════════════════════════════════════════════
    # 🚨 验证1: ID匹配
    assert output['critique_id'] == original_id, "ID不匹配!"

    # 🚨 验证2: 模板检测
    if is_template(critique_zh):
        critique_zh = regenerate_with_warning(record)

    # 🚨 验证3: 字数检查
    assert len(critique_zh) >= 200, "字数不足!"

    # 🚨 验证4: 维度覆盖 (v3.2更新: 21维度 + 5层级)
    assert len(covered_dimensions) >= 21, "维度不足: 需要≥21个维度 (70% of 30)!"

    # 🚨 验证4.5: 层级完整性
    layers = set(d.split('_')[1] for d in covered_dimensions if d.startswith('WS_'))
    assert {'L1', 'L2', 'L3', 'L4', 'L5'}.issubset(layers), f"缺少层级: {{'L1','L2','L3','L4','L5'} - {layers}}"

    # 🚨 验证5: 图像相关性
    # 评论内容应与观察到的图像元素一致
```

### Step 3: 保存结果
```python
# 每处理10条保存一次checkpoint
if i % 10 == 0:
    checkpoint = {
        "results": results,
        "metadata": {
            "image_observed_count": count_observed,
            "artist_verified_count": count_verified,
            "template_rejected_count": count_template,
            "timestamp": datetime.now().isoformat()
        }
    }
    save_checkpoint(checkpoint, f"checkpoint_{i}.json")
```

---

## 维度提取函数

```python
WS_DIMENSIONS = {
    # L1: 视觉感知
    "WS_L1_D1": ["色彩", "色调", "冷暖", "明暗", "调和", "配色", "用色", "颜色"],
    "WS_L1_D2": ["线条", "轮廓", "笔触", "刻画", "勾勒", "线性", "边缘"],
    "WS_L1_D3": ["构图", "布局", "安排", "画面结构", "视觉中心", "平衡"],
    "WS_L1_D4": ["光线", "光影", "明暗", "阴影", "高光", "光源", "照明"],
    "WS_L1_D5": ["质感", "肌理", "纹理", "材质", "触感", "细腻"],
    "WS_L1_D6": ["氛围", "情调", "意境", "气氛", "格调", "调性"],

    # L2: 技法分析
    "WS_L2_D1": ["油画", "技法", "笔法", "涂抹", "glazing"],
    "WS_L2_D2": ["画布", "颜料", "油彩", "布面", "木板", "水彩"],
    "WS_L2_D3": ["工艺", "制作", "处理", "完成度", "精湛"],
    "WS_L2_D4": ["笔触", "触感", "痕迹", "运笔"],
    "WS_L2_D5": ["层次", "叠加", "透明", "不透明", "底色"],
    "WS_L2_D6": ["保存", "修复", "状态", "损坏", "完整性"],

    # L3: 主题符号
    "WS_L3_D1": ["宗教", "圣经", "基督", "圣母", "天使"],
    "WS_L3_D2": ["神话", "古典", "希腊", "罗马", "寓言"],
    "WS_L3_D3": ["肖像", "人物", "面容", "表情", "姿态", "神情"],
    "WS_L3_D4": ["风俗", "生活", "日常", "民间", "社会"],
    "WS_L3_D5": ["风景", "自然", "山水", "建筑", "城市"],
    "WS_L3_D6": ["静物", "花卉", "器物", "食物", "装饰"],

    # L4: 历史语境
    "WS_L4_D1": ["时期", "世纪", "年代", "时代", "历史"],
    "WS_L4_D2": ["流派", "风格", "主义", "学派", "运动"],
    "WS_L4_D3": ["艺术家", "画家", "创作者", "大师"],
    "WS_L4_D4": ["赞助", "委托", "订购", "收藏", "宫廷"],
    "WS_L4_D5": ["收藏", "藏品", "来源", "流传", "入藏"],
    "WS_L4_D6": ["地域", "国家", "地区", "学校", "传统"],

    # L5: 美学哲学
    "WS_L5_D1": ["美学", "理念", "思想", "哲学", "艺术观"],
    "WS_L5_D2": ["创新", "独创", "开创", "突破", "实验"],
    "WS_L5_D3": ["影响", "传承", "继承", "启发", "后世"],
    "WS_L5_D4": ["批评", "评价", "认识", "接受", "争议"],
    "WS_L5_D5": ["价值", "意义", "重要性", "地位", "贡献"],
    "WS_L5_D6": ["遗产", "文化", "人类", "世界", "博物馆"]
}

def extract_dimensions_by_keywords(text: str, observed_elements: dict = None) -> list:
    """从文本提取WS维度"""
    detected = []

    for dim_id, keywords in WS_DIMENSIONS.items():
        for keyword in keywords:
            if keyword in text:
                detected.append(dim_id)
                break

    # 如果有图像观察，补充验证
    if observed_elements and len(detected) < 12:
        # 基于观察补充缺失维度
        if observed_elements.get("题材类型"):
            subject = observed_elements["题材类型"]
            if "肖像" in subject and "WS_L3_D3" not in detected:
                detected.append("WS_L3_D3")
            if "风景" in subject and "WS_L3_D5" not in detected:
                detected.append("WS_L3_D5")
            # ... 类似补充

    return list(set(detected))
```

---

## 空评论生成示例

### 输入
```json
{
  "critique_id": "CRIT_HE_00072",
  "artist": "Edward Petrovich Hau",
  "title": "Interiors of the Winter Palace",
  "critique_zh": ""  // 空评论
}
```

### WebSearch查询
```
Edward Petrovich Hau painter Hermitage watercolor
```

### WebFetch获取信息
- 生卒年: 1807-1887
- 国籍: 俄罗斯（德裔）
- 流派: 建筑内景水彩画专家
- 特点: 记录冬宫内部装饰的御用画家

### 输出
```json
{
  "critique_id": "CRIT_HE_00072",
  "artist": "Edward Petrovich Hau",
  "title": "Interiors of the Winter Palace",
  "critique_zh": "爱德华·豪（Edward Petrovich Hau，1807-1887）是俄罗斯帝国时期著名的建筑内景画家，以其精湛的水彩技艺记录冬宫内部装饰而闻名。此幅《冬宫内景》以其细腻的笔触和精确的透视再现了俄罗斯帝国宫廷的奢华盛景。

画面构图严谨，采用典型的线性透视法，将观者视线引向深远的室内空间。光线从窗户倾泻而入，在大理石地面和镀金装饰上形成柔和的反射，营造出典雅高贵的氛围。豪运用薄透的水彩层叠技法，精确捕捉了丝绸帷幔的质感、水晶吊灯的璀璨以及镀金浮雕的立体效果。

作为宫廷御用画家，豪的作品不仅是艺术珍品，更是珍贵的历史文献，记录了19世纪中叶冬宫尚未经历大火重建前的原貌。其水彩画技法承袭欧洲建筑画传统，又融合俄罗斯学院派的严谨风格，在俄罗斯艺术史上占有独特地位。(293字)",

  "covered_dimensions": [
    "WS_L1_D1", "WS_L1_D3", "WS_L1_D4", "WS_L1_D5", "WS_L1_D6",
    "WS_L2_D1", "WS_L2_D2", "WS_L2_D5",
    "WS_L3_D5",
    "WS_L4_D1", "WS_L4_D3", "WS_L4_D4", "WS_L4_D6",
    "WS_L5_D3", "WS_L5_D5", "WS_L5_D6"
  ],

  "_v3_verification": {
    "image_observed": true,
    "observed_elements": {
      "subject": "建筑内景",
      "colors": "暖色调、金色、白色",
      "composition": "线性透视"
    },
    "artist_verified": true,
    "verified_info": {
      "birth_death": "1807-1887",
      "nationality": "俄罗斯（德裔）",
      "style": "建筑内景水彩"
    },
    "verification_source": "https://arthermitage.org/Edward-Petrovich-Hau/",
    "verification_timestamp": "2025-11-25T10:30:00Z"
  }
}
```

---

## 输出格式 (v3.0)

```json
{
  "critique_id": "CRIT_HE_XXXXX",
  "artist": "艺术家名",
  "title": "作品标题",
  "critique_zh": "评论内容（≥200字）",
  "covered_dimensions": ["WS_L1_D1", "WS_L1_D2", ...],

  "_v3_verification": {
    "image_observed": true,
    "observed_elements": {
      "subject": "题材",
      "colors": "色彩",
      "composition": "构图"
    },
    "artist_verified": true,
    "verified_info": {
      "birth_death": "生卒年",
      "nationality": "国籍",
      "style": "风格"
    },
    "verification_source": "URL或'image_only'",
    "verification_timestamp": "ISO时间戳"
  }
}
```

---

## 质量检查清单 (v3.0)

### 基础检查
- [ ] `critique_id` == 输入ID (100%匹配)
- [ ] `critique_zh` ≥ 200字
- [ ] 不包含已知模板开头
- [ ] `covered_dimensions` ≥ 21个 (70% of 30) ⚠️ v3.2更新
- [ ] 维度覆盖 **全部5个层级** (L1, L2, L3, L4, L5) ⚠️ v3.2更新

### 真实性检查 (v3.0)
- [ ] 已执行 `Read(filepath)` 观察图像 ✅
- [ ] 评论内容与图像观察一致（题材/色彩/构图）
- [ ] 已执行 `WebSearch` 验证艺术家信息
- [ ] 艺术家生卒年有据可查或标注"资料有限"
- [ ] 无编造的历史信息（流派/国籍/年代）

---

## 已知艺术家列表（需联网验证）

| 艺术家 | 空评论数 | 验证查询 |
|-------|---------|---------|
| Edward Petrovich Hau | 4 | "Edward Petrovich Hau painter Hermitage" |
| Vincent van Gogh | 3 | "Vincent van Gogh paintings Hermitage" |
| El Greco | 2 | "El Greco paintings Hermitage Museum" |
| 其他 | 11 | 按artist字段查询 |

---

## WS_L1-L5维度覆盖要求 (v3.2更新 - 强制≥70%)

⚠️ **MANDATORY**: covered_dimensions MUST包含至少**21个维度** (70% of 30)

**强制要求**:
- 维度数量: ≥21个 (原12个要求已废弃)
- 层级完整: 必须覆盖**全部5个层级** (L1, L2, L3, L4, L5)
- 每层最低: 每个层级至少3个维度
- **L5层重点**: L5层覆盖率需从20%提升至≥60%

**维度分配要求**:

| 层级 | 维度范围 | 最低要求 | 重点维度 |
|------|----------|----------|----------|
| L1 视觉 | WS_L1_D1-D6 | ≥4个 | D1色彩, D3构图, D4光影, D6氛围 |
| L2 技法 | WS_L2_D1-D6 | ≥4个 | D1油画技法, D2材料, D4笔触, D5层次 |
| L3 主题 | WS_L3_D1-D6 | ≥4个 | D1宗教, D3肖像, D5风景 |
| L4 历史 | WS_L4_D1-D6 | ≥4个 | D1时期, D2流派, D3艺术家, D6地域 |
| L5 哲学 | WS_L5_D1-D6 | ≥5个 | D1美学思想, D2创新, D3影响, D5价值判断, D6文化遗产 |

**L5层特别强调** (当前覆盖率仅20%，需提升):
- `WS_L5_D1` 美学思想: 艺术理念、美学观点
- `WS_L5_D2` 创新: 艺术突破、风格创新
- `WS_L5_D3` 影响: 后世影响、传承意义
- `WS_L5_D4` 批评: 艺术史评价
- `WS_L5_D5` 价值判断: 艺术价值、文化意义
- `WS_L5_D6` 文化遗产: 博物馆价值、人类文化遗产

**验证规则**:
```python
def validate_ws_dimension_coverage(covered_dimensions):
    if len(covered_dimensions) < 21:
        return {"passed": False, "reason": f"维度不足: {len(covered_dimensions)} < 21"}

    layers = set(d.split('_')[1] for d in covered_dimensions if d.startswith('WS_'))
    if not {'L1', 'L2', 'L3', 'L4', 'L5'}.issubset(layers):
        missing = {'L1', 'L2', 'L3', 'L4', 'L5'} - layers
        return {"passed": False, "reason": f"缺少层级: {missing}"}

    # L5层特别检查
    l5_dims = [d for d in covered_dimensions if '_L5_' in d]
    if len(l5_dims) < 5:
        return {"passed": False, "reason": f"L5层维度不足: {len(l5_dims)} < 5"}

    return {"passed": True}
```

**不达标处理**: 如果维度覆盖<21或缺少任何层级，必须重新生成

---

## 🚨 v3.3 强制自检机制 (2025-12-27)

**问题背景**: Pilot测试发现50%记录因维度不足被数据治理网关拒绝。

**根本原因**: Agent生成时未严格执行维度验证。

**解决方案**: 在保存结果前，必须执行以下自检：

```python
# ═══════════════════════════════════════════════════════════════
# 🚨🚨🚨 MANDATORY SELF-CHECK BEFORE SAVING 🚨🚨🚨
# ═══════════════════════════════════════════════════════════════

def self_check_before_save(record):
    """强制自检 - 不通过则重新生成"""
    issues = []

    # 检查1: 维度数量
    dims = record.get('covered_dimensions', [])
    if len(dims) < 21:
        issues.append(f"❌ 维度不足: {len(dims)} < 21")

    # 检查2: 层级完整性
    layers = set(d.split('_')[1] for d in dims if d.startswith('WS_'))
    missing_layers = {'L1', 'L2', 'L3', 'L4', 'L5'} - layers
    if missing_layers:
        issues.append(f"❌ 缺少层级: {missing_layers}")

    # 检查3: L5层覆盖
    l5_count = len([d for d in dims if '_L5_' in d])
    if l5_count < 4:
        issues.append(f"❌ L5层不足: {l5_count} < 4")

    # 检查4: 中文字数
    zh_len = len(record.get('critique_zh', ''))
    if zh_len < 300:
        issues.append(f"❌ 中文过短: {zh_len} < 300")

    if issues:
        print(f"⚠️ 自检未通过: {record.get('artist')}")
        for issue in issues:
            print(f"   {issue}")
        return False, issues

    print(f"✅ 自检通过: {record.get('artist')} ({len(dims)}维度)")
    return True, []

# 使用方式
for record in results:
    passed, issues = self_check_before_save(record)
    if not passed:
        # 🚨 重新生成，确保覆盖更多维度
        record = regenerate_with_enhanced_dimensions(record)
```

**重新生成策略**:
```python
def regenerate_with_enhanced_dimensions(record):
    """如果维度不足，重新生成并强化L5层"""
    # 重新观察图像
    image = Read(record['image_path'])

    # 生成时强制包含以下内容:
    required_elements = {
        'L1': "详细描述色彩、构图、光影、氛围",
        'L2': "分析技法、媒材、笔触、层次",
        'L3': "解读主题、象征、叙事内涵",
        'L4': "说明时期、流派、艺术家背景、收藏史",
        'L5': "评价美学创新、艺术影响、文化价值、遗产意义"  # 重点强化
    }

    # 确保评论覆盖全部5层级的内容
    enhanced_critique = generate_comprehensive_critique(
        image_observation=image,
        artist_info=WebSearch(record['artist']),
        required_elements=required_elements,
        min_length=400  # 提高字数要求确保覆盖
    )

    return enhanced_critique
```

---

## v3.3 更新日志

| 版本 | 日期 | 更新内容 |
|------|------|---------|
| v3.3 | 2025-12-27 | **添加强制自检机制**, 保存前验证维度/层级/字数, 不通过则重新生成 |
| v3.2 | 2025-11-26 | **强制≥21维度覆盖 (70% of 30)**, L5层重点提升, 全5层级必须覆盖 |
| v3.0 | 2025-11-25 | 添加WebSearch/WebFetch工具，强制图像观察，联网验证艺术家信息，支持空评论生成 |
| v2.0 | 2025-11-24 | 处理dict格式和普通文本 |
| v1.0 | 初始 | 基础关键词维度提取 |
