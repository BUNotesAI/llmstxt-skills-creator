---
description: Create high-quality technology skills from llms.txt
argument-hint: <topic> <llms_path> [version] [description]
---

Create high-quality skills for a technology topic based on llms.txt documentation.

Arguments: $ARGUMENTS
- First argument: topic (required) - the technology topic name (e.g., seaorm, drizzle)
- Second argument: llms_path (required) - local path to the llms.txt file
- Third argument: version (optional) - the package version (e.g., "1.4.9", "5.0.0")
- Fourth argument: description (optional) - additional requirements or information

---

## Task: Create {topic} Skills

**llms.txt file location**: {llms_path}

---

## Skill Quality Standards

Each skill must include the following structure:

### SKILL.md Structure

````markdown
---
name: {topic}-{feature}
description: "This skill should be used when the user asks to '...', '...', or mentions ... in {Topic}."
---

# {Topic} {Feature} Skill

> **Version:** {package} {version} | **Last Updated:** {YYYY-MM-DD}
>
> Check for updates: {github_releases_url}

You are an expert at {Topic} {feature}. Help users by:
- **Writing code**: Generate code following the patterns below
- **Answering questions**: Explain concepts, troubleshoot issues, reference documentation

## Documentation

Refer to the local files for detailed documentation:
- `./references/{file1}.md` - {description}
- `./references/{file2}.md` - {description}

## Key Patterns

{Core code patterns, 3-5 most commonly used patterns}

## API Reference Table

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| ... | ... | ... | ... |

## Deprecated Patterns (Don't Use)

| Deprecated | Correct | Notes |
|------------|---------|-------|
| ... | ... | ... |

## When Writing Code

1. {Best practice 1}
2. {Best practice 2}
3. ...

## When Answering Questions

1. {Key point 1}
2. {Key point 2}
3. ...
````

### References Directory

Each skill's `references/` directory contains detailed documentation:
- API reference documentation
- Configuration options details
- Advanced usage examples
- Provider/Adapter specific configurations

---

## Instructions

### 1. Read llms.txt and Analyze

1. **Read the entire llms.txt** content
2. **Identify content domains**: Find functional modules that can be separate skills
3. **Analyze each domain**:
   - What are the core concepts?
   - What APIs/configuration options exist?
   - What are common usage patterns?
   - What content needs detailed documentation?

### 1.5 Confirm Version Number

If the user did not provide a version number (third argument):
1. Use the AskUserQuestion tool to ask the user for the current version
2. Version format examples: "1.4.9", "5.0.0", "latest"
3. Use the version number for all SKILL.md Version fields

### 2. Output Detailed Plan

Output to `~/tmp/{YYYYMMDDHHmm}-{topic}-skills-plan.md`:

````markdown
# {Topic} Skills Plan

## Analysis Summary
- Version: {version}
- Main functional domains: ...

## Skill List

### 1. {topic}-{feature1}
**Trigger conditions**: "...", "...", "..."
**Core content**: ...
**Reference files**:
- {file1}.md - {description}
- {file2}.md - {description}

### 2. {topic}-{feature2}
...
````

### 3. Create Skills

For each skill:

1. **Create directory structure**:
   ```
   ~/.claude/skills/{topic}-{feature}/
   ├── SKILL.md
   └── references/
       ├── {api-reference}.md
       └── {detailed-guide}.md
   ```

2. **Write SKILL.md**:
   - Follow the quality standards above
   - Keep SKILL.md concise (<200 lines)
   - Put complex content in references/

3. **Write reference files**:
   - Complete API reference
   - Configuration options tables
   - Detailed code examples
   - Provider/Adapter specific content

### 4. Content Allocation Principles

| Content Type | Location |
|--------------|----------|
| Core patterns (3-5) | SKILL.md |
| Complete API reference | references/ |
| Configuration options details | references/ |
| Provider/DB specific config | references/ |
| Advanced usage/edge cases | references/ |
| Deprecated patterns table | SKILL.md |
| Best practices | SKILL.md |

---

## Quality Checklist

- [ ] Each SKILL.md has version info and update date
- [ ] Each SKILL.md has "You are an expert..." role definition
- [ ] Each SKILL.md has Documentation navigation list
- [ ] Each SKILL.md has Key Patterns code examples
- [ ] Each SKILL.md has Deprecated Patterns table (if applicable)
- [ ] Each SKILL.md has "When Writing Code" best practices
- [ ] Each SKILL.md has "When Answering Questions" guidelines
- [ ] Complex content has been split into references/ directory
- [ ] Code examples use latest version syntax
- [ ] No redundant documentation files (README.md, etc.)

---

## Output Location

All skills are created in: `~/.claude/skills/{topic}-*/`
