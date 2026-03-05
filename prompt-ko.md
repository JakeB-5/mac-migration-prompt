# Mac 이전 프롬프트 (한국어)

아래 구분선 이후의 내용 전체를 복사하여 기존 맥의 Claude Code에 붙여넣으세요.

---

```
현재 맥의 개발 환경을 분석해서 새 맥북으로 이전하기 위한 자동화 프로젝트를 ~/projects/new-mac 에 생성해줘.

아래 순서대로 진행:

## 1단계: 현재 환경 스캔

다음 항목들을 조사해줘:
- brew list --formula / brew list --cask (설치된 Homebrew 패키지 및 앱)
- cat ~/.zshrc (또는 ~/.bashrc)
- cat ~/.gitconfig, ~/.gitignore_global
- ls ~/.ssh/ (SSH 키 존재 여부)
- nvm ls 또는 node -v (Node.js 버전)
- bun --version, python3 --version, java -version 등 설치된 런타임
- /usr/libexec/java_home -V (Java 버전들)
- npm list -g --depth=0 (글로벌 npm 패키지)
- cat ~/.config/gh/config.yml (gh CLI 설정)
- ls /Applications/ (설치된 앱 목록)
- defaults read -g InitialKeyRepeat, KeyRepeat (키보드 반복 속도)
- defaults read com.apple.dock autohide (Dock 설정)
- defaults read com.apple.AppleMultitouchTrackpad Clicking (트랙패드 설정)
- ls ~/Library/Fonts/ (사용자 설치 폰트)
- ls ~/Library/LaunchAgents/ (사용자 Launch Agents)
- Claude Code 설정: cat ~/.claude/settings.json, ~/.claude/CLAUDE.md
- IDE 확장 목록: code --list-extensions 또는 cursor --list-extensions
- 프로젝트 디렉토리 스캔: 각 프로젝트의 git remote 존재 여부 확인
- 터미널 앱 설정 (iTerm2 등): plist 파일 존재 확인
- 윈도우 매니저 설정 (Rectangle 등): plist 파일 존재 확인

## 2단계: 프로젝트 생성

스캔 결과를 바탕으로 ~/projects/new-mac 에 다음 파일들을 생성:

### 필수 파일:
- **Brewfile**: 현재 설치된 formula와 cask를 기반으로 생성. 회사 보안 프로그램 등 일반적이지 않은 것은 제외.
- **setup.sh**: 멱등성 보장하는 자동화 스크립트. 다음 단계를 포함:
  1. Xcode CLT 설치
  2. Homebrew 설치 → brew bundle
  3. dotfiles 복원
  4. SSH 키 생성
  5. 런타임 설치 (Node, Bun, Java 등 — 현재 설치된 것 기준)
  6. npm 글로벌 패키지 설치
  7. macOS 환경설정 복원 (현재 값 기준)
  8. 앱 설정 복원 (iTerm2, Rectangle 등 plist)
  9. Git LFS 초기화
  10. Claude Code 설치 + 설정 복원 + 플러그인 + MCP 서버
- **dotfiles/**: .zshrc, .gitconfig, .gitignore_global, gh-config.yml 등 현재 내용 그대로 복사
- **npm-global-packages.txt**: 현재 글로벌 패키지 목록 (npm, corepack 같은 기본 패키지 제외)
- **claude-config/**: settings.json, CLAUDE.md (현재 ~/.claude/ 내용 — OMC 부분 제외)
- **CLAUDE.md**: 이 프로젝트용 Claude Code 가이드
- **README.md**: 실행 가이드, 프로젝트 구조, setup.sh 단계 테이블, 수동 체크리스트

### 앱 설정 plist 백업:
iTerm2, Rectangle 등 커스텀 설정이 있는 앱의 plist를 dotfiles/에 복사.

## 3단계: 검증 리포트

생성 완료 후 다음을 분석해서 보고해줘:

### setup.sh로 자동 이전 가능한 것 (테이블)
### 별도 이전 필요한 것 (USB/AirDrop):
- 리모트가 없는 git 프로젝트 (가장 위험!)
- SSH 키, PEM 키 등 민감 파일
- API 키가 포함된 설정 파일
- Claude Code 프로젝트별 설정 (~/.claude/projects/)
- 바이너리 plist 파일
### 불필요한 것 (재설치로 충분)

## 4단계: git 초기화

git init → branch main → 커밋 → private repo 생성 및 push.

## 주의사항:
- 민감 정보(SSH 키, API 키, 비밀번호)는 절대 레포에 커밋하지 말 것
- setup.sh는 여러 번 실행해도 안전하게 (멱등성)
- 회사 보안 프로그램, Adobe, Office 등 별도 라이선스 앱은 Brewfile에서 제외
- setup.sh에 chmod +x 실행 권한 부여
```
