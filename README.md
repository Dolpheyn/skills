# Skills

My agent skills, straight from my agent's SOUL. Small, editable, composable. They work with any model.

## Install

Pick one route per agent. Installing both gives you every skill twice.

### Claude Code

```bash
claude plugin marketplace add Dolpheyn/skills
claude plugin install dolpheyn-skills@dolpheyn
```

Reinstall after a version bump in `.claude-plugin/plugin.json`.

### Codex

```bash
codex plugin marketplace add Dolpheyn/skills
codex plugin add dolpheyn-skills@dolpheyn
```

### GitHub Copilot (CLI and VS Code)

```bash
copilot plugin marketplace add Dolpheyn/skills
copilot plugin install dolpheyn-skills@dolpheyn
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/Dolpheyn/skills`.

### Gemini CLI (manual updates)

```bash
gemini skills install https://github.com/Dolpheyn/skills.git --path skills/productivity
```

### Any other agent, or editable files (manual updates)

```bash
npx skills@latest add Dolpheyn/skills
```

Or one skill at a time:

```bash
npx skills@latest add Dolpheyn/skills --skill=icc-talk
```

### Hermes

```bash
git clone https://github.com/Dolpheyn/skills.git ~/skills
ln -s ~/skills/skills/productivity/icc-talk ~/.hermes/skills/icc-talk
```

Update with `git -C ~/skills pull`.

## Reference

### Productivity

**Model-invoked**

- **[icc-talk](./skills/productivity/icc-talk/SKILL.md)**: Talk in inner-circle colloquial English, not exam prose. The rules, plus 30 side-by-side formal vs colloquial pairs in [contrasts.md](./skills/productivity/icc-talk/contrasts.md).
