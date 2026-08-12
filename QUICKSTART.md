# Quick Start

Install the skill, then ask your assistant to use it for a blind watermarking task.

## 1. Copy The Skill

```bash
mkdir -p ~/.codex/skills
cp -r blindwatermark-skill ~/.codex/skills/
```

## 2. Invoke It

```text
Use blindwatermark-skill to help me embed and verify an invisible watermark for this image.
```

## 3. What The Assistant Should Do

- inspect the user's files and constraints
- suggest or create the needed local commands/scripts
- preserve extraction metadata
- verify extraction when possible
- explain limitations clearly
