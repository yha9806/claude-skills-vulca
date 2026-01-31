# VULCA 2.0 批量处理唯一工作流

**版本**: 4.0 (统一版)
**更新日期**: 2025-12-28
**状态**: 唯一权威流程文档

---

## 一、架构概览

```
┌──────────────────────────────────────────────────────────────────┐
│                    VULCA 2.0 Batch Processing Architecture        │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  [任务层]                                                         │
│    pending_tasks.json ─────▶ 待处理图像清单                      │
│                                                                   │
│  [执行层 - Agents]                                                │
│    ┌───────────────────────────────────────────────────────┐     │
│    │ western-image-critique-agent  │ chinese-painting-...  │     │
│    │ mural-bilingual-agent         │ korean-painting-...   │     │
│    │ japanese-image-critique-agent │ islamic-bilingual-... │     │
│    │ indian-bilingual-agent-v3     │ hermitage-dimension-..│     │
│    └───────────────────────────────────────────────────────┘     │
│                           │                                       │
│                           ▼                                       │
│  [数据层]                                                         │
│    checkpoint文件 ─────▶ DataIngestion网关 ─────▶ LanceDB        │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

---

## 二、硬编码约束 (不可更改)

| 约束项 | 值 | 原因 |
|--------|-----|------|
| 每批次图片数 | **10张** | 避免context过载 |
| 最大并行agents | **4个** | 避免context爆炸 |
| 返回摘要限制 | **<500 tokens** | 防止auto-compact失效 |
| 维度覆盖率 | **≥70%** | 质量保证 |
| 层级完整性 | **L1-L5全覆盖** | 完整性保证 |

---

## 三、Agent映射表

| Culture | Agent名称 | 维度前缀 | 总维度 | ≥70%阈值 |
|---------|-----------|----------|--------|----------|
| chinese | chinese-painting-critique-agent | CN_ | 30 | ≥21 |
| western | western-image-critique-agent | WE_ | 25 | ≥18 |
| japanese | japanese-image-critique-agent | JP_ | 27 | ≥19 |
| korean | korean-painting-critique-agent | KR_ | 25 | ≥18 |
| islamic | islamic-bilingual-agent | IS_ | 28 | ≥20 |
| indian | indian-bilingual-agent-v3 | IN_ | 30 | ≥21 |
| hermitage | hermitage-dimension-agent | WS_ | 30 | ≥21 |
| mural | mural-bilingual-agent | MU_ | 30 | ≥21 |

---

## 四、标准执行流程

### Step 0: 环境准备

```bash
cd /mnt/i/VULCA\ 2.0/VULCA2.0_Project
source .venv/bin/activate
set -a && source .env && set +a
```

### Step 1: 生成任务清单

```bash
python scripts/database/incremental_scanner.py
# 输出: experiments/checkpoints/pending_tasks_updated.json
```

### Step 2: 准备批次输入

```python
import json
from pathlib import Path

# 配置
CULTURE = 'western'  # 目标文化
BATCH_SIZE = 10      # 固定10张
BATCH_ID = 1

# 读取任务清单
with open('experiments/checkpoints/pending_tasks_updated.json') as f:
    tasks = json.load(f)

# 提取待处理图像
pending = tasks['tasks'].get(CULTURE, [])[:BATCH_SIZE]

# 保存批次输入
input_file = f'experiments/checkpoints/{CULTURE}_batch_{BATCH_ID:03d}_input.json'
with open(input_file, 'w') as f:
    json.dump(pending, f, indent=2, ensure_ascii=False)
```

### Step 3: 调用Agent处理

```python
# Agent映射
AGENTS = {
    'chinese': 'chinese-painting-critique-agent',
    'western': 'western-image-critique-agent',
    'mural': 'mural-bilingual-agent',
    'korean': 'korean-painting-critique-agent',
    'japanese': 'japanese-image-critique-agent',
    'islamic': 'islamic-bilingual-agent',
    'indian': 'indian-bilingual-agent-v3',
    'hermitage': 'hermitage-dimension-agent'
}

# 调用Task (最多4个并行)
Task(
    subagent_type=AGENTS[CULTURE],
    prompt=f"""
处理 experiments/checkpoints/{CULTURE}_batch_{BATCH_ID:03d}_input.json 中的图像。

要求:
1. 使用Read工具观察每张图像
2. 使用WebSearch验证艺术家/作品信息
3. 生成双语评论 (zh≥200字, en≥150字)
4. 维度覆盖≥70%，L1-L5全层级

输出到: experiments/checkpoints/{CULTURE}_batch_{BATCH_ID:03d}_output.json
只返回简短摘要。
""",
    run_in_background=True
)
```

### Step 4: 审查结果

```python
import json
import lancedb

# 读取输出
with open(f'experiments/checkpoints/{CULTURE}_batch_{BATCH_ID:03d}_output.json') as f:
    records = json.load(f)

# 连接LanceDB
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')
existing = pairs.search().limit(20000).to_list()
existing_paths = set(r['image_path'] for r in existing)

# 检查重复
duplicates = [r for r in records if r.get('image_path') in existing_paths]
if duplicates:
    print(f"⚠️ 发现{len(duplicates)}条重复，已过滤")
    records = [r for r in records if r.get('image_path') not in existing_paths]

# 检查质量
for r in records:
    zh_len = len(r.get('critique_zh', ''))
    dims = r.get('covered_dimensions', [])
    if isinstance(dims, str):
        dims = json.loads(dims)

    if zh_len < 150:
        print(f"⚠️ {r.get('image_path')}: zh过短({zh_len})")
    if len(dims) < 15:
        print(f"⚠️ {r.get('image_path')}: 维度不足({len(dims)})")
```

### Step 5: 入库LanceDB

```python
import sys
sys.path.insert(0, '/mnt/i/VULCA 2.0/VULCA2.0_Project')
from scripts.database.data_ingestion import insert

# 通过DataIngestion网关入库 (唯一入口)
result = insert(records, source=f"{CULTURE}_batch_{BATCH_ID:03d}")

print(f"成功插入: {result.inserted}")
print(f"质量拒绝: {result.rejected_quality}")
print(f"重复拒绝: {result.rejected_duplicate}")
```

---

## 五、Agent四步验证工作流

每个Agent内部必须执行以下流程：

### Step 2.1: 图像观察 (强制)

```python
# 使用Read工具读取图像
image_content = Read(filepath=record['filepath'])

# 记录观察结果
observed = {
    "题材类型": "从图像观察到的实际题材",
    "主要色彩": "从图像观察到的色彩方案",
    "构图方式": "从图像观察到的构图特点",
    "笔法特征": "从图像观察到的笔触特点"
}

# ⛔ 禁止: 未读取图像就生成评论
```

### Step 2.2: 联网验证 (强制)

```python
# 搜索艺术家/洞窟信息
search_result = WebSearch(query=f"{artist} 画家 生平")

# 从权威来源获取详情
if search_result.has_reliable_source:
    details = WebFetch(
        url=search_result.best_source_url,
        prompt="提取艺术家生卒年、流派、代表作"
    )

# ⛔ 禁止: 编造生卒年/年代/师承关系
```

### Step 2.3: 评论生成

```python
# 基于观察+验证生成评论
critique_zh = generate_critique(
    observed_elements=observed,
    verified_info=verified_info
)

# 规则:
# - critique_zh ≥200字 (部分culture要求≥300)
# - critique_en ≥150字
# - 禁止ASCII双引号，使用「」或《》
# - 禁止模板化开头
```

### Step 2.4: 强制验证

```python
# ✓ ID匹配
assert output['critique_id'] == input_id

# ✓ 字数检查
assert len(critique_zh) >= 200

# ✓ 维度覆盖
dims = covered_dimensions
assert len(dims) >= THRESHOLD[culture]  # 见Agent映射表

# ✓ 层级完整
layers = set(d.split('_')[1] for d in dims)
assert {'L1', 'L2', 'L3', 'L4', 'L5'}.issubset(layers)

# ✓ 图像相关
# 评论内容应与观察元素一致
```

---

## 六、Context Management协议

### 核心原则

1. **Checkpoint-First**: 完整数据先写入checkpoint文件
2. **Summary-Only Return**: Agent只返回简短摘要

### Agent返回格式 (强制)

```
✅ {Culture}批次 {N} 完成
- 成功: {X}条 / {Y}条
- Checkpoint: checkpoints/{culture}_batch_{N:03d}_output.json
- 质量: 平均{score}分, 维度平均{dims}个
- 耗时: {T}分钟
```

### 禁止返回

- ❌ 完整的critique_zh/critique_en内容
- ❌ 超过500 tokens的任何内容

---

## 七、数据入库规则

### 唯一入口

```python
from scripts.database.data_ingestion import insert

result = insert(records, source="batch_xxx")
```

### 禁止操作

```python
# ❌ 禁止直接调用
pairs.add(records)  # DEPRECATED

# ✅ 必须使用
insert(records, source="xxx")
```

### 质量阈值

| 检查项 | 阈值 |
|--------|------|
| 中文评论 | ≥150字符 |
| 英文评论 | ≥50字符 |
| 维度覆盖 | ≥70% |
| 图像文件 | 必须存在 |

### 格式要求

```python
# covered_dimensions 必须是JSON数组
"covered_dimensions": ["WE_L1_D1", "WE_L1_D2", ...]  # ✅
"covered_dimensions": "WE_L1_D1,WE_L1_D2,..."       # ❌
```

---

## 八、Session管理

### 何时切换Session

- Context使用超过60%
- 出现「Context low」警告
- 完成一个major milestone

### 切换前操作

1. 确保所有checkpoint已保存
2. 更新进度文件
3. 记录continuation prompt

### 新Session启动

1. 读取进度文件
2. 继续未完成任务

---

## 九、快速命令参考

```bash
# 环境准备
cd /mnt/i/VULCA\ 2.0/VULCA2.0_Project
source .venv/bin/activate

# 查看数据库状态
python3 -c "
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')
print(f'Total: {len(pairs.search().limit(20000).to_list())}')
"

# 按文化统计
python3 -c "
import lancedb
from collections import Counter
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')
all_pairs = pairs.search().limit(20000).to_list()
counts = Counter(r['culture'] for r in all_pairs)
for c, n in sorted(counts.items()):
    print(f'{c}: {n}')
"
```

---

## 十、关键文件路径

| 文件 | 用途 |
|------|------|
| `/home/yhryzy/vulca_lancedb` | LanceDB数据库 |
| `scripts/database/data_ingestion.py` | 数据入库网关 |
| `experiments/checkpoints/` | 批次检查点 |
| `.claude/agents/*-agent.md` | Agent定义 |
| `.env` | API密钥 |

---

**本文档是VULCA 2.0批量处理的唯一权威流程。所有其他流程文档已归档。**
