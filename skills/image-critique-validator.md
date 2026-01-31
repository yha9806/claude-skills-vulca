# Image-Critique Validator Skill

## Description
全量数据质量验证Skill。验证图像-评论匹配、元数据一致性、内容质量等问题。
适用于所有参与实验的数据（matched_pairs 6,806条）。

## Trigger
- `/validate-all` - 验证全部数据
- `/validate-culture <culture>` - 验证特定文化
- `/validate-sample <n>` - 随机抽样验证n条
- `/validate-issues` - 查看已发现问题

## Validation Categories

### 1. Image-Critique Matching (ICM)
- 图像内容与评论描述是否匹配
- 艺术风格描述准确性
- 主题/题材一致性

### 2. Metadata Consistency (MDC)
- 艺术家姓名与图像/评论一致
- 作品标题匹配
- 年代/时期准确

### 3. Content Quality (CQ)
- 中文评论 ≥150字符
- 英文评论 ≥100词
- 维度覆盖 ≥70%

### 4. File Integrity (FI)
- 图像文件存在
- optimized_path可用
- 无重复pair_id

## Output Format
```json
{
  "validation_id": "VAL_YYYYMMDD_HHMMSS",
  "total_checked": 6806,
  "issues_found": [
    {
      "pair_id": "PAIR_XXXXX",
      "culture": "korean",
      "issue_type": "ICM",
      "severity": "critical|major|minor",
      "description": "图像显示宫殿档案封面，评论描述文人雅集画",
      "current_values": {...},
      "suggested_action": "lower_far|delete|manual_review"
    }
  ],
  "summary": {
    "critical": 0,
    "major": 0,
    "minor": 0,
    "pass": 0
  }
}
```

## Execution Steps

### Step 1: Load Data
```python
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')
all_data = pairs.search().limit(10000).to_list()
```

### Step 2: Batch Validation
- 每批50条
- 对每条记录:
  1. Read图像 → 获取视觉内容
  2. 分析critique_zh/critique_en
  3. 比对图像vs评论
  4. 检查元数据一致性
  5. 记录问题

### Step 3: Generate Report
- 按严重程度分类
- 按文化分组
- 导出问题清单

## Issue Severity Levels

| Level | Description | Action |
|-------|-------------|--------|
| **critical** | 图文完全不匹配 | 删除或重写 |
| **major** | 部分信息错误 | 修正FAR评分 |
| **minor** | 小问题可接受 | 记录但不影响 |

## Checkpoints
- `checkpoints/validation_progress.json` - 进度记录
- `checkpoints/validation_issues.json` - 问题清单
- `checkpoints/validation_report.md` - 最终报告

## Usage Example
```
User: /validate-culture korean
Agent: 开始验证Korean文化数据 (108条)...
       已检查: 50/108
       发现问题: 2 critical, 1 major
       ...
       验证完成！报告已保存。
```
