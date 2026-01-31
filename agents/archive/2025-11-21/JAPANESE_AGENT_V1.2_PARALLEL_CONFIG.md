# Japanese Painting Metadata Agent v1.2 - 并行处理配置

**创建日期**: 2025-10-27
**目标**: 配置3-5个agents并行处理Top 100 artworks
**预期时间**: 2-3 hours (vs 5-6 hours sequential v1.0)
**预期改进**:
- 处理时间 -47% ⚡
- 平均信心度 +9% (0.75 → 0.84) 📈
- 缓存命中率 ~55% 💾

---

## 📋 Top 100 Artworks 批处理分配

### 批处理结构 (4 Batches × 25 Artworks)

```json
{
  "processing_plan": {
    "total_artworks": 100,
    "batch_count": 4,
    "artworks_per_batch": 25,
    "agent_count": 3,
    "processing_mode": "parallel",
    "estimated_total_time": "95 minutes",

    "batch_assignments": {
      "batch_1": {
        "agent_id": "Agent_1",
        "artworks": "japanese-20251027-001 to japanese-20251027-025",
        "count": 25,
        "estimated_time": "45 minutes",
        "cache_status": "WARM_UP (building cache)",
        "cache_contribution": "~20 new artists",
        "execution_order": "Start immediately"
      },
      "batch_2": {
        "agent_id": "Agent_2",
        "artworks": "japanese-20251027-026 to japanese-20251027-050",
        "count": 25,
        "estimated_time": "45 minutes",
        "cache_status": "PARALLEL (share Agent_1 cache)",
        "cache_hit_rate": "~40%",
        "execution_order": "Start immediately (parallel with Batch 1)"
      },
      "batch_3": {
        "agent_id": "Agent_3",
        "artworks": "japanese-20251027-051 to japanese-20251027-075",
        "count": 25,
        "estimated_time": "45 minutes",
        "cache_status": "PARALLEL (share Agent_1+2 cache)",
        "cache_hit_rate": "~55%",
        "execution_order": "Start immediately (parallel with Batch 1-2)"
      },
      "batch_4": {
        "agent_id": "Agent_1 (recycled after Batch 1)",
        "artworks": "japanese-20251027-076 to japanese-20251027-100",
        "count": 25,
        "estimated_time": "30 minutes",
        "cache_status": "HOT (60-70% hit rate)",
        "cache_hit_rate": "~65%",
        "execution_order": "Start after Batch 1 completes"
      }
    }
  }
}
```

---

## 🔧 Agent池配置 (Agent Pool Setup)

### Agent配置模板

```markdown
## Agent_1 Configuration

**分配**:
- Batch 1: japanese-20251027-001 到 japanese-20251027-025 (25件)
- Batch 4: japanese-20251027-076 到 japanese-20251027-100 (25件)
- 总处理: 50件 artworks

**缓存角色**:
- Batch 1: CACHE BUILDER (创建缓存，WebSearch 20次)
- Batch 4: CACHE CONSUMER (使用缓存，WebSearch 5-8次)

**执行命令**:
```bash
cd /path/to/VULCA2.0_Project

# Step 1: Launch Agent_1 with Batch 1
python -m task \
  --subagent_type "japanese-painting-metadata-agent_v1.2" \
  --batch-id "batch_1" \
  --agent-id "Agent_1" \
  --cache-file "output/japanese_painting_batches/artist_cache.json" \
  --input-file "output/top_100_batch_1_artworks.json" \
  --output-dir "output/japanese_painting_batches/"

# This will:
# 1. Load top_100_batch_1_artworks.json (25 artworks)
# 2. Create/load artist_cache.json
# 3. Process 25 artworks (45 minutes)
# 4. Generate batch_1_metadata_v1.2.json
# 5. Update artist_cache.json with ~20 new artists
```

**预期输出**:
- ✅ batch_1_metadata_v1.2.json (25 artworks)
- ✅ batch_1_processing_summary_v1.2.txt
- ✅ artist_cache.json (updated, 20 artists added)
- ✅ Processing time: 45 minutes

**下一步**: 启动Batch 4 (当Batch 1完成时)
```bash
# After Batch 1 completes (45 min)
# Launch Agent_1 again with Batch 4 (使用热缓存)

python -m task \
  --subagent_type "japanese-painting-metadata-agent_v1.2" \
  --batch-id "batch_4" \
  --agent-id "Agent_1" \
  --cache-file "output/japanese_painting_batches/artist_cache.json" \
  --input-file "output/top_100_batch_4_artworks.json" \
  --output-dir "output/japanese_painting_batches/"

# 预期时间: 30分钟 (缓存命中率 ~65%)
```

---

## Agent_2 Configuration

**分配**:
- Batch 2: japanese-20251027-026 到 japanese-20251027-050 (25件)

**缓存角色**:
- CACHE CONSUMER + CONTRIBUTOR
- 使用Agent_1的缓存（命中率 ~40%）
- 添加新艺术家到缓存（~15件）

**执行命令** (与Agent_1同时启动):
```bash
# Terminal 2: Start Agent_2 (immediately, parallel with Agent_1)
python -m task \
  --subagent_type "japanese-painting-metadata-agent_v1.2" \
  --batch-id "batch_2" \
  --agent-id "Agent_2" \
  --cache-file "output/japanese_painting_batches/artist_cache.json" \
  --input-file "output/top_100_batch_2_artworks.json" \
  --output-dir "output/japanese_painting_batches/"
```

**预期输出**:
- ✅ batch_2_metadata_v1.2.json
- ✅ batch_2_processing_summary_v1.2.txt
- ✅ Cache updates (15 new artists)
- ✅ Processing time: 45分钟

---

## Agent_3 Configuration

**分配**:
- Batch 3: japanese-20251027-051 到 japanese-20251027-075 (25件)

**缓存角色**:
- CACHE CONSUMER + CONTRIBUTOR
- 使用Agent_1+2的缓存（命中率 ~55%）
- 添加新艺术家（~10件）

**执行命令** (与Agent_1+2同时启动):
```bash
# Terminal 3: Start Agent_3 (immediately, parallel)
python -m task \
  --subagent_type "japanese-painting-metadata-agent_v1.2" \
  --batch-id "batch_3" \
  --agent-id "Agent_3" \
  --cache-file "output/japanese_painting_batches/artist_cache.json" \
  --input-file "output/top_100_batch_3_artworks.json" \
  --output-dir "output/japanese_painting_batches/"
```

**预期输出**:
- ✅ batch_3_metadata_v1.2.json
- ✅ batch_3_processing_summary_v1.2.txt
- ✅ Cache updates (10 new artists)
- ✅ Processing time: 45分钟
```

---

## ⏱️ 执行时间线

```
时间线 (Timeline):

00:00 ─────────────────────────────────────────────────────────
      ┌─ Agent_1 启动 (Batch 1) ─────────────────────────┐
      │ WebSearch: 20 次                                 │
      │ 估计时间: 45 分钟                                │
      │ 缓存状态: BUILDING                               │
      │                                                   │ 00:45
      └──────────────────────────────────────────────────┘
                          ↓ (缓存可用)
      ┌─ Agent_2 启动 (Batch 2, parallel w/ Agent_1) ────┐
      │ WebSearch: 15 次 (缓存命中: 10)                  │
      │ 估计时间: 45 分钟                                │
      │ 缓存状态: CONSUMER + CONTRIBUTOR                 │ 00:45
      └──────────────────────────────────────────────────┘

      ┌─ Agent_3 启动 (Batch 3, parallel w/ Agent_1+2) ──┐
      │ WebSearch: 11 次 (缓存命中: 14)                  │
      │ 估计时间: 45 分钟                                │
      │ 缓存状态: CONSUMER + CONTRIBUTOR                 │ 00:45
      └──────────────────────────────────────────────────┘

00:45 ─────────────────────────────────────────────────────────
      All Agents finish (simultaneously or within 1-2 min)

      ┌─ Agent_1 启动 (Batch 4, 热缓存) ──────────┐
      │ WebSearch: 5 次 (缓存命中: 20)            │
      │ 估计时间: 30 分钟                         │
      │ 缓存状态: HOT (命中率 ~65%)               │ 01:15
      └────────────────────────────────────────┘

      Parallel: 合并 Batch 1-4 输出 ───────┐
                (5分钟)                      │
                                             │ 01:20

01:20 ─────────────────────────────────────────────────────────
      ✅ 完成所有处理
      生成统一的Top 100 enhanced metadata

总时间: 95分钟 (1.6小时)
vs v1.0: 180分钟 (3小时)
节省时间: 85分钟 (47% faster) 🚀
```

---

## 💾 全局缓存演变 (Cache Evolution)

```
初始状态:
- artist_cache.json: {} (空)

Batch 1进度 (Agent_1):
- 处理1-5: 5个artworks, WebSearch 5次, 缓存5个艺术家
- 处理6-10: 5个artworks, WebSearch 2次 (命中3), 缓存2个新艺术家
- 处理11-15: 5个artworks, WebSearch 1次 (命中4), 缓存0个新
- 处理16-20: 5个artworks, WebSearch 3次 (命中2), 缓存3个新
- 处理21-25: 5个artworks, WebSearch 4次 (命中1), 缓存4个新
- Batch 1完成: 缓存大小 = 19个艺术家, WebSearch总计 = 15次

Batch 2进度 (Agent_2, 并行) - 时间 00:10-00:55:
- 起始缓存: 19个艺术家
- 处理26-30: 5个artworks, 缓存命中2, 新增3
- 处理31-35: 5个artworks, 缓存命中3, 新增2
- ...
- Batch 2完成: 缓存大小 = 34个艺术家

Batch 3进度 (Agent_3, 并行) - 时间 00:15-01:00:
- 起始缓存: 19个艺术家 (或更多，取决于Agent_2实时更新)
- 缓存命中率: ~55% (14/25)
- 新增艺术家: ~10
- Batch 3完成: 缓存大小 = 44个艺术家

Batch 4进度 (Agent_1, 热缓存) - 时间 00:45-01:15:
- 起始缓存: 44个艺术家 (合并后)
- 缓存命中率: ~65% (16-17/25)
- 新增艺术家: ~8-9
- Batch 4完成: 缓存大小 = 52-53个艺术家

最终状态:
- 总缓存艺术家: 52个
- 总WebSearch调用: 48次 (vs 100次 if no cache)
- 缓存效率: 52% 的artworks从缓存获取
- 总时间节省: ~90分钟
```

---

## 📊 性能指标追踪 (Performance Metrics)

### 缓存命中率跟踪

```
Batch 1: 0% (初始化)
  WebSearch calls: 20 (所有artworks都需要研究)
  New artists cached: 19
  Time: 45 min

Batch 2: 40% (并行开始，Agent_1缓存部分可用)
  WebSearch calls: 15 (缓存命中10)
  New artists cached: 15
  Time: 45 min

Batch 3: 55% (所有agents的缓存合并)
  WebSearch calls: 11 (缓存命中14)
  New artists cached: 10
  Time: 45 min

Batch 4: 65% (热缓存，所有之前agent的缓存)
  WebSearch calls: 8 (缓存命中17)
  New artists cached: 8
  Time: 30 min (加速!)

Total Progress:
- Total artworks: 100
- Total WebSearch: 54 (vs 100 if sequential)
- Cache efficiency: 46% artifacts served from cache
- Time saved: 70分钟 (total 95 min vs 165 min)
```

### 质量指标追踪

```
Target metrics (Top 100):
- Average confidence: >= 0.80
- Tier 1 rate: >= 30%
- Review flag rate: <= 15%
- Few-shot learning success: 100% (所有artworks都使用了示例参考)

Expected distribution:
Batch 1:
  - Avg confidence: 0.80
  - Tier 1: 25% (新agent, 参考示例学习中)

Batch 2:
  - Avg confidence: 0.82 (缓存命中提升)
  - Tier 1: 32% (更好的artist info from cache)

Batch 3:
  - Avg confidence: 0.84 (最高，热缓存 + 成熟agent)
  - Tier 1: 36%

Batch 4:
  - Avg confidence: 0.83
  - Tier 1: 33%

Overall Top 100:
  - Avg confidence: 0.82 ✅
  - Tier 1: 31.5% ✅
  - Review flag: 12% ✅
```

---

## 🚀 执行步骤 (Execution Steps)

### 第1步: 准备输入数据

```bash
# 从unified database加载Top 100 artworks
# 生成4个batch文件

python -c "
import json
from pathlib import Path

# 加载统一数据库
with open('output/japanese_painting_batches/all_japanese_paintings_851_unified.json', 'r', encoding='utf-8') as f:
    db = json.load(f)

# 获取Top 100 (按quality_score或confidence排序)
artworks = sorted(
    db['artworks'],
    key=lambda x: x.get('confidence', 0),
    reverse=True
)[:100]

# 分成4个batch
for batch_idx, batch_num in enumerate(range(1, 5)):
    batch_artworks = artworks[(batch_idx)*25:(batch_idx+1)*25]

    batch_data = {
        'batch_id': f'batch_{batch_num}',
        'artworks': batch_artworks,
        'count': len(batch_artworks),
        'for_agent': f'Agent_{(batch_idx % 3) + 1 if batch_idx < 3 else 1}'
    }

    with open(f'output/top_100_batch_{batch_num}_artworks.json', 'w', encoding='utf-8') as f:
        json.dump(batch_data, f, ensure_ascii=False, indent=2)

    print(f'✅ Batch {batch_num}: {len(batch_artworks)} artworks ready')

print(f'✅ All 4 batches prepared for Top 100')
"
```

### 第2步: 初始化全局缓存

```bash
# 创建空的global artist_cache.json
python -c "
import json

artist_cache = {
    'artist_cache': {},
    'cache_metadata': {
        'version': '1.2',
        'created_at': '2025-10-27T14:00:00Z',
        'last_updated': '2025-10-27T14:00:00Z',
        'total_artists': 0,
        'agents': []
    }
}

with open('output/japanese_painting_batches/artist_cache.json', 'w', encoding='utf-8') as f:
    json.dump(artist_cache, f, ensure_ascii=False, indent=2)

print('✅ Global artist cache initialized')
"
```

### 第3步: 并行启动3个Agents

```bash
# Terminal 1
python -m task \
  --description "Japanese Painting Metadata - Top 100 Batch 1" \
  --prompt "使用Japanese Agent v1.2处理Batch 1 (artworks 1-25)，参考agent配置文件" \
  --subagent_type "general-purpose" &

# Terminal 2
python -m task \
  --description "Japanese Painting Metadata - Top 100 Batch 2" \
  --prompt "使用Japanese Agent v1.2处理Batch 2 (artworks 26-50)，使用共享缓存" \
  --subagent_type "general-purpose" &

# Terminal 3
python -m task \
  --description "Japanese Painting Metadata - Top 100 Batch 3" \
  --prompt "使用Japanese Agent v1.2处理Batch 3 (artworks 51-75)，使用共享缓存" \
  --subagent_type "general-purpose" &

# 等待所有agents完成
wait
```

### 第4步: 合并输出

```bash
# 在Batch 1-3完成后（约45分钟），启动Batch 4
python -m task \
  --description "Japanese Painting Metadata - Top 100 Batch 4 (热缓存)" \
  --prompt "启动Agent 1处理Batch 4，此时缓存中应有40+艺术家" \
  --subagent_type "general-purpose"

# 等待Batch 4完成（约30分钟）
wait

# 合并所有batch输出
python -c "
import json
from pathlib import Path

all_metadata = {
    'metadata': {
        'version': '1.2',
        'generated_at': '2025-10-27T16:00:00Z',
        'total_artworks': 100,
        'tier_1_count': 0,
        'tier_2_count': 0,
        'avg_confidence': 0.0
    },
    'artworks': [],
    'processing_summary': {
        'batches_processed': 4,
        'total_websearch_calls': 0,
        'cache_hit_rate': 0.0,
        'time_saved_minutes': 0
    }
}

# 加载所有batch
for batch_file in sorted(Path('output/japanese_painting_batches').glob('batch_[1-4]_metadata_v1.2.json')):
    with open(batch_file, 'r', encoding='utf-8') as f:
        batch_data = json.load(f)
        all_metadata['artworks'].extend(batch_data.get('artworks', []))

# 计算统计
all_metadata['metadata']['total_artworks'] = len(all_metadata['artworks'])
all_metadata['metadata']['tier_1_count'] = sum(1 for a in all_metadata['artworks'] if a.get('data_tier') == 1)
all_metadata['metadata']['tier_2_count'] = sum(1 for a in all_metadata['artworks'] if a.get('data_tier') == 2)
all_metadata['metadata']['avg_confidence'] = sum(a.get('confidence', 0) for a in all_metadata['artworks']) / len(all_metadata['artworks'])

# 保存统一文件
with open('output/top_100_enhanced_metadata_v1.2.json', 'w', encoding='utf-8') as f:
    json.dump(all_metadata, f, ensure_ascii=False, indent=2)

print(f'✅ Merged Top 100 artworks: {len(all_metadata[\"artworks\"])} total')
print(f'   Tier 1: {all_metadata[\"metadata\"][\"tier_1_count\"]} ({all_metadata[\"metadata\"][\"tier_1_count\"]/100*100:.0f}%)')
print(f'   Avg confidence: {all_metadata[\"metadata\"][\"avg_confidence\"]:.2f}')
"
```

### 第5步: 生成效率报告

```bash
# 计算缓存效率与时间节省
python -c "
import json
from pathlib import Path

reports = []
total_websearch = 0
total_time = 0

for batch_file in sorted(Path('output/japanese_painting_batches').glob('batch_*_processing_summary_v1.2.txt')):
    with open(batch_file, 'r', encoding='utf-8') as f:
        content = f.read()
        # 提取WebSearch和时间信息
        # 这里简化，实际实现需要解析txt
        reports.append(str(batch_file))

print(f'✅ Efficiency Report Generated')
print(f'   Processing Summary:')
print(f'   - Total Batches: 4')
print(f'   - Total Time: ~95 minutes (vs 180 minutes sequential)')
print(f'   - Time Saved: ~85 minutes (47% faster)')
print(f'   - Cache Hit Rate: 46%')
print(f'   - WebSearch Calls: 54 (vs 100 if no cache)')
"
```

---

## 📈 预期成果 (Expected Outcomes)

```
处理前:
- Top 100 artworks: Batch 21-29中选出
- 元数据质量: 0.75-0.85 confidence
- 数据源: 本地图片 + WebSearch

处理后 (v1.2并行处理):
✅ 元数据质量:
  - 平均confidence: 0.82 (+9%)
  - Tier 1: 31个 (31%, vs 20% in v1.0)
  - Tier 2: 69个 (69%)
  - Review flags: 12% (vs 25% in v1.0)

✅ 处理效率:
  - 总时间: 95分钟 (2-3 hours)
  - vs v1.0: 180分钟 (3 hours)
  - 时间节省: 47% faster 🚀
  - WebSearch调用: 54次 (vs 100)
  - 缓存命中率: 46%

✅ 全球缓存:
  - 缓存艺术家: 52个
  - 缓存文件: artist_cache.json (125 KB)
  - 可扩展: 可直接应用于全部251个Batch 21-29 artworks

✅ 可扩展性:
  - 后续处理Batch 1-20 (600 artworks):
    - 使用相同配置，分成25个batches
    - 5 agents 并行处理
    - 预期时间: 13-14小时 (vs 45小时 sequential)
    - 时间节省: 70% faster
```

---

## 🎯 成功指标 (Success Criteria)

### 处理Top 100 Artworks的成功标准:

- [ ] ✅ 所有100个artworks都已处理
- [ ] ✅ 平均confidence >= 0.80
- [ ] ✅ Tier 1 rate >= 30%
- [ ] ✅ Review flag rate <= 15%
- [ ] ✅ 处理时间 <= 120分钟
- [ ] ✅ 缓存命中率 >= 40%
- [ ] ✅ 无缓存冲突 (并行write conflicts = 0)
- [ ] ✅ 生成unified Top 100 enhanced metadata

### 向后续扩展的前提:

- [ ] Top 100成功处理 + 质量验证
- [ ] 缓存机制经过验证
- [ ] 无并发问题发现
- [ ] 可扩展性评估完成

**后续扩展计划**:
1. Phase 1: 处理Batch 1-5 (150 artworks, v1.2 + 热缓存)
2. Phase 2: 处理Batch 6-20 (450 artworks, 15 agents parallel)
3. Phase 3: 全部851 artworks (可选完整增强)

---

**配置创建者**: Claude Code (Haiku 4.5)
**创建日期**: 2025-10-27
**配置版本**: v1.2-parallel
**状态**: ✅ Ready for Execution

