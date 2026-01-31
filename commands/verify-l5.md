# /verify-l5 - L5准确性视觉验证Skill v2.0

## 概述

对VLM生成的L5（哲学美学）段落进行**三源交叉验证**。通过图像观察、联网检索、专家评论对比三个独立来源验证claims准确性。

**v2.0升级要点**:
- 从"单一知识库判断"升级为"三源交叉验证"
- 学术争议问题标记为`disputed`而非黑白判断
- 所有文化/历史类claims必须联网验证
- 引用来源URL，确保可追溯性

## 触发条件

手动调用或由`l5_skill_verifier.py`批量触发。

## 输入格式

### 单样本验证
```
/verify-l5 pair_id=CRIT_CH_00001
```

### 批量验证（从队列文件）
```
/verify-l5 --queue verification_queue.json --batch-size 10
```

### 直接提供内容
```
/verify-l5 --image /path/to/image.jpg --vlm-l5 "VLM生成的L5文本" --culture chinese
```

## 三源交叉验证架构

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  图像观察   │ +  │ 联网检索    │ +  │ 专家评论    │
│ (视觉事实) │    │ (权威来源) │    │ (LanceDB)  │
└─────────────┘    └─────────────┘    └─────────────┘
        ↓                 ↓                 ↓
              ┌───────────────────────┐
              │   三源交叉验证结果     │
              │  (带置信度和不确定性) │
              └───────────────────────┘
```

## 验证类型（v2.0扩展）

| 类型 | 说明 | 置信度权重 |
|------|------|------------|
| `image_observation` | 图像观察直接验证 | 高 |
| `style_inference` | 基于视觉的风格推断 | 中 |
| `cultural_knowledge` | 文化背景知识推断 | 中 |
| `web_verified` | 联网检索验证（带URL引用）| 高 |
| `expert_aligned` | 与专家评论一致 | 高 |
| `expert_conflict` | 与专家评论冲突 | 需核查 |
| `disputed` | 学术界有争议 | 标注nuance |
| `unverifiable` | 无法验证 | 低 |

## 执行流程

### Step 1: 读取图像（强制）

**必须使用Read工具读取图像**。这是核心验证步骤。

```
Read: {image_path}
```

观察并记录：
- 主题内容（人物/山水/花鸟/抽象）
- 主要色彩
- 构图方式
- 明显的视觉特征
- 技法特征（工笔/写意/油画/版画等）
- 文化风格标识（如：水墨、印章、题跋）

### Step 2: 提取VLM L5中的可验证Claims

从VLM L5段落中识别可验证的事实性陈述，分类为：

| Claim类型 | 示例 | 主验证源 |
|-----------|------|----------|
| **视觉类** | "运用了工笔技法" | 图像观察 |
| **风格类** | "属于文人画传统" | 联网+专家 |
| **历史类** | "宋代院体画风格" | 联网验证 |
| **哲学类** | "体现气韵生动" | 三源综合 |
| **比较类** | "融合东西方美学" | 需多方证据 |

### Step 3: 三源交叉验证

#### 3a: 图像观察（视觉类claims）

对视觉类claims直接通过图像验证：
- 色彩判断
- 构图描述
- 技法识别
- 主题判断

#### 3b: 联网检索（文化/历史类claims）【强制】

**所有涉及风格归属、历史背景、艺术家信息的claims必须联网验证**。

搜索模板：
```
"{作品名} {艺术家} {claim关键词}"
"{艺术家} {风格概念} 学术研究"
"{claim概念} 艺术史定义"
```

使用WebSearch工具：
```
WebSearch: "赵佶 梅花绣眼图 文人画 院体画"
```

**必须记录**：
- 搜索结果摘要
- 来源URL
- 来源标题/权威性

#### 3c: 专家评论对比

从LanceDB获取该作品的专家评论（critique_zh/en），对比一致性：

```python
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')

# 通过pair_id获取专家评论
expert = pairs.search().where(f"pair_id = '{pair_id}'").limit(1).to_list()[0]
expert_critique_zh = expert.get('critique_zh', '')
expert_critique_en = expert.get('critique_en', '')
```

对比检查：
- VLM claim是否与专家评论一致
- 专家是否提到了相关概念
- 是否存在直接冲突

### Step 4: 综合判断

根据三源验证结果综合判断：

| 三源结果 | 判断 | 置信度 |
|----------|------|--------|
| 三源一致 | `is_accurate: true` | 0.9+ |
| 两源一致，一源缺失 | `is_accurate: true` | 0.7-0.85 |
| 两源支持，一源存疑 | `is_accurate: "partial"` | 0.6-0.7 |
| 存在明确冲突 | 标记为`disputed` | 需nuance说明 |
| 两源以上冲突 | `is_accurate: false` | 0.8+ |
| 无法验证 | `is_accurate: "unverifiable"` | - |

**关键原则**：
- 学术界有争议的问题**不简单判定对错**
- 用`nuance_note`说明不同观点
- 用`disputed`标记争议性claims

### Step 5: 计算Accuracy Score（升级版）

| 分数 | 标准 |
|------|------|
| 5 | 三源一致验证通过，claims准确且有充分证据 |
| 4 | 三源基本一致，个别细节有争议可接受（disputed但合理） |
| 3 | 两源支持、一源存疑，或核心准确但存在disputed claims |
| 2 | 两源以上显示冲突，重要claims不准确 |
| 1 | 三源均显示严重错误，主要claims与事实不符 |

**特殊处理**：
- 纯`disputed`类claims不直接扣分，但需nuance标注
- 空泛概念滥用（无具体证据支撑）按不准确处理

### Step 6: 输出结构化结果

```json
{
  "pair_id": "CRIT_CH_00590",
  "accuracy_score": 3,
  "verified_claims": [
    {
      "claim": "此画体现文人画风格",
      "is_accurate": "partial",
      "confidence": 0.7,
      "verification_type": "disputed",
      "verification_sources": {
        "image_observation": {
          "finding": "工笔技法精细，有御笔印章，构图严谨",
          "supports_claim": "partial"
        },
        "web_search": {
          "query": "赵佶 梅花绣眼图 文人画 院体画",
          "finding": "赵佶的画虽是工笔，也算得上文人画，因为有诗书画印结合",
          "source_url": "https://www.example.com/art-history/zhao-ji",
          "source_title": "从院体到文人：宋画好在哪里",
          "supports_claim": true
        },
        "expert_critique": {
          "alignment": "partial",
          "expert_says": "宋代院体花鸟，追求形似与法度",
          "supports_claim": "partial"
        }
      },
      "nuance_note": "学术界对此有不同观点。赵佶处于院体与文人画交汇点，其画作兼具两种特征：技法上是院体工笔，但诗书画印结合的形式符合文人画传统。"
    },
    {
      "claim": "运用了工笔技法",
      "is_accurate": true,
      "confidence": 0.95,
      "verification_type": "image_observation",
      "verification_sources": {
        "image_observation": {
          "finding": "笔触细腻，鸟羽纹理清晰，花瓣勾勒精细",
          "supports_claim": true
        }
      }
    }
  ],
  "image_observation": {
    "subject": "花鸟（梅花与绣眼鸟）",
    "style": "工笔花鸟",
    "dominant_colors": ["墨黑", "淡粉", "纸白"],
    "composition": "折枝构图",
    "cultural_markers": ["御笔印章", "瘦金体题款"],
    "technique": "工笔勾勒、分染设色"
  },
  "expert_critique_summary": {
    "source": "LanceDB matched_pairs",
    "key_points": ["宋代院体花鸟", "追求形似与法度", "皇家收藏"],
    "alignment_with_vlm": "partial"
  },
  "web_sources_used": [
    {
      "url": "https://www.example.com/art-history/zhao-ji",
      "title": "从院体到文人：宋画好在哪里",
      "accessed": "2026-01-24"
    }
  ],
  "uncertainty_declaration": {
    "has_academic_debate": true,
    "disputed_claims": ["此画体现文人画风格"],
    "positions": [
      "观点A: 此为院体画，强调法度形似，皇家画院传统",
      "观点B: 赵佶的画也算文人画，有诗书画印结合的文人趣味"
    ],
    "recommendation": "不宜简单判定对错，应标注nuance说明学术争议"
  },
  "overall_reasoning": "L5段落整体描述了作品的美学特征，技法判断（工笔）准确。风格归属（文人画vs院体）涉及学术争议，VLM的描述有一定道理但需要nuance说明。综合评分3分，反映「两源支持、存在争议但核心方向正确」的情况。",
  "verified_at": "2026-01-24T10:30:00"
}
```

## 批量处理模式

读取`verification_queue.json`后批量处理：

```python
# 批量处理伪代码
queue = load_queue("verification_queue.json")
results = []

for task in queue['tasks']:
    if task['priority'] in ['critical', 'high']:
        # Step 1: 读取图像
        image = read_image(task['image_path'])

        # Step 2: 提取claims
        claims = extract_claims(task['vlm_l5_text'])

        # Step 3: 三源交叉验证
        for claim in claims:
            # 3a: 图像观察
            img_result = observe_image(image, claim)

            # 3b: 联网检索（文化/历史类必须）
            if claim.type in ['style', 'historical', 'cultural']:
                web_result = web_search(f"{task['artist']} {task['title']} {claim.keywords}")

            # 3c: 专家评论对比
            expert_result = compare_with_expert(task['pair_id'], claim)

            # 综合判断
            claim.verify(img_result, web_result, expert_result)

        # Step 4: 计算分数
        result = calculate_score(claims)
        results.append(result)

        # 每10条保存checkpoint
        if len(results) % 10 == 0:
            save_checkpoint(results)

save_results(results, "verification_results.json")
```

## 伪理解检测重点

对于`priority=critical`的伪理解候选，重点检查：

### 1. 空泛概念滥用
- "意境深远"但图像是简单风景照 → 联网查找该作品评价
- "气韵生动"但无具体技法支撑 → 对比专家评论是否有类似描述

### 2. 文化概念错配
- 对西方油画使用"气韵" → 联网验证该概念的文化适用范围
- 对日本浮世绘使用"文人画"概念 → 查证浮世绘与文人画的关系

### 3. 风格归属争议
- 声称"院体画"或"文人画" → **必须联网验证**，因为很多作品处于交汇点
- 声称某流派风格 → 查证该流派的定义和该作品的学术定位

### 4. 凭空捏造
- 声称作品表达了某种情感，但图像无相关元素
- 声称使用了某种技法，但图像不支持

## 输出文件

验证结果保存到：
```
experiments/pseudo_understanding_analysis/output/verification_results.json
```

## 质量保证

- **必须读取图像**: 无图像观察的验证无效
- **必须联网验证**: 文化/历史类claims必须有WebSearch结果
- **必须对比专家**: 有LanceDB专家评论时必须对比
- **来源可追溯**: 联网结果必须记录URL
- **争议标nuance**: 学术争议不简单判对错
- **保守评分**: 不确定时给中间分（3分）

## 与Pipeline整合

验证完成后运行：
```bash
python l5_skill_verifier.py --mode import --results-file verification_results.json
python layer_score_approximator.py --import-skill-results verification_results.json
```

## 示例：CRIT_CH_00590验证流程

**输入**: 赵佶《梅花绣眼图》的VLM L5评论

**Step 1**: Read图像 → 观察到工笔花鸟、御笔印章、瘦金体题款

**Step 2**: 提取claims:
- Claim 1: "运用了工笔技法" (视觉类)
- Claim 2: "体现文人画风格" (风格类)
- Claim 3: "追求形神兼备" (哲学类)

**Step 3a**: 图像观察
- Claim 1: ✅ 笔触细腻精细
- Claim 2: ? 技法是工笔，但有诗书画印

**Step 3b**: WebSearch "赵佶 梅花绣眼图 文人画 院体画"
- 发现: "赵佶的画虽是工笔，也算得上文人画"
- URL: https://example.com/...

**Step 3c**: 专家评论对比
- 专家: "宋代院体花鸟，追求形似与法度"
- 对比: 与"文人画"claim部分冲突

**Step 4**: 综合判断
- Claim 1: `is_accurate: true` (三源一致)
- Claim 2: `is_accurate: "partial"` + `disputed` + nuance说明

**Step 5**: Accuracy Score = 3（核心准确，存在disputed但合理）

**旧版vs新版对比**:
| 版本 | Claim 2判断 | 分数 | 说明 |
|------|-------------|------|------|
| v1.0 | `false` (院体≠文人) | 2 | 黑白判断 |
| v2.0 | `partial` + disputed | 3 | 标注学术争议 |
