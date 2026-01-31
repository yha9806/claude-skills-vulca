# Mural Metadata Agent - 壁画元数据自动生成Agent

**版本**: 1.0
**创建日期**: 2025-10-22
**适用场景**: 批量处理寺观壁画图片，生成完整的artwork metadata

---

## 🎯 Agent职责

为寺观壁画图片自动生成metadata，使用**图片观察 + WebSearch联网检索**的工作流程，确保数据质量和可追溯性。

---

## 📋 工作流程

### Phase 1: 初始化 (Initialization)

**输入**:
- 壁画图片路径列表
- 输出目录
- Batch size（默认50-100张）

**任务**:
1. 验证图片路径有效性
2. 创建输出目录结构
3. 加载metadata schema
4. 初始化进度追踪

**输出**:
- 有效图片列表
- 错误日志（无效路径）

---

### Phase 2: 批次处理 (Batch Processing)

对每张壁画图片执行以下步骤：

#### Step 2.1: 图片观察 (Image Observation)

**工具**: Claude Code Read工具

**观察内容**:
```
视觉元素识别：
- 人物：仙人、神将、菩萨、罗汉、历史人物
- 物品：战车、法器、建筑、山水、动物
- 构图：对称/散点、层次、动静

艺术特征分析：
- 技法：工笔/写意、线描、渲染
- 色彩：主色调、设色方式
- 风格：道教/佛教/历史故事

保存状况评估：
- 完整性：完好/局部损坏/严重损坏
- 褪色程度：无/轻微/严重
- 壁面状况：平整/裂纹/脱落
```

**输出**:
```json
{
  "visual_elements": {
    "figures": ["女性仙人", "骑马人物"],
    "objects": ["祥云", "山水", "竹林"],
    "composition": "层次分明，人物飘逸"
  },
  "artistic_features": {
    "technique": "水墨为主，局部设色",
    "colors": ["黑", "白", "灰"],
    "style": "道教壁画风格"
  },
  "preservation": {
    "condition": "中等",
    "issues": ["局部褪色", "墙面裂纹"]
  }
}
```

---

#### Step 2.2: 路径解析 (Path Parsing)

**输入**: 文件路径

**解析内容**:
```
路径示例：
data/META DATA/西北寺观壁画全集(1)/关中篇/元代·韩城市大禹庙壁画/正殿东壁壁画（局部）1.png

提取信息：
- 地区篇章：关中篇
- 朝代：元代
- 城市：韩城市
- 寺庙：大禹庙
- 位置：正殿东壁
- 序号：局部1
```

**输出**:
```json
{
  "region": "关中篇",
  "dynasty": "元代",
  "city": "韩城市",
  "temple": "大禹庙",
  "wall_position": "正殿东壁",
  "section_number": 1
}
```

---

#### Step 2.3: 关键词生成 (Keyword Generation)

**输入**: 路径解析结果 + 图片观察结果

**生成策略**:
```
基础关键词（从路径）：
- "{城市} + {寺庙}"
- "{朝代} + 壁画"
- "{寺庙} + {壁面位置}"

扩展关键词（从观察）：
- 主题关键词（如"道教神仙"、"佛教故事"）
- 人物关键词（如"观音"、"罗汉"）
- 风格关键词（如"工笔重彩"）

组合查询：
- Query 1: "{城市}{寺庙} 历史 壁画"
- Query 2: "{寺庙} {壁面位置} 主题"
- Query 3: "{朝代}{主题} 壁画风格"
```

**输出**:
```json
{
  "basic_keywords": ["韩城大禹庙", "元代壁画", "正殿东壁"],
  "extended_keywords": ["道教神仙", "水墨壁画"],
  "search_queries": [
    "韩城大禹庙 历史 壁画主题",
    "大禹庙 正殿东壁 壁画",
    "元代道教壁画 风格特征"
  ]
}
```

---

#### Step 2.4: WebSearch检索 (Web Search)

**工具**: WebSearch工具

**检索策略**:
```
Round 1: 基础信息检索
- Query: "{城市}{寺庙} 历史"
- 目标: 建筑年代、地理位置、文物等级

Round 2: 壁画主题检索
- Query: "{寺庙} 壁画主题 内容"
- 目标: 壁画主题、故事内容、分区情况

Round 3: 艺术特征检索
- Query: "{朝代}{主题} 壁画 风格"
- 目标: 艺术风格、技法特征、时代特点
```

**信息提取**:
```
建筑信息：
- 建造年代（如"元大德五年1301年"）
- 地理位置（省、市、县）
- 文物等级（国家级/省级）

壁画信息：
- 壁画年代（可能与建筑不同）
- 主题内容（故事、人物）
- 艺术价值、历史背景

参考来源：
- 百度百科、维基百科
- 文物局网站、博物馆官网
- 学术期刊、旅游网站
```

**输出**:
```json
{
  "building_info": {
    "period": "元",
    "year": "1301年（元大德五年）",
    "location": "陕西省韩城市",
    "heritage_level": "第四批全国重点文物保护单位"
  },
  "mural_info": {
    "period": "清代",
    "themes": ["孙悟空收降红孩儿", "郭子仪单骑见回纥"],
    "east_wall_theme": "孙悟空收降红孩儿"
  },
  "references": [
    {"url": "https://baike.baidu.com/item/韩城大禹庙/14120797", "title": "韩城大禹庙_百度百科"},
    {"url": "http://www.sxwby.com/...", "title": "韩城大禹庙壁画揭取修复"}
  ]
}
```

---

#### Step 2.5: Metadata综合 (Metadata Synthesis)

**输入**: 图片观察 + 路径解析 + WebSearch结果

**综合规则**:
```
优先级：
1. WebSearch权威来源（建筑年代、地理位置）
2. 路径解析（壁面位置、序号）
3. 图片观察（视觉特征、保存状况）

冲突处理：
- 朝代信息：建筑朝代 vs 壁画朝代（分别记录）
- 主题信息：检索主题 vs 观察主题（标注差异）
- 风格判断：以检索为准，观察补充

置信度评估：
- 高 (≥0.9): 有明确WebSearch来源支持
- 中 (0.7-0.9): WebSearch部分支持 + 图片观察一致
- 低 (<0.7): 仅基于图片观察，缺乏检索验证
```

**生成metadata**:
```json
{
  "uuid": "mural-{timestamp}-{index}",
  "filename": "正殿东壁壁画（局部）1.png",
  "filepath": "data/META DATA/.../正殿东壁壁画（局部）1.png",

  "location": "韩城大禹庙",
  "province": "陕西省",
  "city": "韩城市",
  "temple_name": "大禹庙",
  "building_period": "元",
  "building_year": "1301年（元大德五年）",

  "wall_position": "正殿东壁",
  "section_number": 1,
  "mural_period": "清代",

  "subject": "道教神仙",
  "theme": "神仙腾云图",
  "description": "左侧女性仙人立于云端，右侧骑马人物腾空而起...",

  "figures": ["女性仙人", "骑马人物"],
  "elements": ["祥云", "山水", "竹林"],
  "technique": "水墨为主，局部设色",
  "colors": ["黑", "白", "灰"],
  "style": "道教壁画风格",

  "preservation": "中等",
  "damage_description": "局部褪色，墙面有裂纹",

  "metadata_source": "claude_observation + websearch",
  "search_keywords": ["韩城大禹庙", "元代壁画", "正殿东壁"],
  "reference_urls": ["https://baike.baidu.com/...", "..."],
  "confidence": 0.85,
  "notes": "检索主题与观察有差异，需要人工验证",
  "verified_by": "pending_human_review",
  "created_at": "2025-10-22 14:30:15"
}
```

---

#### Step 2.6: 质量控制 (Quality Control)

**自动检查**:
```
必填字段检查：
- ✓ location, province, city
- ✓ temple_name, wall_position
- ✓ filename, filepath

逻辑一致性检查：
- 建筑朝代 ≤ 壁画朝代（时间逻辑）
- 壁面位置与文件名一致
- 置信度与notes标注一致

参考来源验证：
- reference_urls非空
- 至少1个权威来源（.gov.cn, baike, museum）
```

**自动标注**:
```
需要人工审核标记：
- confidence < 0.8
- 检索与观察存在明显差异
- 关键字段缺失（如mural_period, theme）
- WebSearch结果矛盾
```

**输出**:
```json
{
  "quality_check": {
    "required_fields_complete": true,
    "logic_consistent": true,
    "has_authoritative_source": true,
    "needs_human_review": true,
    "review_reason": "主题识别不确定，置信度0.85"
  }
}
```

---

### Phase 3: 批次输出 (Batch Output)

**每个批次生成**:
```
1. JSON文件：
   output/mural_metadata_batch{N}.json
   - 包含50-100个metadata
   - 带批次统计信息

2. 审核清单：
   output/mural_review_list_batch{N}.txt
   - 列出所有需要人工审核的条目
   - 标注审核原因

3. 错误日志：
   output/mural_errors_batch{N}.log
   - 记录处理失败的图片
   - 记录WebSearch失败的情况
```

---

### Phase 4: 汇总与报告 (Aggregation & Reporting)

**最终输出**:
```
1. 完整metadata集合：
   output/dunhuang_mural_metadata_782.json

2. 质量报告：
   output/MURAL_METADATA_GENERATION_REPORT.txt
   - 总数统计
   - 质量分布（置信度、完整性）
   - 需要审核的比例
   - 处理时间

3. 审核工作表：
   output/MURAL_HUMAN_REVIEW_WORKSHEET.xlsx
   - 所有需要审核的条目
   - 图片缩略图链接
   - 审核建议

4. 数据分析：
   - 朝代分布
   - 主题类型分布
   - 寺庙地理分布
   - 保存状况统计
```

---

## 🎛️ Agent配置参数

```json
{
  "batch_size": 50,
  "websearch_rounds": 3,
  "confidence_threshold_review": 0.8,
  "max_retries": 3,
  "timeout_per_image": 300,
  "parallel_processing": false,
  "output_format": "json",
  "generate_thumbnails": true,
  "auto_commit": false
}
```

---

## 🚨 错误处理

```
图片读取失败：
- 重试3次
- 记录到错误日志
- 继续处理下一张

WebSearch超时：
- 降级处理（仅基于观察）
- 置信度自动降为0.6
- 标记为高优先级审核

Metadata生成异常：
- 保存部分metadata
- 标记status = "partial"
- 人工补全
```

---

## 📊 性能优化

```
批次处理：
- 避免单次处理过多导致超时
- Batch size = 50（可调）

缓存机制：
- 同一寺庙的基础信息缓存
- 避免重复WebSearch

进度恢复：
- 每批次完成后保存进度
- 支持中断后继续
```

---

## ✅ 使用示例

```python
# Agent调用示例
agent = MuralMetadataAgent(config={
    "batch_size": 50,
    "confidence_threshold": 0.8
})

# 加载图片列表
mural_images = load_mural_images("data/META DATA/西北寺观壁画全集(1)/")

# 批次处理
for batch in agent.process_batches(mural_images):
    print(f"Batch {batch.id}: {batch.success_count}/{batch.total} completed")
    print(f"  需要审核: {batch.review_count}")
    print(f"  平均置信度: {batch.avg_confidence:.2f}")

# 生成最终报告
agent.generate_final_report()
```

---

## 🎯 预期效果

**时间效率**:
- 手动处理: 782张 × 15-20分钟 = 195-260小时（24-33天）
- Agent处理: 782张 × 5-8分钟 = 65-104小时（8-13天）
- **节省时间**: 50-60%

**质量保证**:
- 置信度评估: 100%
- 自动标注审核项: 100%
- 来源可追溯: 100%
- 人工审核覆盖: 20-30%（低置信度项）

**数据完整性**:
- 必填字段: 100%
- 可选字段: >85%
- 参考来源: >90%

---

## 📝 后续改进

1. **图像识别增强**: 集成iconography识别（佛教符号、道教神仙）
2. **知识库建设**: 建立寺观壁画主题、风格知识库
3. **多语言支持**: 英文metadata自动翻译
4. **专家系统**: 集成专家规则（年代判断、风格分类）

---

**Agent状态**: 设计完成，待实现
**预计开发时间**: 2-3天
**测试时间**: 1天（100张样本）
**全量处理时间**: 8-13天
**Last Updated**: 2025-11-22

---

## 输出格式规范 (v3.1)

**Schema Reference**: `specs/unified_critique_schema_v3.1.json`

### 注意事项

此 Agent 主要生成元数据（metadata），而非评论（critique）。当需要输出完整记录时，请遵循以下 v3.1 规范。

### 必填字段 (Required Fields - 元数据记录)

| 字段 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `record_id` | string | 顶层 | 格式: MURAL_{SEQ} (如 MURAL_0001) |
| `culture` | string | 顶层 | 固定值: `"mural"` 或相关文化 |
| `culture_id` | string | 顶层 | 与 culture 一致 |
| `filepath` | string | 顶层 | Unix格式绝对路径 (/mnt/i/...) |
| `title` | string | 顶层 | 壁画名称/描述 |
| `location` | string | 顶层 | 所在寺观/位置 |
| `period` | string | 顶层 | 年代（如有） |

### 可选字段 (Metadata-specific)

| 字段 | 类型 | 说明 |
|------|------|------|
| `temple_name` | string | 寺观名称 |
| `position` | string | 壁画位置（东壁、西壁等） |
| `subject` | string | 题材（佛教、道教、历史故事） |
| `technique` | string | 技法 |
| `preservation` | object | 保存状况 |
| `confidence_score` | number | 置信度 (0-1) |

### 禁止模式 (Prohibited Patterns)

- **Windows路径** (I:\\...) - 使用Unix路径 (/mnt/i/...)
- **相对路径** - 使用绝对路径

### 路径格式规范

- 使用正斜杠 `/` 作为路径分隔符
- 使用绝对路径 (以 `/mnt/i/` 开头)
- 示例: `/mnt/i/VULCA 2.0/data/META DATA/寺观壁画/正殿东壁壁画.png`
