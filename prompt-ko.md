# Mac 이전 프롬프트 (한국어)

아래 구분선 이후의 내용 전체를 복사하여 기존 맥의 AI 코딩 어시스턴트 (Claude Code, Codex, OpenCode, Gemini CLI, Aider 등)에 붙여넣으세요.

---

```
현재 맥의 전체 개발 환경을 분석해서 새 맥북으로 이전하기 위한 자동화 프로젝트를 ~/projects/new-mac 에 생성해줘.

아래 순서대로 진행:

## 1단계: 현재 환경 스캔

아래 모든 카테고리를 조사해줘. 존재하지 않는 항목은 건너뛰고, 실제 설치된 것만 캡처.

### 패키지 매니저 & 설치된 패키지
- brew list --formula / brew list --cask
- pip3 list --user (Python 사용자 패키지)
- gem list --local (Ruby gems)
- cargo install --list (Rust crates)
- go env GOPATH && ls "$(go env GOPATH)/bin" (Go 바이너리)
- composer global show (PHP 글로벌 패키지)
- npm list -g --depth=0 (Node 글로벌 패키지)
- pnpm list -g (pnpm 글로벌 패키지, 설치된 경우)
- yarn global list (yarn 글로벌 패키지, 설치된 경우)

### 셸 & Dotfiles
- echo $SHELL (현재 셸)
- cat ~/.zshrc 또는 ~/.bashrc 또는 ~/.config/fish/config.fish
- cat ~/.zprofile 또는 ~/.bash_profile
- cat ~/.aliases 또는 커스텀 alias 파일
- ls ~/.oh-my-zsh/custom/ (oh-my-zsh 커스텀 플러그인/테마)
- starship 설치 시: cat ~/.config/starship.toml
- cat ~/.tmux.conf
- cat ~/.vimrc 또는 ~/.config/nvim/init.lua (Neovim 설정)

### Git 설정
- cat ~/.gitconfig
- cat ~/.gitignore_global
- cat ~/.config/gh/config.yml (gh CLI 설정 및 aliases)
- git config --global --list

### SSH & 보안
- ls ~/.ssh/ (키 파일, config)
- cat ~/.ssh/config (SSH 호스트 별칭)
- gpg --list-keys (GPG 키 존재 여부)

### 언어 런타임 & 버전 매니저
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

### AI 코딩 도구
- claude --version (Claude Code)
- cat ~/.claude/settings.json (Claude Code 설정)
- cat ~/.claude/CLAUDE.md (Claude Code 글로벌 지침)
- ls ~/.claude/plugins/ (Claude Code 플러그인)
- codex --version (OpenAI Codex CLI)
- cat ~/.codex/config.json 또는 ~/.codex/instructions.md
- aider --version (Aider)
- cat ~/.aider.conf.yml
- GitHub Copilot: IDE 확장 목록에서 확인
- Cursor AI: ~/.cursor/ 또는 Cursor 설정 확인
- cat ~/.config/gemini/settings.json 등 (Gemini CLI)
- Windsurf/Codeium/Continue/Cody: IDE 확장 및 설정 확인
- MCP 서버 설정

### 컨테이너 & 클라우드 도구
- docker --version / docker context ls / docker volume ls
- kubectl version --client / cat ~/.kube/config (존재 여부만)
- terraform --version
- aws --version / ls ~/.aws/ (존재 여부만)
- gcloud --version / ls ~/.config/gcloud/ (존재 여부만)
- helm version
- minikube version

### 데이터베이스 도구
- psql --version
- mysql --version
- redis-cli --version
- mongosh --version

### IDE & 에디터
- code --list-extensions (VS Code)
- cursor --list-extensions (Cursor)
- cat ~/Library/Application\ Support/Code/User/settings.json
- cat ~/Library/Application\ Support/Cursor/User/settings.json
- ls ~/Library/Application\ Support/Code/User/snippets/
- ls ~/.config/nvim/ (Neovim)
- JetBrains 설정 확인

### 설치된 앱
- ls /Applications/
- 분류: 개발 도구, 생산성, 커뮤니케이션, 디자인, 브라우저

### macOS 시스템 설정
- defaults read -g InitialKeyRepeat / KeyRepeat
- defaults read com.apple.dock autohide / tilesize / orientation
- defaults read com.apple.finder ShowPathbar / AppleShowAllFiles
- defaults read NSGlobalDomain AppleShowAllExtensions
- defaults read com.apple.AppleMultitouchTrackpad Clicking
- defaults read com.apple.AppleMultitouchTrackpad TrackpadThreeFingerDrag
- defaults read NSGlobalDomain NSAutomaticSpellingCorrectionEnabled
- defaults read NSGlobalDomain AppleInterfaceStyle (다크 모드)

### 앱 설정 (plist)
- iTerm2: ~/Library/Preferences/com.googlecode.iterm2.plist
- Rectangle: ~/Library/Preferences/com.knollsoft.Rectangle.plist
- Raycast: ~/Library/Preferences/com.raycast.* 확인
- Karabiner: ~/.config/karabiner/
- 기타 커스텀 설정된 앱

### 폰트
- ls ~/Library/Fonts/

### 프로젝트
- ls ~/projects/ 또는 ~/dev/ 또는 ~/code/ 또는 ~/workspace/ (일반적인 프로젝트 디렉토리)
- 각 프로젝트별: git remote 존재 여부 확인 (리모트 없는 프로젝트는 고위험으로 표시)

### 사용자 Launch Agents
- ls ~/Library/LaunchAgents/
- crontab -l

## 2단계: 프로젝트 생성

스캔 결과를 바탕으로 ~/projects/new-mac 에 다음 파일들을 생성:

### 핵심 파일:
- **Brewfile**: 현재 설치된 모든 formula + cask. 회사 보안 프로그램, 별도 라이선스 앱(Adobe, Office), OS 번들 앱은 제외.
- **setup.sh**: 멱등성 보장 (여러 번 실행해도 안전한) 자동화 스크립트:
  1. Xcode Command Line Tools
  2. Homebrew 설치 → brew bundle
  3. Dotfiles 복원 (발견된 모든 dotfiles)
  4. 셸 설정 (oh-my-zsh, starship, fish 플러그인 등 — 있는 경우만)
  5. SSH 키 생성
  6. 런타임 설치 (스캔에서 발견된 것만 — Node via nvm/fnm, Python via pyenv, Ruby via rbenv, Java, Go, Rust 등)
  7. 글로벌 패키지 설치 (npm, pip, gem, cargo 등)
  8. macOS 환경설정 복원 (현재 정확한 값 사용)
  9. 앱 설정 복원 (plist 파일)
  10. Git LFS 초기화
  11. AI 코딩 도구 설정 (Claude Code, Codex, Aider, Gemini CLI 등 — 설치 + 설정 복원)
  12. 컨테이너/클라우드 도구 설정 (Docker, kubectl, AWS, gcloud 등)
  13. 폰트 설치 (사용자 폰트 발견 시)
- **dotfiles/**: 발견된 모든 설정 파일의 정확한 복사본
- **global-packages/**: 생태계별 패키지 목록 (npm-packages.txt, pip-packages.txt 등)
- **ai-config/**: AI 도구 설정 (Claude settings, Codex config, Aider config 등)
- **app-prefs/**: 커스텀 설정된 앱의 내보낸 plist 파일
- **CLAUDE.md**: 이 프로젝트용 Claude Code 가이드 (또는 다른 AI 도구용 동등 파일)
- **README.md**: 단계별 실행 가이드, 프로젝트 구조, setup.sh 단계 테이블, 수동 체크리스트, 검증 리포트

## 3단계: 검증 리포트

README.md에 포함:

### setup.sh로 자동 이전되는 것 (테이블 형식)
모든 항목의 상태를 나열.

### 별도 이전 필요 (USB/AirDrop/암호화):
- 리모트가 없는 git 프로젝트 (최고 위험 — 이 맥이 고장나면 데이터 유실!)
- SSH 키, PEM 키, 인증서
- GPG 개인 키
- API 키 또는 토큰이 포함된 설정 파일 (어떤 파일인지 나열)
- 클라우드 자격증명 (~/.aws/, ~/.kube/ 등)
- AI 도구 API 키
- 중요 데이터가 있는 Docker 볼륨
- 재생성 불가능한 데이터베이스 데이터
- 내보내기 불가능한 바이너리 plist 파일

### 불필요한 것 (재설치/재인증으로 충분):
- setup.sh가 재설치할 패키지
- 재인증 가능한 OAuth 토큰
- 캐시 파일

## 4단계: git 초기화 & push

- git init → branch를 main으로 설정 → 전체 커밋
- PRIVATE GitHub 레포 생성 → push
- 레포 URL 출력

## 주의사항:
- 민감 정보(SSH 키, API 키, 비밀번호, 토큰, 자격증명)는 절대 커밋하지 말 것
- setup.sh는 반드시 멱등성 유지 — 여러 번 실행해도 안전하게
- 회사 보안 프로그램은 Brewfile에서 제외
- 별도 라이선스 앱(Adobe, MS Office, Parallels)은 제외 — README에 메모
- setup.sh에 chmod +x 실행 권한 부여
- 모든 plist 내보내기는 plutil -convert xml1 사용 (이식성)
- SSH keygen에 .gitconfig의 실제 사용자 이름/이메일 사용
- Apple Silicon vs Intel 감지하여 setup.sh에서 아키텍처 차이 처리
```
