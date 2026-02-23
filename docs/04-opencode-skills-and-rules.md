# OpenCode — Skills & Rules 관리 체계

> **출처**: [opencode.ai/docs/skills](https://opencode.ai/docs/skills) · [opencode.ai/docs/rules](https://opencode.ai/docs/rules)  
> **최종 갱신**: 2026-02-21 (원본 문서 기준)

---

## 1. Rules (규칙)

Rules는 LLM에게 프로젝트별·개인별 커스텀 지시사항을 전달하는 메커니즘이다. `AGENTS.md` 파일에 작성하며, Cursor의 Rules와 유사한 역할을 한다.

### 1.1 초기화

```bash
# opencode 내에서 /init 명령 실행
/init
```

- 프로젝트를 스캔하여 `AGENTS.md`를 자동 생성한다.
- 이미 `AGENTS.md`가 있으면 기존 내용에 추가한다.
- **Git에 커밋하여 팀과 공유**하는 것을 권장한다.

### 1.2 규칙 유형 (Types)

| 유형 | 파일 위치 | 적용 범위 |
|------|----------|----------|
| **Project** | 프로젝트 루트의 `AGENTS.md` | 해당 디렉토리 및 하위 디렉토리 |
| **Global** | `~/.config/opencode/AGENTS.md` | 모든 opencode 세션 |

- **Project 규칙**: 팀 전체가 공유하는 프로젝트별 규칙. Git에 커밋한다.
- **Global 규칙**: 개인 환경에만 적용되는 규칙. Git에 커밋되지 않으므로 개인 취향을 설정하기 적합하다.

### 1.3 Claude Code 호환성

Claude Code에서 마이그레이션하는 사용자를 위해 폴백을 지원한다:

| OpenCode 기본 | Claude Code 폴백 |
|--------------|-----------------|
| `AGENTS.md` | `CLAUDE.md` |
| `~/.config/opencode/AGENTS.md` | `~/.claude/CLAUDE.md` |
| `.opencode/skills/` | `~/.claude/skills/` |

- `AGENTS.md`가 존재하면 `CLAUDE.md`는 무시된다.
- 호환성을 끄려면 환경변수를 설정한다:

```bash
export OPENCODE_DISABLE_CLAUDE_CODE=1         # 모든 .claude 지원 비활성화
export OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1   # ~/.claude/CLAUDE.md만 비활성화
export OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1   # .claude/skills만 비활성화
```

### 1.4 우선순위 (Precedence)

opencode 시작 시 다음 순서로 규칙 파일을 검색한다:

```
1. 로컬 파일 (현재 디렉토리에서 상위로 탐색) — AGENTS.md → CLAUDE.md
2. 글로벌 파일 — ~/.config/opencode/AGENTS.md
3. Claude Code 파일 — ~/.claude/CLAUDE.md (비활성화되지 않은 경우)
```

> 각 카테고리에서 **먼저 발견된 파일이 사용**된다. 예: `AGENTS.md`와 `CLAUDE.md`가 동시에 존재하면 `AGENTS.md`만 사용.

### 1.5 Custom Instructions (커스텀 지시사항)

`opencode.json`의 `instructions` 필드로 기존 규칙 파일을 재사용할 수 있다:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "CONTRIBUTING.md",
    "docs/guidelines.md",
    ".cursor/rules/*.md"
  ]
}
```

- **와일드카드(glob) 패턴** 사용 가능 (예: `packages/*/AGENTS.md`)
- **원격 URL** 지원 (5초 타임아웃):

```json
{
  "instructions": [
    "https://raw.githubusercontent.com/my-org/shared-rules/main/style.md"
  ]
}
```

- 모든 instruction 파일은 `AGENTS.md`와 합쳐진다.

### 1.6 외부 파일 참조

두 가지 방법으로 외부 파일을 참조할 수 있다:

#### 방법 1: `opencode.json` 사용 (권장)

```json
{
  "instructions": [
    "docs/development-standards.md",
    "test/testing-guidelines.md",
    "packages/*/AGENTS.md"
  ]
}
```

#### 방법 2: AGENTS.md에 수동 지시

`AGENTS.md` 안에서 에이전트가 필요한 시점에 파일을 읽도록 안내한다:

```markdown
## External File Loading

CRITICAL: 파일 참조(예: @rules/general.md)를 만날 때 Read 도구로 lazy loading 한다.

- 미리 모든 참조를 로드하지 않는다.
- 로드된 내용은 기본값을 오버라이드하는 필수 지시사항으로 취급한다.

## Development Guidelines

- TypeScript 코드 스타일: @docs/typescript-guidelines.md
- React 패턴: @docs/react-patterns.md
- API 표준: @docs/api-standards.md
- 테스트 전략: @test/testing-guidelines.md
```

> **Tip**: 모노레포에서는 `opencode.json` + glob 패턴이 수동 지시보다 유지보수하기 쉽다.

### 1.7 AGENTS.md 예시

```markdown
# SST v3 Monorepo Project

이 프로젝트는 TypeScript 기반의 SST v3 모노레포입니다. bun workspace를 사용합니다.

## Project Structure

- `packages/` — 워크스페이스 패키지 (functions, core, web 등)
- `infra/` — 인프라 정의 (storage.ts, api.ts, web.ts)
- `sst.config.ts` — 메인 SST 설정

## Code Standards

- TypeScript strict mode 사용
- 공유 코드는 `packages/core/`로
- 함수는 `packages/functions/`로

## Monorepo Conventions

- 워크스페이스 이름으로 임포트: `@my-app/core/example`
```

---

## 2. Agent Skills (에이전트 스킬)

Skills는 재사용 가능한 행동 지침을 `SKILL.md`로 정의하는 메커니즘이다. 에이전트가 필요할 때 **on-demand로 로드**한다.

### 2.1 파일 배치

스킬 하나당 폴더 하나를 만들고, 그 안에 `SKILL.md`를 배치한다. OpenCode는 다음 위치를 탐색한다:

| 유형 | 경로 |
|------|------|
| 프로젝트(OpenCode) | `.opencode/skills/<name>/SKILL.md` |
| 글로벌(OpenCode) | `~/.config/opencode/skills/<name>/SKILL.md` |
| 프로젝트(Claude 호환) | `.claude/skills/<name>/SKILL.md` |
| 글로벌(Claude 호환) | `~/.claude/skills/<name>/SKILL.md` |
| 프로젝트(Agent 호환) | `.agents/skills/<name>/SKILL.md` |
| 글로벌(Agent 호환) | `~/.agents/skills/<name>/SKILL.md` |

### 2.2 디스커버리 (Discovery)

- **프로젝트 로컬**: 현재 작업 디렉토리에서 git worktree 루트까지 상위로 탐색하며, `.opencode/`, `.claude/skills/`, `.agents/skills/` 내의 `skills/*/SKILL.md`를 수집한다.
- **글로벌**: `~/.config/opencode/skills/*/SKILL.md`, `~/.claude/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md`도 로드한다.

### 2.3 Frontmatter (메타데이터)

`SKILL.md`는 반드시 YAML frontmatter로 시작해야 한다:

| 필드 | 필수 | 설명 |
|------|------|------|
| `name` | ✅ | 스킬 이름 (1-64자, 소문자 영숫자 + 하이픈) |
| `description` | ✅ | 스킬 설명 (1-1024자) |
| `license` | ❌ | 라이선스 |
| `compatibility` | ❌ | 호환성 정보 |
| `metadata` | ❌ | string→string 맵 (key-value) |

#### 이름 규칙

- 소문자 영숫자 + 단일 하이픈 구분자만 허용
- `-`로 시작/끝나거나 `--`(연속 하이픈) 사용 불가
- 디렉토리 이름과 일치해야 함
- 정규식: `^[a-z0-9]+(-[a-z0-9]+)*$`

### 2.4 SKILL.md 예시

```yaml
---
name: git-release
description: Create consistent releases and changelogs
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  workflow: github
---

## What I do

- Draft release notes from merged PRs
- Propose a version bump
- Provide a copy-pasteable `gh release create` command

## When to use me

Use this when you are preparing a tagged release.
Ask clarifying questions if the target versioning scheme is unclear.
```

### 2.5 스킬 도구 설명 (Tool Description)

OpenCode는 사용 가능한 스킬을 다음과 같은 형태로 에이전트에게 노출한다:

```xml
<available_skills>
  <skill>
    <name>git-release</name>
    <description>Create consistent releases and changelogs</description>
  </skill>
</available_skills>
```

에이전트가 스킬을 호출할 때:

```javascript
skill({ name: "git-release" })
```

### 2.6 권한 설정 (Permissions)

`opencode.json`에서 패턴 기반으로 스킬 접근을 제어한다:

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "pr-review": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

| 값 | 동작 |
|----|------|
| `allow` | 자동 허용 |
| `deny` | 차단 (에이전트에게 숨겨짐) |
| `ask` | 사용 전 사용자에게 확인 |

와일드카드 지원: `internal-*` → `internal-docs`, `internal-tools` 등과 매치.

### 2.7 에이전트별 권한 오버라이드

#### 커스텀 에이전트 (frontmatter로 설정)

```yaml
---
permission:
  skill:
    "documents-*": "allow"
---
```

#### 빌트인 에이전트 (opencode.json으로 설정)

```json
{
  "agent": {
    "plan": {
      "permission": {
        "skill": {
          "internal-*": "allow"
        }
      }
    }
  }
}
```

### 2.8 스킬 도구 비활성화

스킬을 사용하지 않을 에이전트에게 스킬 도구를 완전히 비활성화할 수 있다:

#### 커스텀 에이전트

```yaml
---
tools:
  skill: false
---
```

#### 빌트인 에이전트

```json
{
  "agent": {
    "plan": {
      "tools": {
        "skill": false
      }
    }
  }
}
```

비활성화 시 `<available_skills>` 섹션이 완전히 제거된다.

### 2.9 트러블슈팅

스킬이 표시되지 않을 때 확인할 사항:

1. `SKILL.md` 파일명이 **대문자**인지 확인
2. frontmatter에 `name`과 `description`이 포함되어 있는지 확인
3. 모든 위치에서 **스킬 이름이 고유**한지 확인
4. 권한 설정에서 `deny`되지 않았는지 확인

---

## 3. Rules vs Skills 비교

| 구분 | Rules (AGENTS.md) | Skills (SKILL.md) |
|------|-------------------|-------------------|
| **로드 시점** | 세션 시작 시 자동 로드 | 에이전트가 필요할 때 on-demand 로드 |
| **용도** | 프로젝트 전반 지시사항, 코딩 스타일, 구조 설명 | 특정 작업에 대한 재사용 가능한 행동 정의 |
| **파일** | `AGENTS.md` | `SKILL.md` (폴더별 하나) |
| **scopin** | 프로젝트 전체 또는 글로벌 | 스킬 단위로 독립적 |
| **팀 공유** | Git 커밋으로 공유 | Git 커밋으로 공유 가능 |
| **권한 제어** | 없음 (항상 적용) | `allow` / `deny` / `ask` 패턴 |

---

## 4. 디렉토리 구조 요약

```
프로젝트 루트/
├── AGENTS.md                          # 프로젝트 규칙
├── opencode.json                      # 설정 (instructions, permissions 등)
├── .opencode/
│   └── skills/
│       └── <skill-name>/
│           └── SKILL.md               # 프로젝트 스킬
├── .claude/                           # Claude Code 호환
│   └── skills/
│       └── <skill-name>/
│           └── SKILL.md
└── .agents/                           # Agent 호환
    └── skills/
        └── <skill-name>/
            └── SKILL.md

~/ (홈 디렉토리)
├── .config/
│   └── opencode/
│       ├── AGENTS.md                  # 글로벌 규칙
│       ├── opencode.json              # 글로벌 설정
│       └── skills/
│           └── <skill-name>/
│               └── SKILL.md           # 글로벌 스킬
├── .claude/
│   ├── CLAUDE.md                      # Claude Code 글로벌 규칙 (폴백)
│   └── skills/
│       └── <skill-name>/
│           └── SKILL.md
└── .agents/
    └── skills/
        └── <skill-name>/
            └── SKILL.md
```
