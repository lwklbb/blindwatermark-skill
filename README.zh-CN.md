# Blindwatermark Skill

一个用于发布 Codex/OpenCode skill 的轻量仓库，面向图片盲水印工作流。

这个项目只发布 skill 本身，不包含 Python 示例工程、演示图片、额外代码或独立文档包。

## 包含内容

- `SKILL.md`：给 AI 助手读取的核心 skill 指令。
- `INSTALL.md`：安装到本地 skills 目录的说明。
- `QUICKSTART.md`：最短使用入口。

## 目录结构

```text
blindwatermark-skill/
|-- SKILL.md
|-- README.md
|-- README.zh-CN.md
|-- INSTALL.md
|-- QUICKSTART.md
`-- .gitignore
```

## 安装

复制到全局 skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -r blindwatermark-skill ~/.codex/skills/
```

或复制到当前项目：

```bash
mkdir -p .codex/skills
cp -r blindwatermark-skill .codex/skills/
```

安装后，在对话中让助手使用 `blindwatermark-skill` 处理盲水印任务即可。

## 使用方式

你可以这样请求：

```text
使用 blindwatermark-skill 帮我给这张图片嵌入隐藏资产 ID，并验证能否提取。
```

skill 会指导助手根据你的实际工作区生成所需命令、脚本或排错步骤。
