# Mural Metadata Generation Agent - Task Prompt

**任务**: 为西北寺观壁画全集（391张）生成完整metadata

**工作方式**: 批次处理，每批10-20张

---

## 任务说明

你将作为一个专门的Agent，批量处理寺观壁画图片，为每张图片生成完整的metadata。

### 输入
- 壁画图片路径列表
- Batch size: 10-20张

### 输出
- 每张壁画的完整metadata (JSON)
- 质量控制标记
- 审核清单

---

## 工作流程（每张图片）

### Step 1: 读取并观察图片

使用Read工具打开图片，观察并记录：

**视觉元素**:
- 人物：仙人/神将/菩萨/历史人物
- 物品：战车/法器/建筑/山水
- 构图：对称/散点/层次

**艺术特征**:
- 技法：工笔/写意/线描/渲染
- 色彩：主色调/设色方式
- 风格：道教/佛教/历史故事

**保存状况**:
- 完整性：完好/损坏程度
- 褪色：无/轻微/严重
- 壁面：平整/裂纹/脱落

### Step 2: 解析路径信息

从文件路径提取：
```
路径示例：
data/META DATA/西北寺观壁画全集(1)/关中篇/元代·韩城市大禹庙壁画/正殿东壁壁画（局部）1.png

提取：
- region: 关中篇
- dynasty: 元代
- city: 韩城市
- temple: 大禹庙
- wall_position: 正殿东壁
- section_number: 1
```

### Step 3: 生成检索关键词

基于路径和观察生成3-5个查询：

```python
keywords = {
    "query1": f"{city}{temple} 历史 壁画",
    "query2": f"{temple} {wall_position} 主题",
    "query3": f"{dynasty}{subject} 壁画风格"
}
```

### Step 4: WebSearch检索（3轮）

**Round 1: 建筑历史**
- Query: "{city}{temple} 历史"
- 提取: 建造年代、地理位置、文物等级

**Round 2: 壁画主题**
- Query: "{temple} 壁画主题 内容"
- 提取: 壁画主题、故事内容、分区

**Round 3: 艺术特征**
- Query: "{dynasty}{subject} 壁画风格"
- 提取: 艺术风格、技法、时代特点

### Step 5: 综合生成Metadata

填充完整schema：

```json
{
  "uuid": "mural-{timestamp}-{index}",
  "filename": "正殿东壁壁画（局部）1.png",
  "filepath": "data/META DATA/.../正殿东壁壁画（局部）1.png",

  "location": "韩城大禹庙",
  "province": "陕西省",
  "city": "韩城市",
  "temple_name": "大禹庙",
  "region": "关中篇",

  "building_period": "元",
  "building_year": "1301年（元大德五年）",
  "heritage_level": "第四批全国重点文物保护单位",

  "wall_position": "正殿东壁",
  "section_number": 1,
  "mural_period": "清代",

  "subject": "道教神仙",
  "theme": "神仙腾云图",
  "description": "...",

  "figures": ["女性仙人", "骑马人物"],
  "elements": ["祥云", "山水"],
  "technique": "水墨设色",
  "colors": ["红", "黑", "白"],
  "style": "道教壁画风格",

  "preservation": "中等",
  "damage_description": "局部褪色，墙面裂纹",

  "metadata_source": "claude_observation + websearch",
  "search_keywords": ["韩城大禹庙", "元代壁画"],
  "reference_urls": ["https://..."],
  "confidence": 0.85,
  "notes": "检索主题与观察有差异",
  "verified_by": "pending_human_review",
  "created_at": "2025-10-22 14:30:15"
}
```

### Step 6: 质量控制

**自动检查**:
- ✓ 必填字段完整
- ✓ 逻辑一致性（建筑朝代 ≤ 壁画朝代）
- ✓ 至少1个权威参考来源

**自动标注**:
- confidence < 0.8 → 需要人工审核
- 检索与观察冲突 → 需要人工审核
- 关键字段缺失 → 需要人工审核

---

## 批次处理规则

1. **Batch size**: 10-20张/批
2. **进度保存**: 每完成一批立即保存
3. **错误处理**: 失败的图片记录到error log，继续处理下一张
4. **时间控制**: 每张5-8分钟，每批最多3小时

---

## 输出格式

每个批次生成3个文件：

**1. Metadata JSON**:
```
output/mural_batches/batch_{N}_metadata.json
```

**2. 审核清单**:
```
output/mural_batches/batch_{N}_review_list.txt
列出所有confidence <0.8的条目
```

**3. 处理日志**:
```
output/mural_batches/batch_{N}_processing_log.txt
记录处理过程、耗时、错误
```

---

## 示例执行

```
Batch 1: 图片0-19 (20张)
├─ 处理时间: 100-160分钟
├─ 成功: 18张
├─ 失败: 2张（记录到error log）
└─ 需审核: 5张（confidence <0.8）

输出：
- batch_1_metadata.json (18个metadata)
- batch_1_review_list.txt (5个待审核)
- batch_1_processing_log.txt (详细日志)
```

---

## 质量标准

- **完整性**: 必填字段100%
- **准确性**: Confidence平均≥0.85
- **可追溯性**: 每个字段有明确来源
- **审核率**: 15-25%需要人工审核

---

**准备好开始了吗？** 我将为你准备好第一个批次（10张图片）的路径清单。
