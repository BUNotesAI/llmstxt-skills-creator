---
description: Generate comprehensive llms.txt from URLs using Claude in Chrome
argument-hint: <urls> [requirements]
---

# Create llms.txt from URLs

Use the Claude in Chrome browser extension to access target URLs, extract content, and generate comprehensive llms.txt files.

Arguments: $ARGUMENTS
- First argument(s): urls (required) - one or more URLs, space-separated
- Last argument: requirements (optional) - additional requirements or instructions (if the last argument is not a URL)

---

## Instructions

### 1. Parse Arguments

From `$ARGUMENTS`, parse:
- Identify all URLs (starting with http:// or https://)
- Remaining content serves as additional requirements

### 2. Browser Setup

Use Claude in Chrome MCP tools:

```
1. mcp__claude-in-chrome__tabs_context_mcp - Get browser context
2. mcp__claude-in-chrome__tabs_create_mcp - Create new tab
```

### 3. Extract Content from Each URL

For each URL:

```
1. mcp__claude-in-chrome__navigate - Navigate to target URL
2. mcp__claude-in-chrome__get_page_text - Extract page text content
3. If more structural info needed, use mcp__claude-in-chrome__read_page
4. Identify important internal links on the page, follow if necessary
```

**Extraction focus**:
- Core concepts and principles
- API function signatures and parameter descriptions
- Code examples (complete and runnable)
- Configuration options and best practices
- Common patterns and use cases

### 4. Generate llms.txt

Consolidate all content and generate in the following format:

````markdown
# {Framework/Library Name}

> {One-line description}

---

## Source: {URL 1}

### Overview
{Detailed explanation of core concepts}

### API Reference
#### {Module/Function Name}
```{language}
// Function signature
function example(param: Type): ReturnType
```
- **param**: Parameter description
- **Returns**: Return value description

### Code Examples
```{language}
// Complete code example
...
```

### Key Patterns
- Pattern 1: Description
- Pattern 2: Description

---

## Source: {URL 2}
{Repeat above structure}
````

### 5. Save Output

```bash
# Generate timestamp
timestamp=$(date +%Y%m%d%H%M)

# Save location
~/tmp/${timestamp}-llms.txt
```

Inform the user of the file path after output is complete.

---

## Quality Requirements

- [ ] Comprehensive content: Include actual API descriptions and code examples, not just navigation headers
- [ ] Clear sources: Mark source URL for each section
- [ ] Complete structure: Maintain the hierarchy of the original documentation
- [ ] Usable code: Example code should be complete and runnable
- [ ] Consistent format: Use consistent Markdown formatting

---

## Workflow Integration

This command is the first step in the Skills creation workflow:

1. **create-llms-for-skills** (this command) → Generate llms.txt
2. **create-skills-via-llms** → Create skills based on llms.txt
