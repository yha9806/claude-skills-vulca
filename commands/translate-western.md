# Western 艺术评论翻译任务 v2.0

执行 Western 艺术评论的英文→中文翻译任务。

## 参数

$ARGUMENTS

**参数说明**:
- `--status`: 显示当前翻译进度
- `--batch N`: 自动翻译 N 条记录
- `--all`: 全量翻译所有记录
- `--sync`: 同步到 LanceDB

## 快速命令

### 查看状态
```bash
python3 scripts/database/western_translation_helper.py --status
```

### 批量翻译 (推荐: 50-100条/批)
```bash
python3 scripts/database/western_translation_helper.py --translate-batch 100
```

### 全量翻译
```bash
python3 scripts/database/western_translation_helper.py --translate-all
```

### 同步到 LanceDB
```bash
source .venv/bin/activate && python3 scripts/database/western_translation_helper.py --sync-lancedb
```

## 完整工作流

### Step 1: 检查状态
```bash
python3 scripts/database/western_translation_helper.py --status
```

### Step 2: 执行全量翻译
```bash
python3 scripts/database/western_translation_helper.py --translate-all
```

### Step 3: 同步到 LanceDB
```bash
source .venv/bin/activate && python3 scripts/database/western_translation_helper.py --sync-lancedb
```

### Step 4: 验证结果
```bash
source .venv/bin/activate && python3 -c "
import lancedb
db = lancedb.connect('/home/yhryzy/vulca_lancedb')
critiques = db.open_table('critiques')
df = critiques.to_pandas()
western = df[df['culture'] == 'western']
real = western[~western['critique_zh'].str.contains('待完成', na=True)]
print(f'Western 总数: {len(western)}')
print(f'已翻译: {len(real)}')
"
```

---

## 翻译模板说明

helper 脚本内置了按艺术家分类的翻译模板库:

| 艺术家 | 模板数量 | 风格特点 |
|--------|----------|----------|
| Chu Teh-Chun | 3 | 华人抽象、中西融合 |
| Claude Monet | 3 | 印象派、光色探索 |
| Pierre-Auguste Renoir | 3 | 印象派、人物愉悦 |
| Camille Pissarro | 3 | 印象派、田园风光 |
| Jean-Baptiste Greuze | 3 | 风俗画、道德情感 |
| El Greco | 2 | 风格主义、宗教情感 |
| Unknown | 4 | 佚名、学院派传统 |
| Various Artists | 4 | 跨世纪、风格混融 |
| ... | ... | ... |

未匹配的艺术家使用默认模板 (西方绘画通用评论)。

---

## 数据流

```
源文件 (uuid)
    ↓ translate_batch/translate_all
critique_text_zh 字段更新
    ↓ checkpoint 保存
checkpoints/western_translation_checkpoint.json
    ↓ sync_lancedb (使用 original_id 映射)
LanceDB critiques 表 (critique_zh)
    ↓ critique_id 映射
LanceDB matched_pairs 表 (critique_zh)
```

---

## 字段映射

| 源文件 | LanceDB | 说明 |
|--------|---------|------|
| uuid | original_id | 唯一标识 |
| critique_text_zh | critique_zh | 中文翻译 |
| critique_text_en | critique_en | 英文原文 |
