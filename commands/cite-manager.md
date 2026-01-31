# /cite-manager - VULCA 引用管理 Skill v3.3

## 概述

验证论文引用的完整性和准确性。**只信任官方来源，CrossRef 仅作为差异信号**。

## 触发条件

```
/cite-manager                           # 验证当前paper目录
/cite-manager paper1                    # 验证Paper 1 (Framework)
/cite-manager paper2                    # 验证Paper 2 (VULCA-Bench)
/cite-manager --fetch kim2024prometheus # 获取指定引用的官方BibTeX
/cite-manager --batch                   # 批量获取官方BibTeX
```

## ⚠️ 核心原则 (v3.0 - 2026-01-31)

### CrossRef 验证的根本局限

**CrossRef 只能用于检测差异，不能用于验证正确性！**

```
┌─────────────────────────────────────────────────────────────┐
│ CrossRef 报告差异 → 有用信号，需要验证                       │
│ CrossRef 报告一致 → ⚠️ 不代表正确！双方可能都错              │
└─────────────────────────────────────────────────────────────┘
```

**已知案例**：`goyal2017vqa`
- CrossRef: pages=6325-6334 (错误)
- 本地 bib: pages=6325-6334 (错误，与CrossRef一致)
- **CVF 官方**: pages=6904-6913 (正确)

当 CrossRef 和本地一致时，自动化验证**无法检测错误**。

### 验证优先级

| 优先级 | 来源 | 角色 | 方法 |
|--------|------|------|------|
| **1** | 官方出版商 | **唯一权威** | WebFetch / Playwright |
| **2** | CrossRef | 差异信号源 | API 自动检测 |
| ~~3~~ | ~~CrossRef 一致~~ | ~~不可信~~ | - |

### 官方来源 (v3.1 更新 - 2026-01-31)

⚠️ **重要教训**: CVF OpenAccess 的页码可能是内部编号，与 IEEE Xplore 官方页码不同！

| 会议/期刊 | 官方出版商 | 备选来源 | 获取方法 |
|-----------|------------|----------|----------|
| **CVPR/ICCV/WACV** | **IEEE Xplore** ⭐ | DBLP, CVF OpenAccess | WebFetch ieeexplore.ieee.org |
| ECCV | Springer | DBLP | WebFetch link.springer.com |
| ACL/EMNLP/NAACL | ACL Anthology ⭐ | DBLP | WebFetch `.bib` 后缀 |
| NeurIPS | NeurIPS Proceedings | DBLP | **Playwright** |
| ICML | PMLR | DBLP | WebFetch proceedings.mlr.press |
| AAAI | AAAI Press | DBLP | WebFetch |

### 无 DOI 论文主动验证 (v3.3 新增)

**问题背景**：没有 DOI 的 IEEE/CVF 论文无法触发 CrossRef 验证，导致**页码错误无法被检测**。

**解决方案**：使用 [OpenAlex API](https://openalex.org/) 按标题搜索论文，获取官方元数据进行比对。

**检测逻辑**：
```
条目无 DOI + booktitle 含 CVPR/ICCV/WACV/IEEE/ACL/EMNLP/NAACL + 有 pages 字段
    ↓
OpenAlex 按标题搜索 (>70% 相似度匹配)
    ↓
比对 pages 字段
    ↓
发现差异 → ❌ PAGES MISMATCH 错误
页码匹配 → 💡 建议添加 DOI
未找到   → ⚠️ 手动验证警告
```

### 新发表论文验证 (v3.4 新增 - 2026-01-31)

**问题背景**：新发表的论文（如 ACL 2025）可能尚未被 CrossRef 完全收录，导致验证被跳过。

**解决方案**：对于有官方 URL 的条目，主动使用 WebFetch 获取官方 BibTeX 进行比对。

**检测逻辑**：
```
条目 URL 含 aclanthology.org/YYYY.*
    ↓
WebFetch({url}.bib) 获取官方 BibTeX
    ↓
比对所有字段（author, pages, year, booktitle）
    ↓
发现差异 → ❌ 报告具体差异
全部匹配 → ✅ 验证通过
```

**示例输出**：
```
✅ VERIFIED (ACL Anthology): 'zhang2024ciibench' matches official BibTeX.
   21 authors, pages=14369--14402, year=2025

⚠️ NEW PAPER (no CrossRef): 'yu2025seeing' - verify manually at ACL Anthology.
   → https://aclanthology.org/2025.winlp-main.1.bib
```

**示例输出**：
```
❌ PAGES MISMATCH (OpenAlex): 'achlioptas2021artemis' local pages=11569--11579 vs OpenAlex=11564-11574.
   OpenAlex DOI: 10.1109/CVPR46437.2021.01140.
   → Verify at IEEE Xplore and update if OpenAlex is correct.

💡 ADD DOI: 'smith2022example' verified via OpenAlex (pages match).
   Consider adding doi={10.1109/CVPR52688.2022.00123}
```

### 官方源完整性检查 (v3.2 新增)

**自动检测并警告缺失的推荐字段**：

| 官方源 | 检测方式 | 推荐字段 |
|--------|----------|----------|
| ACL Anthology | URL含 `aclanthology.org` | pages, address, doi |
| IEEE Xplore | URL含 `ieeexplore.ieee.org` 或 booktitle含 CVPR/ICCV | pages, doi |
| Springer | URL含 `springer.com` 或 booktitle含 ECCV | pages, doi |
| NeurIPS | URL含 `proceedings.neurips.cc` | pages |

**示例警告**：
```
⚠️ INCOMPLETE (Acl Anthology): Missing recommended fields ['pages', 'address', 'doi'] for nayak2024culturalvqa.
   → Fetch official BibTeX: https://aclanthology.org/2024.emnlp-main.329.bib
```

### 验证交叉检查策略 (v3.1)

对于**关键引用**，建议进行多源验证：

```
┌─────────────────────────────────────────────────────────────┐
│ IEEE 会议 (CVPR/ICCV/WACV):                                 │
│   1. IEEE Xplore (官方出版) ← 最终权威                      │
│   2. DBLP (学术数据库) ← 交叉验证                           │
│   3. CVF OpenAccess ← 免费PDF，页码可能不同                 │
└─────────────────────────────────────────────────────────────┘
```

**已知页码差异案例**:
- `goyal2017vqa`: IEEE=6325-6334, CVF=6904-6913 → **IEEE 正确**

## 新工作流程 (v3.0)

```
┌────────────────────────────────────────────────────────────────┐
│ Step 1: 快速审核                                               │
│   python checkpoints/full_bib_audit.py                         │
│   → CrossRef 差异 (仅作为信号)                                 │
│   → Citation key 不匹配                                        │
│   → Entry type 检测                                            │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│ Step 2: 生成官方获取任务                                       │
│   python checkpoints/official_bibtex_fetcher.py                │
│   → 识别需要官方验证的条目                                     │
│   → 分类: WebFetch 可获取 vs 需要 Playwright                   │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│ Step 3: 获取官方 BibTeX                                        │
│                                                                │
│   ACL/Springer → WebFetch                                      │
│     WebFetch("https://aclanthology.org/2023.acl-long.1.bib",   │
│              "返回完整BibTeX内容")                              │
│                                                                │
│   CVF/NeurIPS → Playwright MCP                                 │
│     mcp__playwright__browser_navigate(url)                     │
│     mcp__playwright__browser_snapshot()                        │
│     → 找到 BibTeX 内容                                         │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│ Step 4: 比对并缓存                                             │
│   - 官方 BibTeX 缓存到 bibtex_official_cache/                  │
│   - 与本地 bib 比对，报告差异                                  │
│   - 用户确认后修复                                             │
└────────────────────────────────────────────────────────────────┘
```

## 缓存结构

```
experiments/checkpoints/bibtex_official_cache/
├── {citation_key}.bib           # 官方 BibTeX
├── {citation_key}.meta.json     # 元数据
├── pending_fetch_tasks.json     # 待获取任务
└── fetch_log.json               # 获取日志
```

## WebFetch 获取示例

### ACL Anthology (直接获取 .bib)

```
WebFetch("https://aclanthology.org/2023.acl-long.1.bib",
         "返回完整的 BibTeX 条目内容")
```

### Springer (Citation Export API)

```
WebFetch("https://citation-needed.springer.com/v2/references/10.1007/978-3-031-xxxxx?format=bibtex",
         "返回 BibTeX 格式的引用")
```

## Playwright 获取示例

### CVF OpenAccess

```python
# 1. 导航到论文页面
mcp__playwright__browser_navigate(
    url="https://openaccess.thecvf.com/content/CVPR2024/html/Liu_xxx_CVPR_2024_paper.html"
)

# 2. 获取页面快照
mcp__playwright__browser_snapshot()

# 3. 在快照中找到 BibTeX (通常在页面底部)
# 格式: @InProceedings{Author_2024_CVPR, ...}

# 4. 缓存结果
```

### NeurIPS

```python
# 1. 导航到论文页面
mcp__playwright__browser_navigate(
    url="https://proceedings.neurips.cc/paper/2023/hash/xxx"
)

# 2. 获取快照，找到 "BibTeX" 链接
mcp__playwright__browser_snapshot()

# 3. 点击 BibTeX 链接
mcp__playwright__browser_click(ref="bibtex_link_ref")

# 4. 获取 BibTeX 内容
```

## 已知页码冲突案例 (v3.1 更新)

### IEEE 会议页码 (IEEE Xplore vs CVF OpenAccess)

| Entry | IEEE Xplore | CVF OpenAccess | 正确值 |
|-------|-------------|----------------|--------|
| `goyal2017vqa` | **6325-6334** ✅ | 6904-6913 | IEEE |

**说明**: CVF OpenAccess 页码可能是 PDF 内部页码，IEEE Xplore 是官方出版页码。

### CrossRef 已知错误案例

| Entry | CrossRef | Official | 状态 |
|-------|----------|----------|------|
| `liu2024llava` | 26286-26296 | **26296-26306** (CVF) | CrossRef 独错 |
| `liu2024mmbench` | year=2025 | **year=2024** (Springer) | CrossRef 独错 |

### ⚠️ 已修正的误判案例 (2026-01-31)

以下案例之前被错误标记为"CrossRef 独错"，实际上 **CrossRef 是正确的**：

| Entry | CrossRef (正确) | CVF OpenAccess (错误) | 说明 |
|-------|-----------------|----------------------|------|
| `achlioptas2021artemis` | **11564-11574** ✅ | 11569-11579 | CVF 是 PDF 内部页码 |
| `mathew2021docvqa` | **2199-2208** ✅ | 2200-2209 | CVF 是 PDF 内部页码 |

**教训**: 对于 IEEE 会议 (CVPR/ICCV/WACV)，**必须以 IEEE Xplore 为准**，不能信任 CVF OpenAccess 的页码。CrossRef 的 IEEE 会议数据通常来源于 IEEE，是可靠的。

## 快速命令

```bash
# 完整审核
cd "/mnt/i/VULCA 2.0/VULCA2.0_Project/experiments"
source ../.venv/bin/activate
python checkpoints/full_bib_audit.py

# 生成官方获取任务
python checkpoints/official_bibtex_fetcher.py

# 查看待获取任务
cat checkpoints/bibtex_official_cache/pending_fetch_tasks.json | python -m json.tool | head -50
```

## 输出文件

| 文件 | 用途 |
|------|------|
| `bibtex_diff_report.md` | 差异报告 (人类可读) |
| `bibtex_audit_log.json` | 审计日志 (含 CrossRef 验证记录) |
| `bibtex_official_cache/` | 官方 BibTeX 缓存 |
| `pending_fetch_tasks.json` | 待获取任务列表 |
