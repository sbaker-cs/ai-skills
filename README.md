# ai-skills

## Installing the marketplace

The skills in this repository are published as a plugin marketplace for both Claude Code and GitHub Copilot CLI.

### Claude Code

Add the marketplace:
```
/plugin marketplace add https://github.com/sbaker-cs/ai-skills
```

> **Note:** If installation fails, close VS Code first. VS Code may lock files that prevent the marketplace from being installed.

Then browse and enable individual skills:
```
/plugin
```

Apply changes:
```
/reload-plugins
```

### GitHub Copilot CLI

Add the marketplace:
```bash
copilot plugin marketplace add sbaker-cs/ai-skills
```
