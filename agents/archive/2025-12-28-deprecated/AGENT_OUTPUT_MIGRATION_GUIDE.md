# Agent Output Migration Guide: v3.0 → v3.1

**Created**: 2025-11-22
**Schema Reference**: `specs/unified_critique_schema_v3.1.json`
**Contract Tests**: `tests/contract/test_agent_output_schema.py`

---

## Overview

This guide documents the migration from nested output format (v3.0) to flat top-level format (v3.1) for all VULCA cultural agents.

## Key Changes Summary

| Aspect | v3.0 (Old) | v3.1 (New) |
|--------|------------|------------|
| `culture` | Missing | Required at top level |
| `culture_id` | Nested in `artwork.culture_id` | Required at top level |
| `filepath` | Nested in `artwork.image_path` | Required at top level (Unix format) |
| `critique_zh` | Nested in `critique.text_cn` | Required at top level |
| `quality_score` | Nested in `metadata.quality_score` | Required at top level |
| Path format | Windows (`I:\\...`) | Unix (`/mnt/i/...`) |

---

## Field Migration Reference

### 1. Required Top-Level Fields

All agents MUST output these 9 required fields at the record's top level:

```json
{
  "record_id": "IN_ART_0001",
  "culture": "indian",
  "culture_id": "indian",
  "filepath": "/mnt/i/VULCA 2.0/data/...",
  "artist": "Unknown",
  "title": "Court Scene",
  "critique_zh": "此作展现...(至少200字)",
  "covered_dimensions": ["IN_L1_D1", "IN_L1_D2", ...],
  "quality_score": 87.5
}
```

### 2. culture_id Value Migration

| Old Value (Deprecated) | New Value (v3.1) |
|------------------------|------------------|
| `indian_painting` | `indian` |
| `islamic_painting` | `islamic` |
| `western_painting` | `western` or `hermitage` |
| `western_museum` | `hermitage` |
| `japanese_painting` | `japanese` |
| `chinese_painting` | `chinese` |
| `korean_painting` | `korean` |

### 3. Path Format Migration

**Old (Windows)**:
```
I:\\VULCA 2.0\\data\\META DATA\\Indian_Art\\image.jpg
```

**New (Unix)**:
```
/mnt/i/VULCA 2.0/data/META DATA/Indian_Art/image.jpg
```

**Conversion Rule**:
- Replace `I:\\` with `/mnt/i/`
- Replace all `\\` with `/`

---

## Migration Examples

### Example 1: Indian Painting Agent

**Old Format (v3.0)**:
```json
{
  "record_id": "IN_ART_0001",
  "artwork": {
    "culture_id": "indian_painting",
    "image_path": "I:\\VULCA 2.0\\data\\META DATA\\Indian_Art\\image.jpg",
    "school": "Mughal",
    "period": "Akbar Period"
  },
  "critique": {
    "text_en": "This Indian miniature...",
    "covered_dimensions": ["IN_L1_D1", "IN_L1_D2"]
  },
  "metadata": {
    "quality_score": 87.5,
    "processing_agent": "indian-painting-agent"
  }
}
```

**New Format (v3.1)**:
```json
{
  "record_id": "IN_ART_0001",
  "culture": "indian",
  "culture_id": "indian",
  "filepath": "/mnt/i/VULCA 2.0/data/META DATA/Indian_Art/image.jpg",
  "artist": "Unknown",
  "title": "Court Scene",
  "school": "Mughal",
  "period": "Akbar Period",
  "critique_zh": "此印度细密画展现了莫卧儿帝国...",
  "critique_en": "This Indian miniature...",
  "covered_dimensions": ["IN_L1_D1", "IN_L1_D2"],
  "quality_score": 87.5,
  "processing_agent": "indian-painting-agent",
  "artwork": {
    "subject": "Court Scene",
    "material": "Paper, mineral pigments"
  }
}
```

### Example 2: Western Museum (Hermitage) Agent

**Old Format (v3.0)**:
```json
{
  "record_id": "HERMITAGE_0001",
  "artwork": {
    "culture_id": "western_painting",
    "image_path": "I:\\VULCA 2.0\\data\\...",
    "artist": "Renoir"
  },
  "critique": {
    "text_cn": "此作品...",
    "text_en": "This painting...",
    "covered_dimensions": ["WS_L1_D1"]
  },
  "metadata": {
    "quality_score": 89.5
  }
}
```

**New Format (v3.1)**:
```json
{
  "record_id": "HERMITAGE_0001",
  "culture": "hermitage",
  "culture_id": "hermitage",
  "filepath": "/mnt/i/VULCA 2.0/data/...",
  "artist": "Renoir",
  "title": "Portrait",
  "critique_zh": "此作品...",
  "critique_en": "This painting...",
  "covered_dimensions": ["WS_L1_D1"],
  "quality_score": 89.5,
  "artwork": {
    "medium": "Oil on canvas"
  }
}
```

---

## Prohibited Patterns

The following patterns are **NOT ALLOWED** in v3.1:

| Pattern | Issue | Fix |
|---------|-------|-----|
| `artwork.image_path` | Nested filepath | Move to top-level `filepath` |
| `artwork.culture_id` | Nested culture_id | Move to top-level `culture_id` |
| `critique.text_en` | Nested critique | Move to top-level `critique_en` |
| `critique.text_zh` | Nested critique | Move to top-level `critique_zh` |
| `metadata.quality_score` | Nested score | Move to top-level `quality_score` |
| `I:\\...` paths | Windows format | Convert to `/mnt/i/...` |

---

## Validation

Run contract tests to validate agent output:

```bash
# Python validation
cd /mnt/i/VULCA\ 2.0/VULCA2.0_Project
python tests/contract/test_agent_output_schema.py

# Or with pytest (if installed)
pytest tests/contract/test_agent_output_schema.py -v
```

### Validation Function

```python
from tests.contract.test_agent_output_schema import validate_record

record = {...}  # Your agent output
errors = validate_record(record)

if errors:
    print(f"Validation failed: {errors}")
else:
    print("Record is valid!")
```

---

## Agent Update Checklist

When updating an agent to v3.1 format:

- [ ] Move `artwork.culture_id` to top-level `culture_id`
- [ ] Add top-level `culture` field (same value as `culture_id`)
- [ ] Move `artwork.image_path` to top-level `filepath`
- [ ] Convert Windows paths to Unix format
- [ ] Move `critique.text_cn/text_zh` to top-level `critique_zh`
- [ ] Move `critique.text_en` to top-level `critique_en`
- [ ] Move `metadata.quality_score` to top-level `quality_score`
- [ ] Move `critique.covered_dimensions` to top-level
- [ ] Update deprecated culture_id values
- [ ] Add "输出格式规范 (v3.1)" section to agent doc

---

## Reference Files

- **Schema**: `specs/unified_critique_schema_v3.1.json`
- **Contract Tests**: `tests/contract/test_agent_output_schema.py`
- **Updated Agents**:
  - `.claude/agents/indian_painting_agent.md`
  - `.claude/agents/islamic_painting_agent.md`
  - `.claude/agents/western_museum_agent.md`

---

**Last Updated**: 2025-11-22
