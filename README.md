# Code Refactor

Intelligent file-level refactoring for React/TypeScript projects. Handles file renaming, moving, and splitting operations with intelligent analysis that automatically detects file size, component purity, and chooses the optimal refactoring strategy.

## Features

- **File Renaming** — Rename files and update all imports across the codebase automatically
- **File Moving** — Move files to different directories while keeping import paths consistent
- **File Splitting** — Split large files into smaller, focused modules (components, hooks, types, utils)
- **Component Purity Analysis** — Detect impure components and refactor them toward pure, prop-driven rendering
- **Strategy Pattern** — Auto-selects the best approach: split, extract hook, purify, rename, or move based on file analysis
- **Safe Verification** — Type-checks, lints, and confirms no broken imports after every refactor

## Installation

```bash
npx skills add Muhamed-Ragab/code-refactor
```

## Usage

Once installed, the skill activates automatically when you mention:
- "rename file" / "move file" / "split file"
- "extract to new file" / "restructure codebase" / "organize files"
- "refactor file structure" / "make component pure" / "extract logic to hook"

The skill analyzes the target file (size, component purity, inline logic) and applies the matching strategy while updating every referencing import.

## Compatibility

Works with Claude Code, Cursor, Windsurf, and other AI coding agents that support skills.
