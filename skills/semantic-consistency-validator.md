# Semantic Consistency Validator Skill

论文语义一致性验证Skill，用于检测描述性文本与实际数据之间的不一致。

## 触发条件

当用户请求审查论文一致性、检查语义一致性、或验证模型列表时触发。

## 审查维度

### 1. 模型列表一致性 (Critical)
- 论文声称的VLM数量 vs Table实际行数
- experiments.tex模型列表 vs JSON数据中的模型
- 模型名称规范化映射验证

**验证来源**:
- `config/model_name_mapping.json` - 模型名称标准化
- `results/*.json` - 实际模型数据

### 2. 术语统一性 (High)
- 同一概念使用的不同表述
- 连字符使用一致性 (e.g., "cultural-fact" vs "cultural fact")
- 缩写与全称使用一致性

**常见术语对**:
- cultural-fact accuracy / cultural fact accuracy / cultural fact verification
- link-only / link only
- L1-L5 / L1--L5 / Layer 1-5

### 3. 数量一致性 (High)
- 声称的数据集大小 vs 实际记录数
- 文化分布声称 vs 实际分布
- 百分比声称 vs 计算验证

**验证来源**:
- LanceDB: `/home/yhryzy/vulca_lancedb`
- `data_export/*.json` - 数据导出清单

### 4. 交叉引用一致性 (Medium)
- Table行数 vs 论文声称数量
- Figure描述 vs 实际数据
- Appendix引用 vs 实际内容

### 5. 方法论-数据匹配 (Medium)
- 描述的实验设置 vs 实际执行
- 阈值声称 vs 代码实现
- 评估协议描述 vs 实际结果

## 审查流程

### Phase 1: 模型列表审查

```python
# 1. 从experiments.tex提取模型列表
claimed_models = extract_models_from_tex(experiments_tex)

# 2. 从JSON数据提取实际模型
actual_models = extract_models_from_json([
    'vlm_5dim_breakdown.json',
    'robustness_matrix.json'
])

# 3. 交叉验证
missing = actual_models - claimed_models  # 数据有但未声称
phantom = claimed_models - actual_models  # 声称但数据没有
```

### Phase 2: 术语统一性审查

```bash
# 搜索不一致术语
grep -n "cultural fact" main.tex      # 无连字符
grep -n "cultural-fact" main.tex      # 有连字符
grep -n "cultural fact verification" main.tex
grep -n "cultural-fact accuracy" main.tex
```

### Phase 3: 数量一致性审查

```python
# 1. LanceDB验证
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')

# 2. 文化分布验证
actual_dist = pairs.search().to_pandas()['culture'].value_counts()

# 3. 对比论文声称
claimed_dist = {
    'western': 4270,
    'chinese': 1854,
    ...
}
```

### Phase 4: 生成报告

```markdown
# Semantic Consistency Validation Report

## Summary
| 检查项 | 状态 | 发现问题 |
|--------|------|----------|
| 模型列表一致性 | ✅/❌ | N |
| 术语统一性 | ✅/❌ | N |
| 数量一致性 | ✅/❌ | N |
| 交叉引用一致性 | ✅/❌ | N |

## 详细问题

### Critical Issues
1. [C001] 模型列表不匹配
   - 声称: 15 VLMs
   - Table 3: 14行
   - 缺失: GPT-4o

### High Issues
1. [H001] 术语不一致
   - "cultural fact accuracy" (L45, L78)
   - "cultural-fact accuracy" (L112, L256)
   - 建议: 统一使用 "cultural-fact accuracy"

## 修复建议
...
```

## 检查清单

### 模型一致性
- [ ] experiments.tex模型列表 = Table 3行数
- [ ] 所有模型在JSON数据中存在
- [ ] 模型名称使用规范化格式

### 术语一致性
- [ ] 无混用连字符/无连字符术语
- [ ] 缩写首次出现时有解释
- [ ] 层级标记一致 (L1-L5)

### 数量一致性
- [ ] 数据集大小声称 = LanceDB记录数
- [ ] 文化分布百分比计算正确
- [ ] 质量阈值与代码一致

### 交叉引用一致性
- [ ] Table行数与文本声称匹配
- [ ] Figure描述与实际数据匹配
- [ ] Appendix引用存在

## 与其他Skills的关系

| Skill | 覆盖范围 | 互补关系 |
|-------|----------|----------|
| paper-audit | @SOURCE注释的数值验证 | 本skill补充无注释内容 |
| reference-validator | BibTeX真实性 | 独立维度 |
| 本skill | 语义一致性 | 填补审计盲区 |

## 输出

保存报告到:
`experiments/results/audit_reports/semantic_consistency_{paper}_{date}.md`
