# Agent JSON Output Fix Instructions

**Issue**: Chinese quotation marks in critique_text cause `json.load()` to fail
**Solution**: Ensure proper JSON serialization using `json.dump()` with correct parameters

---

## Fix Applied

When generating output JSON files (batch_XX_critiques.json), **ALWAYS** use this exact pattern:

```python
import json

# Your critique data structure
output_data = {
    "batch_id": "batch_X",
    "agent_version": "chinese-painting-critique-agent-v1.0",
    "processing_date": "2025-10-25",
    "target_size": 25,
    "actual_processed": 20,
    "critiques": [...],  # List of critique dictionaries
    "statistics": {...}
}

# CORRECT WAY: Use json.dump() with file handle
with open('output/critique_generation_batches/batch_X_critiques.json', 'w', encoding='utf-8') as f:
    json.dump(output_data, f, ensure_ascii=False, indent=2)

# DO NOT use Write tool with raw JSON string
# DO NOT manually construct JSON strings
```

---

## Key Parameters

**MUST USE**:
- `ensure_ascii=False` - Allows Chinese characters to be written directly
- `indent=2` - Pretty-print for readability
- `encoding='utf-8'` - Ensures proper Chinese character encoding

**Why this fixes the problem**:
- `json.dump()` properly escapes special characters including quotation marks
- Chinese quotation marks ("") in critique_text will be properly handled
- Output JSON will be valid and parseable by `json.load()`

---

## Validation

After generating JSON, verify it's valid:

```python
# Test that standard json.load() works
import json

with open('output/critique_generation_batches/batch_X_critiques.json', 'r', encoding='utf-8') as f:
    data = json.load(f)  # Should NOT raise JSONDecodeError

print(f"[OK] Loaded {len(data['critiques'])} critiques")
```

---

## For Task Agent

When you receive this instruction, implement the output generation as follows:

1. Collect all critiques into a list
2. Build the complete output_data dictionary
3. Use `json.dump()` as shown above
4. Verify the file is valid before proceeding

**Do NOT**:
- Use Write tool with manually constructed JSON strings
- Try to serialize JSON yourself
- Skip the validation step

---

## Example

```python
import json
from datetime import datetime

# Collect critiques
critiques = []
for artwork in batch_artworks:
    critique = generate_critique(artwork)  # Your critique generation logic
    critiques.append(critique)

# Build output structure
output_data = {
    "batch_id": f"batch_{batch_number}",
    "agent_version": "chinese-painting-critique-agent-v1.0",
    "processing_date": datetime.now().strftime("%Y-%m-%d"),
    "target_size": len(batch_artworks),
    "actual_processed": len(critiques),
    "critiques": critiques,
    "statistics": calculate_statistics(critiques)
}

# Save with proper JSON serialization
output_path = f'output/critique_generation_batches/batch_{batch_number}_critiques.json'
with open(output_path, 'w', encoding='utf-8') as f:
    json.dump(output_data, f, ensure_ascii=False, indent=2)

# Verify
with open(output_path, 'r', encoding='utf-8') as f:
    verified = json.load(f)
print(f"[OK] Batch {batch_number}: {len(verified['critiques'])} critiques saved and verified")
```

---

**This fix ensures**:
✅ Valid JSON output
✅ No manual post-processing needed
✅ Compatible with automated pipelines
✅ Works with parallel multi-agent deployment
