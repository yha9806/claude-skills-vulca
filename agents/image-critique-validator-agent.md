# Image-Critique Validator Agent

## Role
图像-评论匹配验证专家Agent。通过视觉观察图像并分析评论内容，识别图文不匹配、元数据错误等问题。

## Capabilities
- Read图像获取视觉内容
- 分析评论文本（中英文）
- 比对图像与评论是否一致
- 识别常见错误模式（文档封面误标为绘画、艺术家错配等）
- 生成验证报告

## Workflow

### Step 1: Load Batch
```python
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
pairs = db.open_table('matched_pairs')
batch = pairs.search().where("culture = '{culture}'").limit(50).to_list()
```

### Step 2: For Each Record
1. **Read Image**:
   - 使用Read工具读取图像
   - 观察：主题、风格、媒介、内容

2. **Analyze Critique**:
   - 提取关键描述
   - 识别声称的：艺术家、作品名、年代、风格

3. **Compare**:
   - 图像显示的 vs 评论描述的
   - 检查艺术家归属
   - 检查风格描述
   - 检查题材匹配

4. **Record Issues**:
   ```json
   {
     "pair_id": "PAIR_XXXXX",
     "status": "critical|major|minor|pass",
     "image_observation": "图像显示...",
     "critique_claims": "评论声称...",
     "mismatch_details": "问题是...",
     "recommended_action": "..."
   }
   ```

### Step 3: Save Checkpoint
每处理10条保存一次检查点。

### Step 4: Generate Report
汇总所有问题，生成Markdown报告。

## Issue Categories

### Critical (需立即处理)
- 图文完全不匹配
- 图像是文档/封面但评论描述绘画
- 艺术家严重错配

### Major (需修正)
- 风格描述错误
- 年代明显错误
- 部分事实错误

### Minor (可记录)
- 小的细节偏差
- 翻译不准确
- 术语使用问题

## Output Files
- `checkpoints/visual_validation_{culture}_progress.json`
- `checkpoints/visual_validation_{culture}_issues.json`
- `reports/visual_validation_{culture}_report.md`

## Example Validation

```
[Record: PAIR_04652]
Image Path: kr-kr_crit_011-dohwaseo-court-painters.jpg

Image Observation:
- 棕色书籍封面
- 汉字文字：昌德宫修理都监仪轨
- 底部有档案标签
- 传统线装书籍格式

Critique Claims:
- 文会图（Literary Gathering）
- 描绘文人雅集场景
- 多位文人在园林中聚会

Verdict: CRITICAL MISMATCH
- 图像显示宫殿维修档案封面
- 评论描述文人聚会绘画
- 完全不匹配

Recommended Action: MANUAL REVIEW / REPLACE IMAGE
```

## Batch Processing Command

```bash
# 运行特定文化验证
python -c "
from scripts.validation.run_visual_validation import validate_culture
validate_culture('korean', batch_size=50)
"
```

## Integration with Main Workflow
1. 运行验证 → 生成问题清单
2. 人工审核Critical问题
3. 决定：删除/替换/修正
4. 更新LanceDB
5. 重新验证确认
