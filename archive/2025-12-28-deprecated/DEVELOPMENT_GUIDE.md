# Development Guide

This guide provides comprehensive instructions for developers working on the VULCA 2.0 project, including environment setup, architecture overview, common workflows, and troubleshooting.

---

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Project Architecture](#project-architecture)
3. [Common Development Commands](#common-development-commands)
4. [Testing & Validation](#testing--validation)
5. [Data Processing Pipelines](#data-processing-pipelines)
6. [Agent Customization](#agent-customization)
7. [Troubleshooting](#troubleshooting)

---

## Development Environment Setup

### Prerequisites

- **Python**: 3.9+ (tested on 3.9-3.11)
- **OS**: Windows 10/11, macOS 10.15+, Linux (Ubuntu 20.04+)
- **Git**: Latest version
- **RAM**: 8GB minimum (16GB+ recommended for VLM operations)

### Step 1: Clone and Install Dependencies

```bash
# Navigate to project
cd "I:\VULCA 2.0\VULCA2.0_Project"

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Step 2: Configure API Keys

```bash
# Copy example configuration
cp .env.example .env

# Edit .env and add:
# - OPENAI_API_KEY: GPT-4o/4.5 access (for VLM evaluation)
# - GOOGLE_API_KEY: Gemini Pro access (for dual-scorer system)
# - ANTHROPIC_API_KEY: Claude access (for metadata generation agents)
```

### Step 3: Verify Installation

```bash
# Test core imports
python -c "
import json
import pytest
import pandas as pd
from scripts.utils.dimension_loader import DimensionLoader

print('✓ All core dependencies loaded')

# Test dimension loader
loader = DimensionLoader()
config = loader.load_culture_config('chinese_painting')
print(f'✓ Dimension system working: {len(config[\"dimensions\"])} dimensions loaded')
"
```

### Step 4: Validate Data Paths

```bash
python -c "
from pathlib import Path

required_dirs = [
    'data/artwork_metadata',
    'data/dimension_configs',
    'output',
    'scripts',
    'tests',
    'specs'
]

for dir_path in required_dirs:
    p = Path(dir_path)
    status = '✓' if p.exists() else '✗'
    print(f'{status} {dir_path}')
"
```

---

## Project Architecture

### High-Level Component Map

```
VULCA 2.0 System
│
├── Core Data Layer
│   ├── data/artwork_metadata/
│   │   ├── artwork_metadata_fixed.json       (5,364 Chinese artworks)
│   │   └── coverage_reports/                 (data quality metrics)
│   │
│   ├── data/dimension_configs/
│   │   ├── layer_definitions.json            (L1-L5 semantic framework)
│   │   ├── cultures/
│   │   │   ├── chinese_painting.json         (30 dimensions)
│   │   │   ├── western_painting.json         (25 dimensions)
│   │   │   ├── japanese_painting.json        (27 dimensions)
│   │   │   └── korean_painting.json          (25 dimensions)
│   │   ├── dimension_mappings.json           (cross-cultural mapping)
│   │   └── legacy_id_mapping.json            (backward compatibility)
│   │
│   └── output/                               (production datasets)
│       ├── all_chinese_critiques_993.json
│       ├── all_western_critiques_500.json
│       ├── all_japanese_critiques_400.json
│       ├── mural_batches/                    (391 mural images, 32 batches)
│       ├── western_painting_batches/         (3,350 Western artworks)
│       └── critique_generation_batches/
│
├── Utility Layer (scripts/utils/)
│   ├── dimension_loader.py                   (LRU-cached culture configs)
│   ├── dimension_id_converter.py             (D1-D30 ↔ CN_L1_D1 bijection)
│   ├── simple_scorer.py                      (rubric-based evaluation)
│   └── repair_logger.py                      (atomic data operations)
│
├── Data Processing Layer (scripts/)
│   ├── collection/                           (image/artwork acquisition)
│   ├── repair/                               (data fixing & validation)
│   │   ├── phase_a-d_repair_suite.py        (schema/dynasty/UUID fixes)
│   │   └── standardize_*.py                  (format normalization)
│   │
│   ├── critique_generation/                  (AI-assisted critique creation)
│   ├── validation/                           (schema & data validation)
│   └── japanese_painting/                    (JP-specific workflows)
│
├── Agent Layer (.claude/agents/)
│   ├── mural_metadata_agent.md               (壁画元数据生成, 6-step workflow)
│   ├── chinese_painting_critique_agent.md    (中文绘画评论生成)
│   ├── japanese_painting_metadata_agent_v1.2.md (日本绘画元数据)
│   ├── western_painting_agent_v2.0.md        (西方绘画VLM分析, 质量对齐版)
│   └── README.md                             (Agent系统索引与版本管理)
│
└── Test Layer (tests/)
    ├── contract/                             (89 schema compliance tests)
    │   ├── test_critique_schema.py
    │   └── test_keyword_dictionary_schema.py
    │
    ├── unit/                                 (132 functionality tests)
    │   ├── test_dimension_loader.py          (24 tests)
    │   ├── test_dimension_id_converter.py    (46 tests)
    │   └── test_simple_scorer.py
    │
    ├── integration/                          (28 end-to-end tests)
    │   └── test_artifact_integration.py
    │
    └── vlm_evaluation/                       (VLM scoring pipeline tests)
        └── test_vlm_evaluation.py
```

### Flexible Layer Architecture (Key Innovation)

**Principle**: L1-L5 semantic framework is **FIXED**, dimension implementations are **FLEXIBLE**

```
Dimension ID Format: {culture}_{layer}_{dimension}
Example: CN_L1_D1 (Chinese, Layer 1, Dimension 1)

L1: 视觉感知 (Visual Perception)
├─ CN: D1-D6 (color, line, composition, space, texture, light)
└─ WE: D1-D6 (adapted for Western art)

L2: 技法识别 (Technique Recognition)
├─ CN: D7-D12 (brushwork, coloring, subject, school, difficulty, innovation)
└─ JP: D7-D12 (adapted for Japanese ink painting)

... (L3-L5 follow similar pattern)
```

**Benefits**:
- ✅ Add new cultures without code changes (JSON config only)
- ✅ Cross-cultural mapping and comparison
- ✅ 100% backward compatible with legacy int IDs (1-30)

### Core Module Dependencies

**DimensionLoader** (scripts/utils/dimension_loader.py):
- Manages culture-specific dimension configurations
- LRU cache for performance (max 100 configs)
- Returns: `{culture_id, culture_name, total_dimensions, dimensions[]}`

**DimensionIDConverter** (scripts/utils/dimension_id_converter.py):
- Bijective mapping: legacy int IDs ↔ modern str IDs
- Methods: `legacy_to_new()`, `new_to_legacy()`, `batch_convert()`
- Used in: data migration, backward compatibility

**SimpleScorer** (scripts/utils/simple_scorer.py):
- Rubric-based evaluation of critiques
- Supports: int IDs, str IDs, mixed formats
- Outputs: confidence scores, dimension coverage heatmaps

---

## Common Development Commands

### 1. Data Status & Verification

```bash
# Check complete database health
python -c "
import json
from pathlib import Path

with open('data/artwork_metadata/artwork_metadata_fixed.json', 'r', encoding='utf-8') as f:
    artwork_data = json.load(f)
with open('output/all_chinese_critiques_993.json', 'r', encoding='utf-8') as f:
    critique_data = json.load(f)

artworks = artwork_data['artworks']
critiques = critique_data['critiques']

print(f'Total artworks: {len(artworks):,}')
print(f'Total critiques: {len(critiques):,}')
print(f'Valid images: {sum(1 for a in artworks if a.get(\"filepath\") and Path(a[\"filepath\"]).exists()):,}')
print(f'Metadata completeness: {\"✓ 100%\" if sum(1 for a in artworks if a.get(\"dynasty\")) == len(artworks) else \"⚠ Gaps detected\"}')"
```

### 2. Test Commands

```bash
# Run all core tests (221 tests)
pytest tests/contract/ tests/unit/ -v

# Run single test file
pytest tests/unit/test_dimension_loader.py -v

# Run single test function
pytest tests/unit/test_dimension_loader.py::test_load_culture_config -v

# Run with coverage
pytest tests/contract/ tests/unit/ --cov=scripts --cov-report=html

# Run integration tests
pytest tests/integration/ -v

# Skip slow tests
pytest -m "not slow" -v
```

### 3. Data Repair & Validation

```bash
# Validate schema compliance
python scripts/validation/schema_validator.py \
  --data output/all_chinese_critiques_993.json \
  --schema specs/002-plan-md/contracts/critique_schema.json

# Fix common data issues
python scripts/repair/standardize_dynasty_format.py \
  --input data/artwork_metadata/artwork_metadata_fixed.json \
  --output data/artwork_metadata/artwork_metadata_standardized.json

# Check for duplicate UUIDs
python -c "
import json
from collections import Counter

with open('output/all_chinese_critiques_993.json', 'r', encoding='utf-8') as f:
    data = json.load(f)

critique_ids = [c.get('critique_id') for c in data.get('critiques', [])]
duplicates = {k: v for k, v in Counter(critique_ids).items() if v > 1}

if duplicates:
    print(f'⚠ Found {len(duplicates)} duplicate critique IDs')
    for cid, count in list(duplicates.items())[:5]:
        print(f'  {cid}: appears {count} times')
else:
    print('✓ No duplicate IDs found')
"
```

### 4. Dimension System Operations

```bash
# Test dimension loading
python -c "
from scripts.utils.dimension_loader import DimensionLoader

loader = DimensionLoader()

# Load single culture
config = loader.load_culture_config('chinese_painting')
print(f'Culture: {config[\"culture_name\"]}')
print(f'Dimensions: {config[\"total_dimensions\"]}')

# Get all dimension IDs
dims = loader.get_all_dimension_ids('chinese_painting')
print(f'First 5 IDs: {dims[:5]}')
"

# Test ID conversion
python -c "
from scripts.utils.dimension_id_converter import DimensionIDConverter

converter = DimensionIDConverter()

# Single conversion
print(f'D1 → {converter.legacy_to_new(1)}')
print(f'D27 → {converter.legacy_to_new(27)}')

# Batch conversion
ids = converter.batch_legacy_to_new([1, 2, 5, 10, 27, 30])
print(f'Batch result: {ids}')
"
```

### 5. Load Culture Configuration

```bash
python -c "
from scripts.utils.dimension_loader import DimensionLoader

loader = DimensionLoader()

# List all available cultures
cultures = ['chinese_painting', 'western_painting', 'japanese_painting', 'korean_painting']

for culture in cultures:
    try:
        config = loader.load_culture_config(culture)
        print(f'{culture}: {config[\"total_dimensions\"]} dimensions')
    except:
        print(f'{culture}: NOT FOUND')
"
```

---

## Testing & Validation

### Test Organization

```
tests/
├── contract/ (89 tests)
│   ├── test_critique_schema.py          (→ ✓ 45 tests)
│   └── test_keyword_dictionary_schema.py (→ ✓ 44 tests)
│
├── unit/ (132 tests)
│   ├── test_dimension_loader.py          (→ ✓ 24 tests)
│   ├── test_dimension_id_converter.py    (→ ✓ 46 tests)
│   ├── test_simple_scorer.py             (→ ✓ 38 tests)
│   └── test_dimension_coverage_tracker.py (→ ✓ 24 tests)
│
├── integration/ (28 tests, 24 skipped)
│   └── test_artifact_integration.py
│
└── vlm_evaluation/ (VLM-specific tests)
    └── test_vlm_evaluation.py
```

### Running Test Suites

```bash
# Core functionality tests (all should pass)
pytest tests/contract/ tests/unit/ -v

# With detailed output
pytest tests/unit/ -vv --tb=short

# Stop on first failure
pytest tests/unit/ -x

# Show print statements
pytest tests/unit/ -s

# Test a specific culture
pytest tests/unit/test_dimension_loader.py::test_load_culture_config -v -k "chinese"

# Generate coverage report
pytest tests/ --cov=scripts --cov-report=term-missing --cov-report=html
# Open: htmlcov/index.html
```

### Quality Assurance Checklist

Before committing code changes:

```bash
# 1. Run all tests
pytest tests/contract/ tests/unit/ -v

# 2. Check code style
flake8 scripts/ --max-line-length=100 --exclude=backup

# 3. Format code
black scripts/ --line-length=100

# 4. Verify no duplicate data
python scripts/validation/check_duplicates.py

# 5. Validate schema compliance
python scripts/validation/schema_validator.py \
  --data output/all_chinese_critiques_993.json \
  --auto-detect-schema
```

---

## Data Processing Pipelines

### Pipeline 1: Artwork Collection

**Source**: 7 cultural institutions (Palace Museum, Met, Dunhuang, etc.)

```bash
# Download artworks (Feature 001)
python scripts/collection/phase1_l1_orchestrator.py

# Monitor progress
python scripts/utils/progress_dashboard.py --mode artwork --live

# Verify image quality
python scripts/validation/resolution_checker.py \
  --min-resolution 2048x2048 \
  --output quality_report.json
```

### Pipeline 2: Metadata Generation

**Tool**: Claude Code Agents (located in `.claude/agents/`)

```bash
# Example: Generate mural metadata (6-step workflow)
# 1. Read image (VLM analysis)
# 2. Parse path (extract temple, location, dynasty)
# 3. Generate keywords (optimize search queries)
# 4. WebSearch (3 rounds, 90%+ success rate)
# 5. Generate metadata (25 fields)
# 6. Quality control (confidence scoring, review flagging)

# Manual invocation (if needed):
python -c "
# Use Task tool with mural_metadata_agent
from scripts.utils.metadata_generator import MetadataGenerator

gen = MetadataGenerator()
result = gen.generate_batch(
    batch_num=21,
    temple_names=['智果寺', '华严寺'],
    output_path='output/mural_batches/batch_21_metadata.json'
)
print(f'Generated {result[\"count\"]} metadata entries')
"
```

### Pipeline 3: Critique Generation

**Workflow**: Metadata + VLM Analysis → Structured Critiques

```bash
# Generate critiques for artwork batch
python scripts/critique_generation/generate_batch_critiques.py \
  --batch 1 \
  --culture chinese_painting \
  --dimension-count 30 \
  --output output/batch_1_critiques.json

# Verify critique quality
python scripts/validation/critique_validator.py \
  --input output/batch_1_critiques.json \
  --min-word-count 150 \
  --min-dimensions 5
```

### Pipeline 4: Data Repair & Standardization

**Purpose**: Fix schema inconsistencies, normalize formats, validate integrity

**Available repair scripts** (scripts/repair/):

```bash
# Standardize dynasty field format (元→元代)
python scripts/repair/standardize_dynasty_format.py \
  --input data/artwork_metadata/raw.json \
  --output data/artwork_metadata/standardized.json

# Fix JSON encoding issues
python scripts/repair/fix_batch26_smart_quotes.py

# Mark missing images
python scripts/repair/phase_b_mark_missing_images.py \
  --input data/artwork_metadata/artwork_metadata_fixed.json \
  --output data/artwork_metadata/artwork_metadata_with_missing_marked.json

# Generate unique UUIDs
python scripts/repair/phase_c1_generate_uuids.py

# Validate after repair
python scripts/validation/schema_validator.py --data <output_file>
```

### Pipeline 5: Database Integration

**Goal**: Merge all datasets into unified production database

```bash
# Merge all cultural datasets
python -c "
import json

datasets = {
    'chinese': 'output/all_chinese_critiques_993.json',
    'western': 'output/all_western_critiques_500.json',
    'japanese': 'output/all_japanese_critiques_400.json',
    'korean': 'output/korean_batch1.json'  # Load 4 files
}

# Load all
data = {}
for culture, path in datasets.items():
    with open(path, 'r', encoding='utf-8') as f:
        data[culture] = json.load(f)
    print(f'{culture}: {len(data[culture][\"critiques\"])} critiques')

# Export unified database
output = {
    'metadata': {
        'version': '2.0',
        'cultures': list(data.keys()),
        'total_critiques': sum(len(d['critiques']) for d in data.values())
    },
    'critiques': []
}

for culture, dataset in data.items():
    for critique in dataset['critiques']:
        critique['culture'] = culture
        output['critiques'].append(critique)

with open('output/vulca_2_0_unified_database.json', 'w', encoding='utf-8') as f:
    json.dump(output, f, ensure_ascii=False, indent=2)

print(f'✓ Created unified database: {len(output[\"critiques\"])} total critiques')
"
```

---

## Agent Customization

### Available Agents

Located in `.claude/agents/`:

| Agent | Purpose | Culture | Status |
|-------|---------|---------|--------|
| `mural_metadata_agent.md` | Temple mural metadata generation | Chinese | ✅ Complete (391 images) |
| `chinese_painting_critique_agent.md` | Art critique generation | Chinese | ✅ Complete (3,483 critiques) |
| `japanese_painting_metadata_agent_v1.2.md` | Japanese artwork metadata | Japanese | ✅ Complete (400 records, v1.2) |
| `western_painting_agent_v2.0.md` ⭐ | Western artwork VLM analysis | Western | ✅ Complete (3,880 records, v2.0) |

### How to Use an Agent

**Method 1: Task Tool (Recommended)**

```python
# In Claude Code, use Task tool with agent subagent_type
from anthropic import Anthropic

# Example: Generate mural metadata for Batch 21
task_prompt = """
Add comprehensive metadata to all 20 images in Batch 21:
- Load: output/mural_batches/batch_21_plan.json
- For each image:
  1. Read the image (visual analysis)
  2. Parse the filepath to extract temple name and location
  3. Generate WebSearch keywords
  4. Search for temple documentation (3 rounds)
  5. Create 25-field metadata entry
  6. Score confidence (0.0-1.0) based on source quality
- Save to: output/mural_batches/batch_21_metadata.json
- Return: summary of temples found, confidence distribution
"""

# Use: /implement or Task tool with subagent_type="mural-agent-task-prompt"
```

**Method 2: Manual Script Invocation**

```bash
# If creating custom agent script, follow the template:
python -c "
import json
from pathlib import Path

# Load batch plan
with open('output/mural_batches/batch_21_plan.json', 'r', encoding='utf-8') as f:
    plan = json.load(f)

# Process each image
results = []
for image_path in plan['images']:
    # Step 1: VLM analysis
    # Step 2: Path parsing
    # Step 3: Keyword generation
    # Step 4: WebSearch
    # Step 5: Metadata creation
    # Step 6: QC & confidence scoring

    metadata_entry = {
        'uuid': f'mural-20251024-{len(results)+1:03d}',
        'filename': Path(image_path).name,
        'filepath': image_path,
        # ... 22 more fields
    }
    results.append(metadata_entry)

# Save results
with open('output/mural_batches/batch_21_metadata.json', 'w', encoding='utf-8') as f:
    json.dump({'metadata': results}, f, ensure_ascii=False, indent=2)

print(f'✓ Generated {len(results)} metadata entries')
"
```

### Agent Performance Metrics

**Mural Agent (100% completion)**:
- Success rate: 88.1% WebSearch
- Speed: 8-12 min/batch (20 images)
- Quality: 86.5% avg confidence
- Review rate: 31.2% flagged for expert review

**Western Painting Agent v1.3 (74.5% VLM coverage)**:
- Batches complete: 80/112 (71.4%)
- VLM analyses: 150-200 word academic-grade
- Average confidence: 0.89
- Quality grade: A- (89.5/100)

### Creating a New Agent

**Template** (.claude/agents/custom_agent_template.md):

```markdown
# Custom Agent: [Art Type] Metadata Generation

## 6-Step Workflow

### Step 1: Load Source Data
- Input: Batch plan JSON with image paths
- Verify: All paths exist and images accessible

### Step 2: VLM Image Analysis
- Read each image using Claude's vision capabilities
- Generate 2-3 paragraph visual observation
- Extract: subject matter, style, condition, iconography

### Step 3: Metadata Path Parsing
- Extract: filename, relative path, folder structure
- Parse: temple name, location, dynasty (from path)
- Validate: Path format matches schema

### Step 4: Keyword & Research Query Generation
- Generate 3-5 search queries
- Include: temple name, location, historical period
- Template: "[temple] [location] [keyword]"

### Step 5: WebSearch & Documentation
- Execute 3 search rounds
- Round 1: Government/heritage databases
- Round 2: Academic literature
- Round 3: Encyclopedia sources
- Extract: URLs, key facts, confidence indicators

### Step 6: Metadata Generation & QC
- Create 25-field entry (11 required + 6 recommended + 8 optional)
- Assign confidence score: 0.75-1.0 based on sources
- Apply review flags if: damage, undocumented, uncertain
- Output: Structured JSON with metadata array

## Output Schema

\`\`\`json
{
  "metadata": [
    {
      "uuid": "type-YYYYMMDD-XXX",
      "filename": "image.jpg",
      "filepath": "absolute/path/to/image.jpg",
      "confidence": 0.87,
      "review_flags": ["flag1", "flag2"],
      ...
    }
  ]
}
\`\`\`

## Success Criteria

- ✓ 100% image coverage (all paths processed)
- ✓ ≥85% average confidence
- ✓ ≤30% review flag rate
- ✓ 3+ sources per high-confidence entry
- ✓ 100% schema compliance
```

---

## Troubleshooting

### Common Issues & Solutions

#### Issue 1: "Module not found" errors

```bash
# Cause: Virtual environment not activated or dependencies not installed

# Solution:
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Verify:
python -c "import scripts; print('✓ Modules loaded')"
```

#### Issue 2: Dimension configuration not loading

```bash
# Cause: Missing culture config file or incorrect path

# Debug:
python -c "
from pathlib import Path
culture = 'chinese_painting'
config_path = Path(f'data/dimension_configs/cultures/{culture}.json')
print(f'Config exists: {config_path.exists()}')
print(f'Absolute path: {config_path.resolve()}')
"

# Fix: Ensure data/dimension_configs/ directory exists with all 4 culture JSON files
```

#### Issue 3: JSON parsing errors on Windows

```bash
# Cause: Encoding issues (UTF-8 vs system default)

# Solution: Always explicitly specify encoding
with open('file.json', 'r', encoding='utf-8') as f:
    data = json.load(f)

# Or use built-in repair:
from json_repair import repair_json
repaired = repair_json(raw_json_string)
```

#### Issue 4: Test failures on Windows line endings

```bash
# Cause: CRLF vs LF line ending differences

# Solution: Configure git to handle line endings
git config --global core.autocrlf input
git checkout --force HEAD

# Or normalize in code:
text = text.replace('\r\n', '\n')
```

#### Issue 5: Duplicate UUID errors

```bash
# Cause: Data imported twice or UUID collision

# Debug:
python -c "
import json
from collections import Counter

with open('output/all_chinese_critiques_993.json', 'r', encoding='utf-8') as f:
    data = json.load(f)

ids = [c.get('critique_id') for c in data.get('critiques', [])]
duplicates = [id for id, count in Counter(ids).items() if count > 1]

if duplicates:
    print(f'Duplicate IDs: {duplicates}')
    # Remove duplicates (keep first occurrence)
else:
    print('✓ All IDs unique')
"
```

#### Issue 6: WebSearch rate limits (Agent-related)

```bash
# Cause: Too many concurrent WebSearch calls

# Solution: Add delays and throttle
import time
for query in queries:
    # Process query
    time.sleep(2)  # 2-second delay between searches

# Or use exponential backoff for failed requests
```

### Performance Optimization

#### Slow Data Validation

```bash
# Problem: Validating 5,000+ JSON entries is slow

# Solution: Validate in parallel
from concurrent.futures import ThreadPoolExecutor

def validate_entry(entry):
    # Validation logic
    return is_valid

with ThreadPoolExecutor(max_workers=8) as executor:
    results = executor.map(validate_entry, large_list)
    valid_count = sum(1 for r in results if r)
```

#### Large File Handling

```bash
# Problem: Loading 500MB+ JSON files into memory

# Solution: Stream processing
import json

def parse_large_json(filepath, chunksize=100):
    entries = []
    with open(filepath, 'r', encoding='utf-8') as f:
        data = json.load(f)
        for critique in data.get('critiques', []):
            entries.append(critique)
            if len(entries) >= chunksize:
                yield entries
                entries = []
        if entries:
            yield entries
```

#### LRU Cache Memory Issues

```bash
# Problem: DimensionLoader cache grows too large

# Solution: Monitor and clear cache
from scripts.utils.dimension_loader import DimensionLoader

loader = DimensionLoader()
# Cache info: loader.cache_info()  # Returns: hits, misses, size
loader.cache_clear()  # Clear if needed
```

### Debug Mode

```bash
# Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Run script with debug output
python -m pdb scripts/repair/standardize_dynasty_format.py

# Check for data anomalies
python -c "
import json
from pathlib import Path

# Find files with parsing issues
for json_file in Path('output').glob('*.json'):
    try:
        with open(json_file, 'r', encoding='utf-8') as f:
            json.load(f)
        print(f'✓ {json_file.name}')
    except json.JSONDecodeError as e:
        print(f'✗ {json_file.name}: {e}')
"
```

---

## Best Practices

### Code Quality

1. **Always use UTF-8 encoding** when reading/writing JSON files
2. **Validate schema** before importing data
3. **Use atomic file operations** (temp file + rename) for critical updates
4. **Log all changes** with timestamps and operation descriptions
5. **Test with edge cases**: empty files, corrupted JSON, missing fields

### Data Integrity

1. **Create backups** before major operations (copy to `backup/` directory)
2. **Use UUIDs** for all records to ensure uniqueness across databases
3. **Track data lineage**: document source, collection date, confidence level
4. **Validate after import**: run schema checks and duplicate detection
5. **Version control**: commit production files to git with clear messages

### Performance

1. **Cache dimension configurations** (DimensionLoader handles this)
2. **Batch process** large datasets in chunks of 100-500 entries
3. **Use generators** for streaming large files
4. **Profile slow operations**: `python -m cProfile script.py`
5. **Monitor memory usage**: Large JSON files can exceed RAM

### Collaboration

1. **Document new scripts** with clear docstrings and examples
2. **Use consistent naming**: Snake_case for files/functions, UPPER_CASE for constants
3. **Create issues** for bugs and feature requests (include reproduction steps)
4. **Comment complex logic**: Especially dimension mapping and cross-cultural comparisons
5. **Keep CLAUDE.md updated** with new commands and architecture changes

---

## Additional Resources

- **Main Documentation**: See `CLAUDE.md` for project overview
- **Data Status**: `docs/DATA_STATUS.md` for current dataset statistics
- **Command Reference**: `docs/COMMAND_REFERENCE.md` for all CLI commands
- **Research Roadmap**: `docs/RESEARCH_ROADMAP.md` for Stage 0-9 plan
- **Technical Specs**: README.md for VULCA 2.0 core architecture

---

**Last Updated**: 2025-10-27
**Python Version**: 3.9+
**Test Status**: 221/221 core tests passing (100%)
