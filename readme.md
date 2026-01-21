## Specific Setup

### For Claude Code (CLI)

Create a `.clauderc` in your project root:

```json
{
    "context_files": [
        ".claude/project-context.md",
        ".claude/coding-style.md",
        "package.json",
        "tsconfig.json"
    ],
    "ignore_patterns": [
        "node_modules/**",
        ".next/**",
        "dist/**",
        "*.log"
    ]
}
```

### For VSCode with Claude Integration

Add to `.vscode/settings.json`:

```json
{
    "claude.contextFiles": [
        ".claude/**/*.md",
        "README.md"
    ],
    "claude.autoIncludeContext": true
}
```

## Pro Tips

- **Keep it updated**: Review and update these files monthly or when patterns change
- **Reference explicitly**: In your prompts, say "Follow patterns in `.claude/api-patterns.md`"
- **Use examples**: Include actual code examples from your codebase in these docs
- **Version control**: Commit these files so the whole team benefits
- **Start small**: Begin with `project-context.md`, add others as needed

## Why This Approach Works

This setup reduces friction. Configure once, and every interaction with Claude automatically follows your standards. You'll spend far less time correcting code style and architectural mismatches.

---
### Keep Programming !!!

Author: **M. Yousuf** <br>
Date: 21-01-2026