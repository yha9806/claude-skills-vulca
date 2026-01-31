# Agent Version Management Policy

Guidelines for maintaining and evolving agent definitions in VULCA 2.0.

---

## Current Recommended Versions

| Culture | Agent File | Current Version | Status | Year Released | Records | Quality Score |
|---------|-----------|-----------------|--------|---------------|---------|---------------|
| Chinese | `chinese_painting_critique_agent_phase3` | Phase 3 | ✅ Production | 2025 | 3,483 | 85+ (enforced) |
| Western | `western_painting_agent_v2.0` | v2.0 | ✅ Production | 2025-11 | 3,880 | 85+ (enforced) |
| Japanese | `japanese_painting_metadata_agent_v1.2` | v1.2 | ✅ Production | 2025-10 | 400 | High (100% VLM) |
| Indian | `indian_painting_agent` | v1.0 | 🔄 Active | 2025-11 | 12/148 | 85+ (target) |
| Islamic | `islamic_painting_agent` | v1.0 | ✅ Complete | 2025-11 | 281 | 92.1/100 |
| Hermitage | `western_museum_agent` | v1.0 | ✅ Complete | 2025-11 | 196 | 96.2/100 |

---

## Naming Conventions

### Functional Versioning (RECOMMENDED)
```
agent_name_vX.Y.md
```
**Format**: Semantic versioning (major.minor)
- **X** = Major version (breaking changes, significant feature additions)
- **Y** = Minor version (incremental improvements, quality enhancements)

**Examples**:
- `western_painting_agent_v1.0.md` → Initial release
- `western_painting_agent_v1.1.md` → Bug fix, quality improvement
- `western_painting_agent_v2.0.md` → Major upgrade (bilingual, 85+ quality enforcement)
- `western_painting_agent_v2.1.md` → Minor enhancement to v2.0

**When to bump versions**:
- `v1.0 → v1.1`: Small bug fixes, incremental quality improvements, metadata enhancements
- `v1.Y → v2.0`: Major quality overhaul, new framework adoption, significant capability upgrade

### Phase-Based Versioning (DEPRECATED)
```
agent_name_phaseZ.md
```
⚠️ **Legacy format - avoid for new agents**

**Why deprecated**:
- Conflates project timeline with agent maturity
- Creates ambiguity (Phase 3 ≠ v3.0)
- Harder to track version progression

**Existing examples** (kept for backward compatibility):
- `chinese_painting_critique_agent_phase3.md` - Quality-enforced variant (Phase 3 of VULCA project)

**Migration strategy**: Eventually rename to `_v2.0` when Chinese agent next upgrades.

### Special-Purpose Naming
```
[culture]_reclassification_agent.md
```
**Purpose**: Re-analyze and improve dimensions for existing records

**Examples**:
- `chinese_reclassification_agent.md` - Re-extract/refine Chinese dimensions
- `japanese_reclassification_agent.md` - Re-extract/refine Japanese dimensions

**Policy**: No versioning suffix needed; reclassification agents are "utilities" with simpler versioning.

---

## Version Policy

### Policy 1: Maximum 1 Active Version Per Agent

**Constraint**: Only ONE version of each agent should be actively used in production at any given time.

**Rationale**:
- Reduces maintenance burden (no dual-path updates)
- Clarifies which version to use (see README for ⭐ RECOMMENDED)
- Eliminates user confusion (no "should I use v1.3 or v2.0?")

**Exception**: During deprecation period, max 2 versions active for 1 sprint (~1-2 weeks) while users migrate.

### Policy 2: Create New Version When:

✅ **DO** create `_v[X+1].0` when:
- **Major capability upgrade** - New framework, cultural dimensions, or methodology
  - Example: Western agent v1.3 → v2.0 (added bilingual, quality enforcement)

- **Breaking changes** - Changes to output schema, dimension codes, or dimension extraction
  - Example: Dimension count change (22 → 25 dimensions)

- **Quality threshold upgrade** - New minimum quality standard adopted
  - Example: Quality enforcement raised from 75/100 → 85/100

✅ **DO** create `_v[Y+1]` (minor bump) when:
- **Incremental improvements** - Better prompts, refined metadata, quality tweaks
  - Example: v1.1 → v1.2 (optimized prompts, better Japanese cultural context)

- **Non-breaking enhancements** - Same output schema, same framework, better quality
  - Example: Improved critiques without dimension count change

❌ **DON'T** create new version when:
- **Bug fixes in code** - If agents are just task scripts, fixes don't warrant new agent file
- **Dataset updates** - Processing new records doesn't change the agent definition
- **Minor documentation changes** - Update comments inline; don't version-bump

### Policy 3: Archive Old Version When New Version Promoted

**Process**:
1. Create new version `_vX.Y.md` in `.claude/agents/`
2. Test thoroughly with sample batch
3. Update `README.md` with ⭐ RECOMMENDED marker on new version
4. Remove ⭐ marker from old version
5. Move old version to `archive/[YYYY-MM-DD]/`
6. Update `MIGRATION.md` in archive with deprecation date

**Timeline**:
- Same-day or next-day (no long dual-version period)
- If users need old version, reference archived copy

### Policy 4: Version Deprecation Timeline

**Active Phase** (version is current):
- Full support, updates applied
- Used in production batches
- Marked with ⭐ RECOMMENDED

**Deprecated Phase** (version is superseded):
- No further updates
- Archived for historical reference
- Only accessed if users need old behavior

**Timeline**: Immediate transition (no "supported until date" - just archive immediately)

---

## Release Checklist

### Before Creating New Version

- [ ] Does this change warrant a new version? (Check Policy 2 above)
- [ ] Is the change tested and validated?
- [ ] Does it require output schema changes? (If yes → major bump)
- [ ] Does it improve quality for existing schema? (If yes → minor bump)

### When Creating New Version File

- [ ] Create `agent_name_v[X.Y].md` file
- [ ] Copy all content from current version (if v1 → v2)
- [ ] Update `version:` metadata at top of file
- [ ] Document changes in "What's New" section (top of file)
- [ ] Add date (e.g., "2025-11-21")
- [ ] Test with sample batch before promoting to README

### When Promoting to Production

- [ ] Update `README.md` with new agent
- [ ] Move ⭐ RECOMMENDED marker to new version
- [ ] Keep old version description in README (under "Archive & History")
- [ ] Archive old version to `archive/2025-11-21/` or new date folder
- [ ] Create/update `MIGRATION.md` with deprecation note

### Verification

- [ ] All tests pass
- [ ] No broken links in README
- [ ] Archive directory contains old version
- [ ] MIGRATION.md documents the change
- [ ] Git commit message references the version change

---

## Version History Examples

### Western Painting Timeline
```
v1.0 (2025-10-24) - Initial metadata agent
  ↓
v1.1 (2025-10-24) - Added academic quality validation
  ↓
v1.2 (2025-10-24) - Enhanced reference URL capture
  ↓
v1.3 (2025-10-25) - Academic-grade with URL standards
  ↓
v2.0 (2025-11-10) ⭐ CURRENT - Quality-aligned bilingual, 85+ enforcement
```

### Japanese Painting Timeline
```
v1.0 (2025-10-24) - Initial metadata agent
  ↓
v1.1 (2025-10-26) - Metadata enhancements
  ↓
v1.2 (2025-10-27) ⭐ CURRENT - Optimized parallel config, performance improvements
```

### Indian Painting Timeline
```
v1.0 (2025-11-16) ⭐ ACTIVE (8.1% complete) - New Rasa Theory framework, IN_L1-L5
  ↓
[Future: v1.1 or v2.0 depending on scope of next improvement]
```

---

## Future Considerations

### When to Plan v3.0 for Western Agent

Consider next major version when:
- [ ] New dimension set (WE_L1-L5_D1-D30 instead of current D1-D22)
- [ ] Scope expansion (add English prose critique beyond current bilingual)
- [ ] New evaluation framework adoption (e.g., multi-modal comparison)
- [ ] Breaking schema changes (new JSON structure)

### Multi-Version Management (If Required)

If we ever need to maintain 2+ versions simultaneously:
1. Create explicit "active" vs "legacy" markers in README
2. Document which batches use which version
3. Set deprecation deadline ("v1.3 support ends 2025-12-31")
4. Migrate users to new version by deadline
5. Then archive old version

**Preferred**: Archive immediately to keep complexity low.

---

## Questions & Answers

**Q: Can we keep multiple versions in `.claude/agents/` directory?**
A: No. Recommend archiving old version when new one is promoted. If historical reference needed, user can check `archive/` folder.

**Q: Should we re-version the same agent if we process new batches?**
A: No. Versioning is for agent DEFINITION changes, not batch processing. Same agent v2.0 can process batches 1-100 without version change.

**Q: What if we need to support old version for backward compatibility?**
A: User can reference `archive/2025-11-21/western_painting_agent_v1.3.md` directly. We don't run 2 versions in parallel.

**Q: How do we handle Korean or Korean reclassification agent versions?**
A: Same rules apply. Create `korean_painting_agent_v1.0.md` if/when Korean agent is added. Use `korean_reclassification_agent.md` for reclassification (no versioning).

---

**Policy Version**: 1.0 (2025-11-21)
**Last Updated**: 2025-11-21
**Maintained By**: VULCA 2.0 Development Team
