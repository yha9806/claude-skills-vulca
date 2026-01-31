# Complete Bilingual L1-L5 Coverage Orchestrator

执行完整的双语+L1-L5修复任务，支持分阶段并行执行。

---

## 使用方式

```
/complete-bilingual [phase] [options]
```

## 阶段定义

| Phase | 名称 | 任务 | Agent数量 |
|-------|------|------|-----------|
| 0 | 准备 | 备份数据、检查状态 | - |
| 1 | P0紧急 | Indian/Islamic/Hermitage | 7并行 |
| 2 | Mural | 壁画双语+MU维度 | 3并行 |
| 3 | 大规模英译 | Chinese/Japanese | 7并行 |
| 4 | 验证 | 质量检查、同步 | - |

---

## Phase 0: 准备工作

```bash
# 备份LanceDB
cp -r /home/yhryzy/vulca_lancedb /home/yhryzy/vulca_lancedb.bak.$(date +%Y%m%d)

# 检查当前状态
source .venv/bin/activate
python3 -c "
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
mp = db.open_table('matched_pairs').to_pandas()
print(f'Total: {len(mp)}')
print(f'Has EN: {(mp.critique_en.notna() & (mp.critique_en != \"\"")).sum()}')
print(f'Has ZH: {len(mp) - mp.critique_zh.str.startswith(\"{\").sum()}')
"
```

---

## Phase 1: P0紧急修复 (并行启动7个Agent)

### 执行命令

同时启动以下Task（使用Task工具并行）:

```
# Indian (4 agents)
Task: indian-bilingual-agent "batch 1: --start 0 --size 30"
Task: indian-bilingual-agent "batch 2: --start 30 --size 30"
Task: indian-bilingual-agent "batch 3: --start 60 --size 30"
Task: indian-bilingual-agent "batch 4: --start 90 --size 29"

# Islamic (2 agents)
Task: islamic-bilingual-agent "batch 1: --start 0 --size 34"
Task: islamic-bilingual-agent "batch 2: --start 34 --size 34"

# Hermitage (1 agent - dimension extraction)
Task: hermitage-dimension-agent "extract all 91 records"
```

### 预期结果
- Indian: 119条 → 双语+IN_L1-L5
- Islamic: 68条 → 双语+IS_L1-L5
- Hermitage: 91条 → WS_L1-L5 dimensions

---

## Phase 2: Mural升级 (并行启动3个Agent)

### 执行命令

```
# Mural (3 agents)
Task: mural-bilingual-agent "补充中文: 19条"
Task: mural-bilingual-agent "英译 batch 1: --start 0 --size 70"
Task: mural-bilingual-agent "英译 batch 2: --start 70 --size 69"
```

### 预期结果
- Mural: 139条 → 双语+MU_L1-L5

---

## Phase 3: 大规模英译 (并行启动7个Agent)

### 执行命令

```
# Chinese (5 agents)
Task: chinese-to-english-agent "batch 1: --start 0 --size 520"
Task: chinese-to-english-agent "batch 2: --start 520 --size 520"
Task: chinese-to-english-agent "batch 3: --start 1040 --size 520"
Task: chinese-to-english-agent "batch 4: --start 1560 --size 520"
Task: chinese-to-english-agent "batch 5: --start 2080 --size 517"

# Japanese (2 agents)
Task: japanese-to-english-agent "batch 1: --start 0 --size 82"
Task: japanese-to-english-agent "batch 2: --start 82 --size 81"
```

### 预期结果
- Chinese: 2,597条 → +critique_en
- Japanese: 163条 → +critique_en

---

## Phase 4: 验证与同步

### 验证脚本

```python
# 运行质量验证
source .venv/bin/activate
python3 << 'EOF'
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
mp = db.open_table('matched_pairs').to_pandas()

# 双语检查
has_zh = len(mp) - mp.critique_zh.str.startswith('{').sum()
has_en = (mp.critique_en.notna() & (mp.critique_en != '')).sum()

# 维度检查
import json
has_dims = 0
for _, row in mp.iterrows():
    dims = row.get('covered_dimensions', '')
    if dims:
        try:
            d = json.loads(dims) if isinstance(dims, str) else dims
            if d and len(d) >= 12:
                has_dims += 1
        except:
            pass

print(f"双语完整: {min(has_zh, has_en)}/{len(mp)} ({min(has_zh, has_en)/len(mp)*100:.1f}%)")
print(f"L1-L5完整: {has_dims}/{len(mp)} ({has_dims/len(mp)*100:.1f}%)")
EOF
```

### 成功标准

- [ ] 双语完整率 ≥ 99%
- [ ] L1-L5覆盖率 = 100%
- [ ] 质量评分 ≥ 85

---

## 快速执行模式

### 执行全部Phase

```
/complete-bilingual all
```

这将按顺序执行Phase 0-4，并在每个Phase完成后自动进入下一个。

### 执行特定Phase

```
/complete-bilingual 1        # 只执行Phase 1
/complete-bilingual 3        # 只执行Phase 3
```

### 执行特定文化

```
/complete-bilingual indian   # 只处理Indian
/complete-bilingual chinese  # 只处理Chinese英译
```

---

## 进度跟踪

每个Agent完成后会输出报告，格式如下:

```
## [Agent Name] Batch N 完成报告

| 指标 | 值 |
|------|-----|
| 处理条数 | X 条 |
| 成功率 | Y% |
| 平均字数 | Z 字/words |
| 平均维度 | W 个 |

### 样本
[1] **作品名称**
翻译内容摘要...
```

---

## 错误处理

如果某个Agent失败:

1. 检查checkpoint文件是否存在
2. 从checkpoint恢复继续执行
3. 使用`--resume`参数重新启动Agent

```bash
# 恢复中断的翻译
python3 scripts/database/XXX_helper.py --resume --checkpoint checkpoints/XXX.json
```

---

## 预计时间

| Phase | 任务量 | 预计时间 |
|-------|--------|----------|
| 0 | 准备 | 5分钟 |
| 1 | 278条 | 45分钟 |
| 2 | 139条 | 35分钟 |
| 3 | 2,760条 | 90分钟 |
| 4 | 验证 | 10分钟 |
| **总计** | **3,177条** | **~3小时** |

*注: 并行执行可显著缩短时间*
