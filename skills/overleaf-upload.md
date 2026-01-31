# Overleaf Upload Skill

Automate file upload to Overleaf using Playwright MCP, with compilation and log verification.

## When to Use

- After generating/updating figures (PDF/PNG)
- After modifying LaTeX files locally
- When batch uploading multiple files
- Before paper submission (final check)

## Configuration

```yaml
# Default Overleaf project for this repository
PROJECT_URL: https://www.overleaf.com/project/692b54c117b64e16d316c502
PROJECT_NAME: VULCA framework (paper1_framework)

# Local source directories
FIGURES_DIR: /mnt/i/VULCA 2.0/VULCA2.0_Project/experiments/results/figures
LATEX_DIR: /mnt/i/VULCA 2.0/VULCA2.0_Project/paper_writing/overleaf_upload/paper1_framework
SHARED_FIGURES: /mnt/i/VULCA 2.0/VULCA2.0_Project/paper_writing/papers/shared_figures
```

## Workflow

### Phase 1: Prepare Files

Ensure files are generated/updated locally:

```bash
# Generate figures (example)
cd /mnt/i/VULCA\ 2.0/VULCA2.0_Project/experiments
python scripts/visualizations/generate_f2_calibration_v2.py

# Or copy modified LaTeX files
cp source.tex $LATEX_DIR/
```

### Phase 2: Upload to Overleaf (Playwright MCP)

**Step 1: Navigate to project**
```
Use: mcp__playwright__browser_navigate
URL: https://www.overleaf.com/project/692b54c117b64e16d316c502
```

**Step 2: Take snapshot to verify state**
```
Use: mcp__playwright__browser_snapshot
Verify: File tree visible, correct project loaded
```

**Step 3: Click Upload button**
```
Use: mcp__playwright__browser_click
Element: "Upload" button in file tree toolbar
Ref: Look for button with "upload" icon
```

**Step 4: Upload file**
```
Use: mcp__playwright__browser_file_upload
Paths: ["/absolute/path/to/file.pdf"]
```

**Step 5: Handle overwrite dialog (if exists)**
```
Use: mcp__playwright__browser_click
Element: "Overwrite" button
Note: Only appears if file already exists
```

**Step 6: Repeat for additional files**

### Phase 3: Compile and Verify

**Step 1: Click Recompile**
```
Use: mcp__playwright__browser_click
Element: "Recompile" button
Ref: Look for button in PDF toolbar
```

**Step 2: Wait for compilation**
```
Use: mcp__playwright__browser_wait_for
Time: 5-10 seconds (depends on project size)
```

**Step 3: Check logs**
```
Use: mcp__playwright__browser_click
Element: "View logs" button

Verify:
- Errors: 0 (CRITICAL - must fix)
- Warnings: Check for overfull/underfull
- Focus on: Your uploaded files' line numbers
```

### Phase 4: Report Results

Generate summary:

```markdown
## Overleaf Upload Report

### Files Uploaded
| File | Status | Size |
|------|--------|------|
| f2_calibration.pdf | Overwritten | 245KB |
| main.tex | Overwritten | 28KB |

### Compilation
- Status: SUCCESS
- Errors: 0
- Warnings: 1 (harmless)

### Verified
- PDF renders correctly
- No new overfull warnings from uploaded files
```

## Common Issues & Solutions

### Issue: File chooser doesn't open
**Solution**: Ensure browser has focus, try clicking Upload again

### Issue: Overwrite dialog not detected
**Solution**: Take snapshot, look for modal with "Overwrite" button

### Issue: Compilation timeout
**Solution**: Wait longer (up to 30s for large projects), or check network

### Issue: Overfull hbox warnings
**Solutions**:
1. `\resizebox{\columnwidth}{!}{...}` for tables
2. Reduce figure width
3. Shorten text/use abbreviations
4. Use `\footnotesize` or `\small`

## File Type Reference

| Extension | Typical Location | Upload Target |
|-----------|------------------|---------------|
| .pdf (figures) | results/figures/ | paper1_framework/ |
| .tex | overleaf_upload/ | paper1_framework/ |
| .bib | overleaf_upload/ | paper1_framework/ |
| .png | results/figures/ | paper1_framework/ or shared_figures/ |

## Batch Upload Example

For multiple files:

```
Files to upload:
1. f2_calibration_reliability.pdf
2. f3_case_study_1x4.pdf
3. main.tex

Process:
- Navigate to Overleaf project
- For each file:
  - Click Upload
  - Select file
  - Confirm overwrite if needed
- Click Recompile once after all uploads
- Check logs
```

## Quick Reference Commands

```bash
# Generate all figures
cd /mnt/i/VULCA\ 2.0/VULCA2.0_Project/experiments
for script in scripts/visualizations/generate_*.py; do
    python "$script"
done

# List files to upload
ls -la results/figures/*.pdf
ls -la ../paper_writing/overleaf_upload/paper1_framework/*.tex
```

## Last Updated

- **Date**: 2025-12-25
- **Version**: 1.0
- **Tested with**: Playwright MCP, Chromium browser
