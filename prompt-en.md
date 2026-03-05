# Mac Migration Prompt (English)

Copy everything below the line and paste it into Claude Code on your current Mac.

---

```
Analyze my current Mac's development environment and create an automated migration project at ~/projects/new-mac.

Follow these steps in order:

## Step 1: Scan Current Environment

Investigate the following:
- brew list --formula / brew list --cask (installed Homebrew packages and apps)
- cat ~/.zshrc (or ~/.bashrc)
- cat ~/.gitconfig, ~/.gitignore_global
- ls ~/.ssh/ (SSH key existence)
- nvm ls or node -v (Node.js versions)
- bun --version, python3 --version, java -version, etc. (installed runtimes)
- /usr/libexec/java_home -V (Java versions)
- npm list -g --depth=0 (global npm packages)
- cat ~/.config/gh/config.yml (gh CLI config)
- ls /Applications/ (installed apps)
- defaults read -g InitialKeyRepeat, KeyRepeat (keyboard repeat speed)
- defaults read com.apple.dock autohide (Dock settings)
- defaults read com.apple.AppleMultitouchTrackpad Clicking (trackpad settings)
- ls ~/Library/Fonts/ (user-installed fonts)
- ls ~/Library/LaunchAgents/ (user Launch Agents)
- Claude Code config: cat ~/.claude/settings.json, ~/.claude/CLAUDE.md
- IDE extensions: code --list-extensions or cursor --list-extensions
- Project directory scan: check git remote existence for each project
- Terminal app settings (iTerm2, etc.): check for plist files
- Window manager settings (Rectangle, etc.): check for plist files

## Step 2: Generate Project

Based on scan results, create the following files at ~/projects/new-mac:

### Required files:
- **Brewfile**: Generated from currently installed formulae and casks. Exclude corporate security software and unusual packages.
- **setup.sh**: Idempotent automation script including these steps:
  1. Xcode CLT installation
  2. Homebrew install → brew bundle
  3. Dotfiles restoration
  4. SSH key generation
  5. Runtime installation (Node, Bun, Java, etc. — based on what's currently installed)
  6. npm global package installation
  7. macOS preferences restoration (based on current values)
  8. App preferences restoration (iTerm2, Rectangle, etc. plist files)
  9. Git LFS initialization
  10. Claude Code install + config restore + plugins + MCP servers
- **dotfiles/**: Copy current contents of .zshrc, .gitconfig, .gitignore_global, gh-config.yml, etc.
- **npm-global-packages.txt**: Current global packages (exclude defaults like npm, corepack)
- **claude-config/**: settings.json, CLAUDE.md (from current ~/.claude/ — exclude OMC injected sections)
- **CLAUDE.md**: Claude Code guide for this project
- **README.md**: Execution guide, project structure, setup.sh step table, manual checklist

### App preference plist backup:
Copy plist files for apps with custom settings (iTerm2, Rectangle, etc.) into dotfiles/.

## Step 3: Verification Report

After generation, analyze and report:

### Auto-migrated by setup.sh (table)
### Requires manual transfer (USB/AirDrop):
- Git projects without remotes (highest risk!)
- SSH keys, PEM keys, and other sensitive files
- Config files containing API keys
- Claude Code per-project settings (~/.claude/projects/)
- Binary plist files
### Not needed (reinstall is sufficient)

## Step 4: Git Init

git init → branch main → commit → create private repo and push.

## Important:
- NEVER commit sensitive information (SSH keys, API keys, passwords) to the repo
- setup.sh must be safe to run multiple times (idempotent)
- Exclude corporate security software, Adobe, Office, and other separately licensed apps from Brewfile
- chmod +x on setup.sh
```
