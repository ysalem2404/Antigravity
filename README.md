# Antigravity Skills

Personal collection of AI agent skills for Antigravity.

## Included Skills

- **`skills/skill-inspector`** — Review AI agent skills before installation using NVIDIA SkillSpector and source-aware semantic review.
  - Optional CLI for automated static scanning:
    ```bash
    uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git
    ```
- **`skills/sepia`** — De-AI writing skill (v0.14.0) for fiction and professional prose (`write`, `review`, `refactor`, `recreate`).

## Usage

Copy any skill folder into your global Antigravity skills directory (`~/.gemini/config/skills/`) or into a project's `.agents/skills/` directory.
