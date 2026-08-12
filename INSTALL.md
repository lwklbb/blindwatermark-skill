# Installation

Copy the project directory into a skills folder.

## Global Install

```bash
mkdir -p ~/.codex/skills
cp -r blindwatermark-skill ~/.codex/skills/
```

## Project-Local Install

```bash
mkdir -p .codex/skills
cp -r blindwatermark-skill .codex/skills/
```

The file that matters to the assistant runtime is:

```text
blindwatermark-skill/SKILL.md
```

This repository only installs the skill. Runtime package installation belongs to the project where the watermarking task is performed.
