# brainforge

**BrainForge**: Step stacks for Claude mastery, project development and research. Auto-used whenever a request matches.

Every stack ends with **Lean & efficient**: fewest tokens and usage, least memory and energy. Order can vary; skip no step.

| Stack | Steps |
|---|---|
| Make Claude Smarter | 13 |
| Project Development | 14 |
| Research | 12 |

<p><img src="assets/01-claude-mastery.png" width="31%"> <img src="assets/02-project-development.png" width="31%"> <img src="assets/03-research.png" width="31%"></p>

## Install

Works on Claude (chat and Claude Code), ChatGPT (chat and Codex), and any agent that supports the open Agent Skills standard.

**Claude.ai (chat):** download [`dist/brainforge.zip`](dist/brainforge.zip), then Settings → Capabilities → Skills → Upload.

**Claude Code:**
```
/plugin marketplace add banabhai/brainforge
/plugin install brainforge@brainforge
```

**ChatGPT (chat):** download the zip, then Skills → Create → Upload from your computer.

**Codex / ChatGPT desktop:**
```
codex plugin marketplace add banabhai/brainforge
```

**Other agents (Cursor, Gemini CLI, Copilot, ...):**
```
npx skills add banabhai/brainforge
```

Pairs well with [build-stack-right](https://github.com/banabhai/buildright-skill), [brainforge](https://github.com/banabhai/brainforge), [studio-stack](https://github.com/banabhai/studio-stack) and [iron-moat](https://github.com/banabhai/iron-moat).

## License

MIT
