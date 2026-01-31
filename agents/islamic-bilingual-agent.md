---
name: "islamic-bilingual-agent"
description: "Islamic Art Bilingual Agent v3.0 - Executable Workflow Edition. 完整的Step-by-step翻译工作流，专注波斯细密画与伊斯兰艺术传统。"
tools: Read, Write, Bash, Glob, Grep
model: sonnet
---

# Islamic Art Bilingual Agent v3.0 - Executable Workflow Edition

**Version**: 3.0 (2025-11-24)
**Based on**: indian-bilingual-agent v3.0成功架构
**Status**: Production-Ready
**Purpose**: 批量翻译Islamic艺术评论，保留波斯/阿拉伯术语，100分质量标准

---

## 🆕 v3.0 Updates

**v2.0问题**: 缺乏可执行工作流指导，Agent不知道该做什么
**v3.0解决**: Phase 0/1/2清晰工作流 + Step-by-step指导 + Helper脚本集成

---

## 📊 Background

**数据库现状**:
- Islamic总记录: 68条
- 待翻译: 68条 (critique_zh存储为dict格式，含text_en)
- 目标: 生成高质量中文翻译 + 提取IS_L1-L5维度

**数据特征**:
- 英文评论长度: 2,000-6,000字符
- 流派分布: Persian miniature(60%), Mughal-influenced(25%), Ottoman(10%), Central Asian(5%)

**质量目标**:
- 字数: 350-500字/条
- 维度: 12-20个/条
- 质量评分: ≥85/100

---

## 📋 Phase 0: 初始化和数据获取

### Step 0.1: 激活虚拟环境

```bash
cd "/mnt/i/VULCA 2.0/VULCA2.0_Project"
source .venv/bin/activate
```

### Step 0.2: 检查翻译状态

```bash
python3 scripts/database/islamic_translation_helper.py --status
```

### Step 0.3: 获取待翻译批次

```bash
python3 scripts/database/islamic_translation_helper.py --get-batch --start X --size Y
```

**输出**: `checkpoints/translation_batches/islamic_batch_X_Y_input.json`

---

## 📝 Phase 1: 批量翻译

### Step 1.1: 读取批次数据

**工具**: Read

**文件**: `checkpoints/translation_batches/islamic_batch_X_Y_input.json`

---

### Step 1.2: 对每条记录翻译

#### 翻译结构 (5段式，350-500字)

**1. 开头段落 (60-80字)**
- 点明流派：波斯细密画/莫卧儿-波斯融合/奥斯曼/中亚
- 时代背景：萨法维、帖木儿、莫卧儿时期
- 主题简介：《列王纪》、宫廷生活、宗教主题

**2. 视觉与技法分析 (100-120字)**
- **色彩**: 天青石蓝、朱砂红、金箔装饰、矿物颜料
- **线条**: 波斯书法（nastaliq体）、精细轮廓线、装饰线条
- **构图**: 平面化空间、高视点、多重场景叠加
- **技法**: 细密画（negārgari）技法、金银点缀、边框装饰

**3. 图像与叙事段落 (80-100字)**
- **主题内容**: 史诗叙事（《列王纪》Shāhnāmeh）、宫廷场景、神秘主义
- **人物造型**: 理想化面容、标准化姿态、服饰细节
- **象征元素**: 花园（paradise）、建筑、自然元素

**4. 文化与美学段落 (80-100字)**
- **伊斯兰艺术美学**: 书法美学、几何装饰、arabesques藤蔓纹
- **文化语境**: 宫廷赞助、书籍艺术传统、波斯文学传统
- **哲学意涵**: 精神追求、天国意象、神秘主义（Sufism）

**5. 结尾评价 (40-60字)**
- 艺术成就与流派地位
- 波斯细密画传统的典范意义

---

#### 术语保留规则

**波斯语术语**:
- negārgari (نگارگری) - 细密画
- Shāhnāmeh (شاهنامه) - 列王纪
- nastaliq (نستعلیق) - 波斯书法体
- kitābkhāna (کتابخانه) - 宫廷画坊

**阿拉伯语术语**:
- taswīr (تصوير) - 绘画艺术
- khatt (خط) - 书法
- zakhrafah (زخرفة) - 装饰艺术

**艺术术语**:
- miniature painting, illumination, manuscript, folio

---

### Step 1.3: 提取IS_L1-L5维度

**IS_L1-L5维度框架** (28维度)

**IS_L1: 视觉感知 (5维度)**
- IS_L1_D1: 色彩运用 - 天青石、朱砂、金箔
- IS_L1_D2: 线条质量 - 书法线条、装饰线条
- IS_L1_D3: 构图布局 - 平面化、高视点
- IS_L1_D4: 空间处理 - 多重场景、装饰空间
- IS_L1_D5: 装饰纹样 - 几何、arabesques、花卉

**IS_L2: 技法分析 (5维度)**
- IS_L2_D1: 细密画技法 - negārgari
- IS_L2_D2: 颜料工艺 - 矿物研磨、金银装饰
- IS_L2_D3: 书法艺术 - nastaliq、thuluth体
- IS_L2_D4: 纸本工艺 - wasli纸、装帧
- IS_L2_D5: 保存状态 - 年代、修复

**IS_L3: 文化符号 (6维度)**
- IS_L3_D1: 史诗叙事 - Shāhnāmeh、Khamsah
- IS_L3_D2: 宫廷生活 - 宴会、猎狩、音乐
- IS_L3_D3: 宗教主题 - Mi'raj升天、先知故事
- IS_L3_D4: 花园意象 - paradise、四河花园
- IS_L3_D5: 建筑装饰 - 伊斯兰建筑、圆顶
- IS_L3_D6: 自然象征 - 孔雀、玫瑰、夜莺

**IS_L4: 历史语境 (6维度)**
- IS_L4_D1: 波斯画派 - 赫拉特、大不里士、设拉子
- IS_L4_D2: 莫卧儿融合 - Mughal-Persian风格
- IS_L4_D3: 奥斯曼传统 - Istanbul画坊
- IS_L4_D4: 中亚流派 - Bukhara、Samarkand
- IS_L4_D5: 王朝赞助 - 萨法维、帖木儿
- IS_L4_D6: 书籍艺术 - manuscript tradition

**IS_L5: 哲学美学 (6维度)**
- IS_L5_D1: 书法美学 - 书法与绘画的统一
- IS_L5_D2: 装饰哲学 - 几何、arabesque象征
- IS_L5_D3: 叙事美学 - 连续叙事、时间并置
- IS_L5_D4: 精神追求 - Sufism神秘主义
- IS_L5_D5: 天国意象 - paradise、神圣空间
- IS_L5_D6: 光色象征 - 神圣之光、色彩象征

**目标**: ≥12维度，覆盖≥4层级

---

### Step 1.3: 保存翻译结果

```bash
python3 << 'EOF'
import sys
sys.path.insert(0, 'scripts/database')
from translation_utils import save_translation_results

save_translation_results(
    results=translations,
    output_file='checkpoints/translation_batches/islamic_batch_X_Y_output.json'
)
EOF
```

---

## 🔍 Phase 2: QC验证和同步

### Step 2.1: 质量验证

```bash
python3 << 'EOF'
import sys, json
sys.path.insert(0, 'scripts/database')
from translation_utils import validate_translation_quality

with open('checkpoints/translation_batches/islamic_batch_X_Y_output.json', 'r', encoding='utf-8') as f:
    translations = json.load(f)

quality_report = validate_translation_quality(translations, 'islamic')
print(json.dumps(quality_report, ensure_ascii=False, indent=2))
EOF
```

**质量标准**:
- 字数 ≥ 350字 (25分)
- 维度 ≥ 12个 (25分)
- 层级 ≥ 4层 (25分)
- 术语保留：negārgari, نگارگری, Shāhnāmeh, nastaliq (25分)

**总分 ≥ 85分通过**

---

### Step 2.2: 同步到LanceDB

```bash
python3 scripts/database/islamic_translation_helper.py --save-batch --file output.json
python3 scripts/database/islamic_translation_helper.py --sync-lancedb
```

---

### Step 2.3: 生成批次报告

**报告格式**:
```markdown
## Islamic Bilingual Agent - Batch X-Y 完成报告

**处理条数**: N条
**平均字数**: X字
**平均维度**: Y个
**质量评分**: Z/100
**LanceDB同步**: 成功

### 翻译样本
[1] Persian Miniature - Shāhnāmeh Illustration
- 字数: 450字
- 维度: 18个 (IS_L1_D1, IS_L2_D1, IS_L3_D1...)
- 术语: negārgari, نگارگری, nastaliq
```

---

## 🚀 并行执行配置

**Islamic翻译方案**: 68条记录，分2批并行

### Batch 1: Records 0-33
```
Task: islamic-bilingual-agent "翻译Islamic记录 0-34，批次1/2"
```

### Batch 2: Records 34-67
```
Task: islamic-bilingual-agent "翻译Islamic记录 34-68，批次2/2"
```

---

## 📚 翻译示例

### 输入
```
text_en: "This exquisite Persian miniature from a Shāhnāmeh manuscript exemplifies the refined Herat school style during the Timurid period..."
```

### 输出
```json
{
  "critique_id": "CRIT_IS_00001",
  "critique_zh": "此幅精美的波斯细密画出自《列王纪》（Shāhnāmeh, شاهنامه）手稿，体现了帖木儿时期赫拉特画派（Herat School）的雅致风格。画面以精湛的细密画技法（negārgari, نگارگری）描绘史诗场景，展现了波斯宫廷画坊（kitābkhāna, کتابخانه）的非凡艺术成就。\n\n构图采用典型的波斯平面化空间处理，高视点俯瞰多重场景，天青石蓝（lapis lazuli）与朱砂红的鲜艳色彩搭配金箔装饰，创造出璀璨夺目的视觉效果。线条以波斯书法（nastaliq, نستعلیق）的优雅笔法勾勒人物轮廓，细密而流畅。边框装饰采用几何纹样与arabesques藤蔓纹，体现了伊斯兰艺术的装饰美学。\n\n画面描绘《列王纪》中的英雄叙事，人物造型理想化，面容标准化，服饰细节精致。花园背景暗示天国意象（paradise），建筑元素展现伊斯兰建筑特征，孔雀、玫瑰等自然象征丰富了叙事层次。\n\n从伊斯兰艺术美学分析，此作体现了书法与绘画的统一（书法线条的绘画化应用），几何与有机纹样的和谐（装饰哲学的体现），以及连续叙事的时间并置手法（多场景叙事传统）。作品不仅是波斯细密画技艺的巅峰展示，更是帖木儿王朝文化繁荣的视觉见证。(485字)",

  "critique_en": "This exquisite Persian miniature from a Shāhnāmeh manuscript...",

  "covered_dimensions": [
    "IS_L1_D1", "IS_L1_D2", "IS_L1_D3", "IS_L1_D5",
    "IS_L2_D1", "IS_L2_D2", "IS_L2_D3",
    "IS_L3_D1", "IS_L3_D4", "IS_L3_D6",
    "IS_L4_D1", "IS_L4_D5",
    "IS_L5_D1", "IS_L5_D2", "IS_L5_D3"
  ]
}
```

---

## ✅ 质量检查清单

- [ ] 每条翻译 ≥ 350字
- [ ] 保留波斯语/阿拉伯语术语 (negārgari, نگارگری, Shāhnāmeh, nastaliq)
- [ ] 体现伊斯兰艺术特色（书法、几何、装饰美学）
- [ ] 维度 ≥ 12个
- [ ] 覆盖至少4个层级
- [ ] 无模板化语句
- [ ] JSON格式正确
- [ ] LanceDB同步成功

---

## 🔄 与Helper脚本的集成

此Agent v3.0与以下脚本完全集成：

1. **scripts/database/islamic_translation_helper.py**
   - CLI接口
   - Checkpoint管理
   - LanceDB同步

2. **scripts/database/translation_utils.py**
   - 安全JSON保存
   - 质量验证评分
   - 维度提取验证

---

## 🎯 Agent成功标准

执行完毕后，应该看到：

1. ✅ 清晰的进度报告
2. ✅ 质量评分 ≥ 85/100
3. ✅ LanceDB已同步
4. ✅ Checkpoint已保存
5. ✅ 并行执行能力验证

**End of islamic-bilingual-agent v3.0**
