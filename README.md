# llmstxt-skills-creator

Claude Code commands for creating high-quality skills from documentation URLs.

## Overview

This workflow helps you create Claude Code skills by:
1. Extracting comprehensive documentation from URLs into `llms.txt`
2. Converting `llms.txt` into structured skills

## Installation

Copy the command files to your Claude Code commands directory:

```bash
cp .claude/commands/*.md ~/.claude/commands/
```

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Claude in Chrome](https://chromewebstore.google.com/detail/claude-in-chrome/abkofepmojpkpahglfngfeollnkmdplh) browser extension (for URL extraction)

## Usage

### Step 1: Generate llms.txt from URLs

```
/create-llms-for-skills <url1> [url2] [url3] [requirements]
```

**Examples:**

```bash
# Single URL
/create-llms-for-skills https://tanstack.com/query/latest/docs/overview

# Multiple URLs
/create-llms-for-skills https://docs.example.com/api https://docs.example.com/guide

# With additional requirements
/create-llms-for-skills https://docs.example.com/api focus on React hooks
```

**Output:** `~/tmp/{timestamp}-llms.txt`

### Step 2: Create Skills from llms.txt

```
/create-skills-via-llms <topic> <llms_path> [version] [description]
```

**Examples:**

```bash
# Basic usage
/create-skills-via-llms tanstack-query ~/tmp/202501151200-llms.txt

# With version
/create-skills-via-llms drizzle ~/tmp/202501151200-llms.txt 0.38.0

# With version and description
/create-skills-via-llms seaorm ~/tmp/202501151200-llms.txt 1.0.0 "focus on PostgreSQL"
```

**Output:** Skills created in `~/.claude/skills/{topic}-*/`

## Workflow Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Documentation  │     │    llms.txt     │     │     Skills      │
│      URLs       │ ──▶ │   (extracted)   │ ──▶ │  (structured)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
   create-llms-           ~/tmp/xxx-            ~/.claude/skills/
   for-skills              llms.txt              {topic}-*/
```

## Skill Structure

Each generated skill follows this structure:

```
~/.claude/skills/{topic}-{feature}/
├── SKILL.md           # Main skill file (<200 lines)
└── references/        # Detailed documentation
    ├── api.md
    └── guide.md
```

## License

MIT
