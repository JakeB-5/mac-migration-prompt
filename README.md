# Mac Migration Prompt for Claude Code

Paste a single prompt into [Claude Code](https://claude.ai/code), and it will automatically scan your current Mac environment and generate a complete migration project for your new Mac.

No manual work. No checklists. Just one prompt.

## How It Works

1. Open Claude Code on your **current Mac**
2. Copy & paste the prompt from [`prompt-en.md`](./prompt-en.md) (English) or [`prompt-ko.md`](./prompt-ko.md) (Korean)
3. Claude Code will:
   - Scan your installed tools, apps, dotfiles, runtimes, IDE extensions, and macOS preferences
   - Generate a personalized `setup.sh`, `Brewfile`, dotfiles backup, and more
   - Create a verification report (what auto-migrates vs. what needs manual transfer)
   - Push everything to a private GitHub repo
4. On your **new Mac**: clone the repo → run `bash setup.sh` → done

## What Gets Captured

| Category | Examples |
|----------|---------|
| Package manager | Homebrew formulae & casks |
| Dotfiles | `.zshrc`, `.gitconfig`, `.gitignore_global` |
| Runtimes | Node.js (nvm), Bun, Java (JDK), Python, Ruby |
| Global packages | npm global packages |
| macOS settings | Key repeat, Dock, trackpad, Finder |
| App preferences | iTerm2, Rectangle, etc. (plist backup) |
| CLI tools | gh CLI config & aliases |
| Claude Code | settings.json, global CLAUDE.md, plugins, MCP servers |
| IDE | Extension list (VS Code / Cursor) |

## What It Won't Do

- Commit sensitive files (SSH keys, API keys, PEM files) — flagged for manual transfer
- Include corporate security software or separately licensed apps (Adobe, Office)
- Transfer git projects without remotes — flagged as high-risk items

## Requirements

- macOS
- [Claude Code](https://claude.ai/code) installed
- [Homebrew](https://brew.sh) installed (for scanning)

## Prompts

| Language | File |
|----------|------|
| English | [`prompt-en.md`](./prompt-en.md) |
| Korean | [`prompt-ko.md`](./prompt-ko.md) |

## License

MIT
