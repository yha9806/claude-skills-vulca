# Claude Skills for VULCA

Custom agents, commands, and skills for the VULCA (Vision-Language Model Cultural Art Critique) project.

## Structure

```
.
├── agents/          # Custom subagents for Task tool
├── commands/        # Slash commands (/cite-manager, /verify-l5, etc.)
├── skills/          # Multi-file skills with SKILL.md definitions
├── hooks/           # Git-style hooks (pre/post tool execution)
└── archive/         # Deprecated configurations
```

## Agents (15 active)

| Agent | Purpose |
|-------|---------|
| `chinese-painting-critique-agent` | Generate bilingual critiques for Chinese paintings |
| `japanese-image-critique-agent` | Japanese art critique with Mono no aware aesthetics |
| `korean-painting-critique-agent` | Korean art with Joseon dynasty context |
| `indian-bilingual-agent-v3` | Indian art with Rasa theory |
| `islamic-bilingual-agent` | Persian miniatures and Islamic art |
| `mural-bilingual-agent` | Cave paintings (Dunhuang, Ajanta) |
| `western-image-critique-agent` | Western art history critiques |
| `hermitage-dimension-agent` | Hermitage collection L1-L5 extraction |
| `*-translation-agent` | EN↔ZH translation for each culture |

## Commands

| Command | Description |
|---------|-------------|
| `/cite-manager` | BibTeX verification with official sources |
| `/verify-l5` | L5 philosophical accuracy validation |
| `/overleaf-upload` | Playwright-based Overleaf automation |
| `/western-batch` | Batch processing for Western art |
| `/complete-bilingual` | L1-L5 coverage orchestration |

## Skills

| Skill | Description |
|-------|-------------|
| `batch-orchestrator` | Multi-agent batch task coordination |
| `culture-batch-generator` | Culture-specific critique generation |
| `lancedb-merger` | Database ingestion gateway |
| `overleaf-upload` | File upload with compilation verification |
| `western-batch-generator` | Western expansion workflow |

## Usage

Copy to your project's `.claude/` directory:

```bash
cp -r agents/ commands/ skills/ /path/to/project/.claude/
```

## License

MIT - Part of VULCA 2.0 Research Project
