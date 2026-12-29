# Code Weaver — AI Patch Integration Tool

A small Python desktop app for reviewing and combining abbreviated code patches with an existing source file. Paste code or load files, preview the combined result, then copy it to your clipboard.

![Code Weaver interface](https://github.com/user-attachments/assets/bd6713ea-00f6-4449-a8ae-1ad2ad9be763)

## Why I built it

AI-generated updates can omit unchanged code for brevity. Code Weaver was built to make that integration step less manual and to show the assembled result before using it.

## How it works

1. Load or paste the original **master** code and the **patch**.
2. Select **Integrate & Preview** to assemble the result.
3. Review the result, then copy it to the clipboard.

The current implementation recognizes named `function name(...) { ... }` blocks. For a function that exists in the master, it uses the matching patch block unless that block contains `/* Unchanged */`; in that case, it keeps the original master block.

## Tech stack

- Python 3
- Tkinter
- ttkbootstrap

## Run locally

```bash
git clone https://github.com/thomasissamoht/Code-Weaver-AI-Patch-Integrator.git
cd Code-Weaver-AI-Patch-Integrator
python -m venv .venv
```

Activate the virtual environment, then install the UI dependency and launch the app:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS/Linux
source .venv/bin/activate

python -m pip install ttkbootstrap
python code_weaver_app.py
```

## Limitations

This is a simple text-block integration tool, not a language parser or an AI service. It expects function declarations with braces and matching names; it does not preserve patch-only functions that are absent from the master. Review the preview carefully before copying it into a project, especially for code with nested braces in strings or comments.