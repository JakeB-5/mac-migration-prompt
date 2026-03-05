# Mac Migration Prompt

Paste a single prompt into any AI coding assistant, and it will automatically scan your current Mac environment and generate a complete migration project for your new Mac.

No manual work. No checklists. Just one prompt.

## Supported AI Coding Assistants

| Tool | Status |
|------|--------|
| [Claude Code](https://claude.ai/code) | Tested |
| [OpenAI Codex CLI](https://github.com/openai/codex) | Compatible |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Compatible |
| [Aider](https://aider.chat) | Compatible |
| Any terminal-based AI with shell access | Compatible |

## How It Works

1. Open your AI coding assistant on your **current Mac**
2. Copy & paste the prompt from [`prompt-en.md`](./prompt-en.md) (English) or [`prompt-ko.md`](./prompt-ko.md) (Korean)
3. The AI will:
   - Scan your installed tools, apps, dotfiles, runtimes, IDE extensions, and macOS preferences
   - Generate a personalized `setup.sh`, `Brewfile`, dotfiles backup, and more
   - Create a verification report (what auto-migrates vs. what needs manual transfer)
   - Push everything to a private GitHub repo
4. On your **new Mac**: clone the repo → run `bash setup.sh` → done

## What Gets Captured

| Category | Examples |
|----------|---------|
| Package managers | Homebrew, pip, gem, cargo, go, composer, npm, pnpm, yarn |
| Shell & dotfiles | `.zshrc`, `.bashrc`, fish config, oh-my-zsh, starship, tmux |
| Git config | `.gitconfig`, `.gitignore_global`, gh CLI aliases |
| Runtimes | Node.js (nvm/fnm), Bun, Python (pyenv/conda), Ruby (rbenv/rvm), Java, Go, Rust, Deno, Flutter |
| AI coding tools | Claude Code, OpenAI Codex, Aider, Gemini CLI, GitHub Copilot, Cursor AI, Windsurf, Cody |
| Container & cloud | Docker, kubectl, Terraform, AWS CLI, gcloud, Helm |
| Databases | PostgreSQL, MySQL, Redis, MongoDB |
| IDE & editors | VS Code, Cursor, Neovim, JetBrains (extensions + settings) |
| macOS settings | Key repeat, Dock, trackpad, Finder, dark mode, spelling correction |
| App preferences | iTerm2, Rectangle, Raycast, Karabiner (plist backup) |
| Fonts | User-installed fonts |
| Projects | Git remote audit (flags projects without remotes as high-risk) |

## What It Won't Do

- Commit sensitive files (SSH keys, API keys, PEM files) — flagged for manual transfer
- Include corporate security software or separately licensed apps (Adobe, Office)
- Transfer git projects without remotes — flagged as high-risk items

## Requirements

- macOS (Apple Silicon and Intel supported)
- Any AI coding assistant with terminal/shell access
- [Homebrew](https://brew.sh) installed (recommended, for scanning)

## Prompts

| Language | File |
|----------|------|
| English | [`prompt-en.md`](./prompt-en.md) |
| Korean | [`prompt-ko.md`](./prompt-ko.md) |

## Generated Project Structure

After running the prompt, you'll get a project like:

```
new-mac/
├── README.md                # Execution guide + verification report
├── CLAUDE.md                # AI assistant guide
├── Brewfile                 # Homebrew packages & apps
├── setup.sh                 # One-click automated setup
├── dotfiles/                # Shell, git, app configs
├── global-packages/         # npm, pip, gem, cargo package lists
├── ai-config/               # AI tool settings & configs
└── app-prefs/               # Exported app preference plists
```

## Contributing

Found a tool or config that should be included in the scan? Open an issue or PR!

## License

MIT
