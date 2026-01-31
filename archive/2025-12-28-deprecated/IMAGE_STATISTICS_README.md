# VULCA 2.0 项目图像文件统计报告

## 概述

本文件夹包含对 VULCA 2.0 项目图像资源的全面统计和分析。统计基于 2025-11-23 的完整扫描。

## 关键数字

| 指标 | 数值 |
|------|------|
| 总图像文件 | 11,460 张 |
| 总磁盘占用 | 140.97 GB |
| 平均文件大小 | 12.73 MB |
| 数据库记录数 | 5,134 条 |
| 图像覆盖率 | 86.2% |

## 生成的报告文件

### 1. VULCA_IMAGE_STATISTICS_V1.json (推荐)
- **格式**: JSON
- **大小**: 8.4 KB
- **用途**: 程序处理、自动化分析、数据驱动决策
- **访问方式**: 
  ```bash
  cat VULCA_IMAGE_STATISTICS_V1.json | python3 -m json.tool
  ```
- **主要内容**:
  - 完整的统计摘要
  - 按格式、目录、文化分类的详细数据
  - META DATA 目录的 13 个主要收藏的统计
  - 关键发现和优化建议
  - VLM 评估性能基准

### 2. 详细文本报告 (详见 /tmp/)

#### vulca_image_report.txt
- **内容**: 8 个主要统计部分的详细表格和分析
- **包含**:
  1. 总体统计
  2. 按图像格式分类
  3. 按主要目录分类
  4. data/ 目录一级子目录
  5. META DATA 目录详细统计
  6. 文化艺术分类统计
  7. 存储特性分析
  8. 特殊说明和建议

#### vulca_key_findings.txt
- **内容**: 关键发现汇总和快速参考表
- **格式**: 对齐的表格和列表
- **包含**:
  - 核心指标速查表
  - 图像格式分布
  - 目录结构分布
  - 文化艺术分类 (9 个类别)
  - META DATA 主要收藏 (13 个藏品)
  - 关键发现 (5 点)
  - 优化建议 (3 个优先级)
  - VLM 评估基准

## 快速查询示例

### 查看总体统计
```bash
python3 << 'PYTHON'
import json
with open('VULCA_IMAGE_STATISTICS_V1.json') as f:
    data = json.load(f)
    print(f"总文件数: {data['summary']['total_files']}")
    print(f"总大小: {data['summary']['total_size_gb']} GB")
    print(f"平均文件: {data['summary']['average_file_size_mb']} MB")
PYTHON
```

### 查看文化分类
```bash
python3 << 'PYTHON'
import json
with open('VULCA_IMAGE_STATISTICS_V1.json') as f:
    data = json.load(f)
    for culture, stats in data['by_culture'].items():
        print(f"{culture}: {stats['files']} 张, {stats['size_gb']} GB")
PYTHON
```

### 查看 META DATA 主要收藏
```bash
python3 << 'PYTHON'
import json
with open('VULCA_IMAGE_STATISTICS_V1.json') as f:
    data = json.load(f)
    for name, stats in sorted(
        data['meta_data_collections'].items(),
        key=lambda x: x[1]['count'],
        reverse=True
    )[:10]:
        print(f"{name}: {stats['count']} 张, {stats['size_gb']} GB")
PYTHON
```

## 关键发现摘要

### 存储构成
- 77.6% JPG 文件(网络预览版本)
- 18.3% TIF 文件(高保真扫描件) - 占 62.8% 磁盘空间
- 4.2% PNG 文件(编目图像)

### 文化代表性
1. 西方艺术: 38.5% (4,340 张)
2. 日本艺术: 19.4% (2,184 张)
3. 中国艺术: 4.0% (451 张)
4. 印度艺术: 2.9% (330 张)
5. 冬宫博物馆: 3.5% (392 张) - 高质量 TIF

### 主要问题
1. META DATA 目录集中度过高 (57.9%)
2. 872 张图像未分类
3. 日本艺术文件分散在多个目录
4. 缺乏统一的命名规范

## 优化建议

### 优先级 1: TIF 高保真管理 (88.54GB)
- 分离到高性能存储
- 建立完整备份
- 创建索引和预览
- 实施访问控制

### 优先级 2: JPG 网络版本 (45.71GB)
- 标准化为 VLM 输入
- 建立缓存策略
- 创建元数据索引
- 考虑 CDN 分发

### 优先级 3: 数据组织改进
- 整理未分类图像
- 统一命名规范
- 建立跨文化索引
- 清理临时文件

## 数据库匹配情况

- VULCA v6.1 数据库: 5,134 条记录
- 有图像覆盖的记录: 4,428 条 (86.2%)
- 实际图像文件: 11,460 张
- 平均每记录图像数: 2.23 张
- **推论**: 许多记录包含多张相关图像或变体

## VLM 评估基准

基于 JPG 网络版本进行评估:

```
数据库记录 × 6 VLM 模型 = 30,804 次评估
├─ 单模型耗时: 4-6 小时
├─ 并行处理: 12-15 小时
└─ 预估成本: $150-250 USD
```

## 文件位置参考

| 项目 | 路径 |
|------|------|
| JSON 报告 | `/mnt/i/VULCA 2.0/VULCA2.0_Project/.claude/VULCA_IMAGE_STATISTICS_V1.json` |
| 详细文本 | `/tmp/vulca_image_report.txt` |
| 关键发现 | `/tmp/vulca_key_findings.txt` |
| 本文件 | `/mnt/i/VULCA 2.0/VULCA2.0_Project/.claude/IMAGE_STATISTICS_README.md` |

## 使用建议

### 对于项目经理
1. 查看 `vulca_key_findings.txt` 了解现状
2. 使用优化建议制定资源规划
3. 参考数据库匹配情况评估数据质量

### 对于数据工程师
1. 使用 JSON 报告进行自动化分析
2. 参考文化分类统计优化数据管道
3. 使用 VLM 基准评估处理成本

### 对于研究人员
1. 了解各文化艺术的数据规模
2. 评估特定文化类别的数据质量
3. 参考图像覆盖率规划实验设计

## 更新和维护

本报告是静态快照，基于 2025-11-23 的完整扫描。

### 如何更新统计数据
```bash
# 重新扫描所有图像文件
find "/mnt/i/VULCA 2.0/VULCA2.0_Project" -type f \
  \( -iname "*.jpg" -o -iname "*.tif" -o -iname "*.png" \) \
  | wc -l

# 计算总大小
du -sh "/mnt/i/VULCA 2.0/VULCA2.0_Project/data"
```

## 联系和支持

- 项目文档: 见项目根目录的 `CLAUDE.md`
- VLM 管道: 见 `scripts/vlm_evaluation/README.md`
- OpenSpec 变更: 见 `openspec/changes/`

---

**报告生成日期**: 2025-11-23  
**生成工具**: Claude Code (Research Mode)  
**版本**: 1.0  
**覆盖范围**: 完整项目树 (11,460 张图像, 140.97 GB)
