# Mac Migration Prompt (English)

Copy everything below the line and paste it into any AI coding assistant (Claude Code, Codex, OpenCode, Gemini CLI, Aider, etc.) on your current Mac.

---

```
Analyze my current Mac's entire development environment and create an automated migration project at ~/projects/new-mac.

Follow these steps in order:

## Step 1: Scan Current Environment

Investigate ALL of the following categories. Skip items that don't exist — only capture what's actually installed.

### Package Managers & Installed Packages
- brew list --formula / brew list --cask
- pip3 list --user (Python user packages)
- gem list --local (Ruby gems)
- cargo install --list (Rust crates)
- go env GOPATH && ls "$(go env GOPATH)/bin" (Go binaries)
- composer global show (PHP global packages)
- npm list -g --depth=0 (Node global packages)
- pnpm list -g (pnpm global packages if pnpm exists)
- yarn global list (yarn global packages if yarn exists)

### Shell & Dotfiles
- echo $SHELL (current shell)
- cat ~/.zshrc or ~/.bashrc or ~/.config/fish/config.fish
- cat ~/.zprofile or ~/.bash_profile
- cat ~/.aliases or custom alias files
- ls ~/.oh-my-zsh/custom/ (oh-my-zsh custom plugins/themes)
- starship config if starship is installed: cat ~/.config/starship.toml
- cat ~/.tmux.conf
- cat ~/.vimrc or ~/.config/nvim/init.lua (Neovim config)

### Git Configuration
- cat ~/.gitconfig
- cat ~/.gitignore_global
- cat ~/.config/gh/config.yml (gh CLI config and aliases)
- git config --global --list

### SSH & Security
- ls ~/.ssh/ (key files, config)
- cat ~/.ssh/config (SSH host aliases)
- gpg --list-keys (GPG keys existence)

### Language Runtimes & Version Managers
- node -v / nvm ls / fnm list (Node.js)
- bun --version
- python3 --version / pyenv versions / conda info --envs
- ruby --version / rbenv versions / rvm list
- java -version / /usr/libexec/java_home -V
- go version
- rustc --version / rustup show
- php --version
- dotnet --list-sdks
- swift --version
- deno --version
- flutter --version

### AI Coding Tools
- claude --version (Claude Code)
- cat ~/.claude/settings.json (Claude Code settings)
- cat ~/.claude/CLAUDE.md (Claude Code global instructions)
- ls ~/.claude/plugins/ (Claude Code plugins)
- codex --version (OpenAI Codex CLI)
- cat ~/.codex/config.json or ~/.codex/instructions.md
- aider --version (Aider)
- cat ~/.aider.conf.yml
- GitHub Copilot: check IDE extension lists
- Cursor AI: check ~/.cursor/ or Cursor settings
- cat ~/.config/gemini/settings.json or similar (Gemini CLI)
- Windsurf/Codeium/Continue/Cody: check IDE extensions and configs
- Any MCP server configurations

### Container & Cloud Tools
- docker --version / docker context ls / docker volume ls
- kubectl version --client / cat ~/.kube/config (existence only, not contents)
- terraform --version
- aws --version / ls ~/.aws/ (existence only)
- gcloud --version / ls ~/.config/gcloud/ (existence only)
- helm version
- minikube version

### Database Tools
- psql --version
- mysql --version
- redis-cli --version
- mongosh --version

### IDE & Editors
- code --list-extensions (VS Code)
- cursor --list-extensions (Cursor)
- cat ~/Library/Application\ Support/Code/User/settings.json
- cat ~/Library/Application\ Support/Cursor/User/settings.json
- ls ~/Library/Application\ Support/Code/User/snippets/
- ls ~/.config/nvim/ (Neovim)
- ls for JetBrains configs

### Applications
- ls /Applications/
- Identify: dev tools, productivity, communication, design, browsers

### macOS System Preferences
- defaults read -g InitialKeyRepeat / KeyRepeat
- defaults read com.apple.dock autohide / tilesize / orientation
- defaults read com.apple.finder ShowPathbar / AppleShowAllFiles
- defaults read NSGlobalDomain AppleShowAllExtensions
- defaults read com.apple.AppleMultitouchTrackpad Clicking
- defaults read com.apple.AppleMultitouchTrackpad TrackpadThreeFingerDrag
- defaults read NSGlobalDomain NSAutomaticSpellingCorrectionEnabled
- defaults read NSGlobalDomain AppleInterfaceStyle (dark mode)

### App Preferences (plist)
- iTerm2: ~/Library/Preferences/com.googlecode.iterm2.plist
- Rectangle: ~/Library/Preferences/com.knollsoft.Rectangle.plist
- Raycast: check ~/Library/Preferences/com.raycast.*
- Karabiner: ~/.config/karabiner/
- Any other customized app preferences

### Fonts
- ls ~/Library/Fonts/

### Projects
- ls ~/projects/ or ~/dev/ or ~/code/ or ~/workspace/ (common project dirs)
- For each project: check if git remote exists (flag projects WITHOUT remotes as high risk)

### User Launch Agents
- ls ~/Library/LaunchAgents/
- crontab -l

## Step 2: Generate Project

Based on scan results, create ~/projects/new-mac with these files:

### Core files:
- **Brewfile**: All formulae + casks from current install. Exclude corporate security software, separately-licensed apps (Adobe, Office), and OS-bundled apps.
- **setup.sh**: Idempotent (safe to run multiple times) automation script covering:
  1. Xcode Command Line Tools
  2. Homebrew install → brew bundle
  3. Dotfiles restoration (all discovered dotfiles)
  4. Shell setup (oh-my-zsh, starship, fish plugins, etc. if present)
  5. SSH key generation
  6. Runtime installation (only runtimes found in scan — Node via nvm/fnm, Python via pyenv, Ruby via rbenv, Java, Go, Rust, etc.)
  7. Global package installation (npm, pip, gem, cargo, etc.)
  8. macOS preferences restoration (using exact current values)
  9. App preference restoration (plist files)
  10. Git LFS initialization
  11. AI coding tool setup (Claude Code, Codex, Aider, Gemini CLI, etc. — install + restore config)
  12. Container/cloud tool config (Docker, kubectl, AWS, gcloud, etc.)
  13. Font installation (if user fonts found)
- **dotfiles/**: Exact copy of all discovered config files
- **global-packages/**: Package lists per ecosystem (npm-packages.txt, pip-packages.txt, etc.)
- **ai-config/**: AI tool configurations (Claude settings, Codex config, Aider config, etc.)
- **app-prefs/**: Exported plist files for customized apps
- **CLAUDE.md**: Project guide for Claude Code (or equivalent for other AI tools)
- **README.md**: Step-by-step execution guide, project structure, setup.sh step table, manual checklist, verification report

## Step 3: Verification Report

Include in README.md:

### Auto-migrated by setup.sh (table format)
List every item with status.

### Requires manual transfer (USB/AirDrop/encrypted):
- Git projects WITHOUT remotes (highest risk — data loss if this Mac dies!)
- SSH keys, PEM keys, certificates
- GPG private keys
- Config files containing API keys or tokens (list which files)
- Cloud credentials (~/.aws/, ~/.kube/, etc.)
- AI tool API keys
- Docker volumes with important data
- Database data that can't be recreated
- Binary plist files that couldn't be exported

### Not needed (reinstall/re-auth is sufficient):
- Packages that will be reinstalled by setup.sh
- OAuth tokens that can be re-authenticated
- Cache files

## Step 4: Git Init & Push

- git init → set branch to main → commit all
- Create PRIVATE GitHub repo → push
- Print the repo URL

## Important rules:
- NEVER commit sensitive information (SSH keys, API keys, passwords, tokens, credentials)
- setup.sh MUST be idempotent — safe to run multiple times
- Exclude corporate security software from Brewfile
- Exclude separately-licensed apps (Adobe, MS Office, Parallels) — note them in README
- chmod +x on setup.sh
- All plist exports should use plutil -convert xml1 for portability
- Use the user's actual git name/email from .gitconfig for SSH keygen
- Detect Apple Silicon vs Intel and handle architecture differences in setup.sh
```
