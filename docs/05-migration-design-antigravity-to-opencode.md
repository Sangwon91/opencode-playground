# Antigravity → OpenCode 마이그레이션 설계

> **작성일**: 2026-02-23
> **원본 시스템**: Antigravity IDE (coding-agent-playbook / `.agent/` 패러다임)
> **목표 시스템**: [OpenCode](https://opencode.ai/) (멀티에이전트 패러다임)

---

## 1. 배경: 왜 마이그레이션이 자명하지 않은가

Antigravity와 OpenCode는 AI 코딩 에이전트의 지시사항을 관리하는 **근본적으로 다른 패러다임**을 사용한다.

| 차원 | Antigravity (`.agent/`) | OpenCode |
|------|------------------------|----------|
| **에이전트 모델** | 단일 에이전트 | 멀티에이전트 (Primary + Subagent) |
| **규칙 전달** | `.agent/rules/*.md` (frontmatter에 trigger 포함) | `AGENTS.md` (세션 시작 시 자동 로드) |
| **스킬** | `.agent/skills/*/SKILL.md` (에이전트가 `view_file`로 읽음) | `.opencode/skills/*/SKILL.md` (`skill()` 도구로 on-demand 로드) |
| **워크플로우** | `.agent/workflows/*.md` (`/slash-command`로 호출) | `.opencode/commands/*.md` (`/command`로 호출) |
| **상호 참조** | `@filename`으로 lazy loading | `instructions` 필드 또는 `AGENTS.md` 내 수동 지시 |
| **도구 권한** | 에이전트 시스템 프롬프트에 내장 | 에이전트별 `tools` + `permission` JSON 설정 |
| **확장성** | MCP 서버만 지원 | 플러그인 + Custom Tools + MCP 서버 |

> [!IMPORTANT]
> 핵심 문제는 단순한 파일 이동이 아니라 **패러다임 전환**이다.
> Antigravity의 단일 에이전트가 `@reference`로 필요한 규칙을 lazy-load하는 패턴을
> OpenCode의 멀티에이전트 구조에서 어떻게 재현할 것인지가 설계의 핵심이다.

---

## 2. 개념 매핑

### 2.1 Antigravity → OpenCode 1:1 매핑

```mermaid
graph LR
    subgraph Antigravity
        R[".agent/rules/*.md"]
        S[".agent/skills/*/SKILL.md"]
        W[".agent/workflows/*.md"]
        T["trigger: always_on / model_decision / glob"]
        REF["@reference 시스템"]
    end

    subgraph OpenCode
        AM["AGENTS.md"]
        INS["opencode.json → instructions"]
        SK[".opencode/skills/*/SKILL.md"]
        CMD[".opencode/commands/*.md"]
        AG["에이전트 description + tools"]
        SKT["skill() 도구"]
    end

    R -->|always_on 규칙| AM
    R -->|glob 규칙| INS
    R -->|model_decision 규칙| SK
    S --> SK
    W --> CMD
    T --> AG
    REF --> SKT
```

### 2.2 상세 매핑 테이블

| Antigravity 원본 | OpenCode 대상 | 매핑 근거 |
|-----------------|--------------|-----------|
| `trigger: always_on` 규칙 | `AGENTS.md` 본문 | 항상 적용되므로 시스템 프롬프트에 포함 |
| `trigger: glob` 규칙 | `opencode.json` → `instructions` (glob 패턴) | 파일 패턴 기반 적용을 유지 |
| `trigger: model_decision` 규칙 | `.opencode/skills/*/SKILL.md` | on-demand 로딩의 의미가 동일 |
| `.agent/skills/*/SKILL.md` | `.opencode/skills/*/SKILL.md` | 거의 동일한 포맷 |
| `.agent/workflows/*.md` | `.opencode/commands/*.md` | `/slash-command` → `/command` |
| `@reference` 참조 | `skill()` 도구 호출 or `AGENTS.md` 내 지시 | lazy loading → on-demand loading |

---

## 3. 마이그레이션 전략

### 3.1 Phase 1: 디렉토리 구조 설계

```
프로젝트 루트/
├── AGENTS.md                              # always_on 규칙들을 통합
├── opencode.json                          # 에이전트·도구·MCP·명령어 설정
├── .opencode/
│   ├── agents/                            # 커스텀 에이전트 정의
│   │   ├── plan.md                        # 분석/계획 전용 에이전트
│   │   ├── code-reviewer.md              # 코드 리뷰 서브에이전트
│   │   └── explorer.md                    # 코드베이스 탐색 서브에이전트
│   ├── skills/                            # model_decision 규칙 + 기존 skills
│   │   ├── feature-development/
│   │   │   └── SKILL.md
│   │   ├── git-usage/
│   │   │   └── SKILL.md
│   │   ├── tdd-philosophy/
│   │   │   └── SKILL.md
│   │   ├── python-style/
│   │   │   └── SKILL.md
│   │   ├── scan-agent-refs/
│   │   │   ├── SKILL.md
│   │   │   └── scripts/
│   │   │       └── scan_refs.py
│   │   └── ... (나머지 변환된 스킬들)
│   ├── commands/                          # 기존 workflows
│   │   ├── create-asset.md
│   │   ├── create-rule.md
│   │   ├── verify-rule-compliance.md
│   │   └── ...
│   ├── plugins/                           # 새로운 확장 기능
│   │   └── notification.js
│   └── tools/                             # 커스텀 도구 (필요 시)
│       └── ...
└── prompts/                               # 에이전트 시스템 프롬프트 (선택)
    └── build.txt
```

### 3.2 Phase 2: 규칙(Rules) 변환

Antigravity의 44개 규칙을 트리거 유형별로 분류하여 변환한다.

#### A. `trigger: always_on` → `AGENTS.md` 통합

항상 적용되는 규칙은 `AGENTS.md`에 직접 작성한다.

**해당 규칙:**
- `agent-reference-transparency` — 에셋 참조 보고
- `asset-router` — 작업별 참조 에셋 라우팅

```markdown
# AGENTS.md 예시

## 프로젝트 개요
이 프로젝트는 ... (프로젝트 설명)

## 에셋 참조 투명성
에셋(rules, skills, workflows)을 참조할 때마다 사용자에게 보고한다.
(agent-reference-transparency 내용 요약)

## 작업별 참조 가이드
(asset-router 내용 요약)
```

> [!TIP]
> `AGENTS.md`는 가능한 간결하게 유지한다. 상세한 내용은 스킬로 분리하고 `AGENTS.md`에서는 "어떤 상황에서 어떤 스킬을 참조하라"는 라우팅만 기술한다.

#### B. `trigger: glob` → `opencode.json` `instructions` + 스킬

파일 패턴 기반 규칙은 두 가지 접근이 가능하다.

**접근 1: `instructions` glob 패턴 (간단한 규칙)**

```json
{
  "instructions": [
    "docs/python-guidelines.md",
    "docs/typescript-guidelines.md"
  ]
}
```

**접근 2: 스킬로 변환 (복잡한 규칙) — 권장**

`trigger: glob` 규칙의 대부분은 도메인 전문 지식이므로 스킬로 변환하는 것이 자연스럽다.
에이전트가 해당 파일을 작업할 때 description 기반으로 자동 로딩하게 된다.

**해당 규칙 (16개):**

| 원본 규칙 | 변환 경로 | 비고 |
|-----------|-----------|------|
| `python-backend-structure` | `.opencode/skills/python-backend-structure/SKILL.md` | `**/*.py` |
| `python-docstring` | `.opencode/skills/python-style/SKILL.md`에 통합 | `**/*.py` |
| `python-functional-ddd` | `.opencode/skills/python-functional-ddd/SKILL.md` | `**/*.py` |
| `python-style` | `.opencode/skills/python-style/SKILL.md` | `**/*.py` |
| `python-test` | `.opencode/skills/python-test/SKILL.md` | `**/test_*.py` |
| `python-typing` | `.opencode/skills/python-style/SKILL.md`에 통합 | `**/*.py` |
| `ts-functional-ddd` | `.opencode/skills/ts-functional-ddd/SKILL.md` | `**/*.ts` |
| `ts-style` | `.opencode/skills/ts-style/SKILL.md` | `**/*.ts` |
| `ts-test` | `.opencode/skills/ts-test/SKILL.md` | `**/*.test.ts` |

> [!WARNING]
> OpenCode의 스킬은 Antigravity처럼 glob 트리거가 없다.
> 에이전트가 description을 기반으로 **자율적으로** 로딩하므로, description을 충분히 구체적으로 작성해야 한다.
> 예: `description: "Python 코드 작성/수정 시 반드시 참조. 타입 힌트, 코딩 스타일, docstring 규칙 포함"`

#### C. `trigger: model_decision` → `.opencode/skills/*/SKILL.md`

에이전트 판단 기반 규칙은 OpenCode 스킬과 의미론적으로 가장 가까우므로 직접 변환한다.

**변환 형식:**

```markdown
# Antigravity 원본 (.agent/rules/feature-development.md)
---
trigger: model_decision
description: "새로운 기능 추가 변경 제거시 기존 작동이 망가지는 것을 방지하기 위함"
---
# 기능 개발 안전 규칙
...

# ↓ OpenCode 변환 (.opencode/skills/feature-development/SKILL.md)
---
name: feature-development
description: "기능 추가·변경·제거 시 기존 동작을 보호하는 안전 규칙. 사이드이펙트 방지, 변경 범위 제한, 점진적 변경 원칙"
---
# 기능 개발 안전 규칙
...
```

**변경 포인트:**
1. `trigger: model_decision` → 제거 (OpenCode는 trigger 개념 없음)
2. `description` → YAML frontmatter의 `description` (더 상세하게)
3. `@reference` → 자연어로 관련 스킬 이름 언급 또는 `skill()` 호출 유도
4. `name` 필드 신규 추가 (소문자 + 하이픈, 디렉토리명과 일치)

### 3.3 Phase 3: `@reference` 시스템 대체

Antigravity의 `@reference`는 핵심 기능 중 하나로, 가장 신중한 변환이 필요하다.

#### 현재 동작 (Antigravity)

```markdown
# .agent/rules/feature-development.md

@tdd-philosophy, @functional-ddd-philosophy 를 기능 개발 프로세스에 적용한다.
```

에이전트가 `@tdd-philosophy`를 만나면 해당 파일을 `view_file`로 lazy-load한다.

#### OpenCode에서의 대체 전략

**전략 1: AGENTS.md에서 스킬 참조 라우팅 (권장)**

```markdown
# AGENTS.md

## 스킬 참조 가이드

다음 작업을 수행할 때 해당 스킬을 `skill()` 도구로 로딩한다:

| 작업 | 로딩할 스킬 |
|------|------------|
| 기능 개발/변경/제거 | `feature-development`, `tdd-philosophy` |
| Python 코드 작성 | `python-style`, `python-functional-ddd` |
| Git 커밋 | `git-usage`, `git-commit-message` |
| 테스트 작성 | `tdd-philosophy`, `python-test` or `ts-test` |
```

**전략 2: 스킬 내부에서 관련 스킬 언급**

```markdown
# .opencode/skills/feature-development/SKILL.md

## 관련 스킬
이 스킬 적용 시 다음 스킬도 함께 로딩을 권장한다:
- `tdd-philosophy`: 테스트 우선 개발 철학
- `git-usage`: Git 브랜치 전략 및 커밋 단위
```

**전략 3: 서브에이전트에 스킬 내장**

특정 작업에 항상 필요한 스킬 조합을 서브에이전트의 프롬프트에 미리 로딩 지시한다.

```markdown
# .opencode/agents/implementer.md
---
description: 코드 구현 전문 서브에이전트
mode: subagent
tools:
  bash: true
  write: true
  edit: true
---

코드를 구현할 때 다음 스킬을 반드시 로딩한다:
- `feature-development`
- `tdd-philosophy`

Python 파일 작업 시 추가 로딩:
- `python-style`
- `python-typing`
```

### 3.4 Phase 4: 워크플로우(Workflows) → Commands 변환

Antigravity의 `/slash-command` 워크플로우를 OpenCode Commands로 변환한다.

#### 변환 형식

```markdown
# Antigravity (.agent/workflows/create-rule.md)
---
description: .agent/rules/에 새 rule 파일을 생성한다.
---
# Create Rule
...

# ↓ OpenCode (.opencode/commands/create-rule.md)
---
description: 프로젝트 스킬에 새 규칙을 생성한다.
agent: build
---
.opencode/skills/에 새 스킬을 생성한다.
기존 스킬 목록을 확인하여 중복을 방지하고,
SKILL.md frontmatter 형식에 맞게 작성한다.
```

**변경 포인트:**
1. 파일 위치: `.agent/workflows/` → `.opencode/commands/`
2. `description` 그대로 유지
3. `agent` 필드 추가 (어떤 에이전트가 실행할지)
4. 내부 참조 경로를 `.agent/` → `.opencode/`로 변경
5. `/turbo` 어노테이션은 OpenCode의 `permission` 시스템으로 대체

#### 워크플로우별 변환 계획

| 원본 워크플로우 | 변환 방식 | 비고 |
|----------------|-----------|------|
| `/create-asset` | `/create-skill` command | 에셋 = 스킬로 통일 |
| `/create-rule` | `/create-skill` command에 통합 | rule → skill 변환이므로 |
| `/create-skill` | `.opencode/commands/create-skill.md` | 경로만 변경 |
| `/create-workflow` | `.opencode/commands/create-command.md` | workflow → command |
| `/generate-readme` | `.opencode/commands/generate-readme.md` | 경로 변경 + 스킬 참조 |
| `/list-agent-config` | `.opencode/commands/list-config.md` | 스캔 대상 변경 |
| `/review-asset` | `.opencode/commands/review-skill.md` | 용어 변경 |
| `/update-asset` | `.opencode/commands/update-skill.md` | 용어 변경 |
| `/verify-rule-compliance` | `.opencode/commands/verify-compliance.md` | 대상 경로 변경 |

### 3.5 Phase 5: 멀티에이전트 설계

OpenCode의 최대 장점인 멀티에이전트 구조를 활용한 에이전트 설계.

#### 에이전트 구성

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "build": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "{file:./prompts/build.txt}",
      "permission": {
        "task": {
          "*": "allow"
        },
        "bash": {
          "*": "ask",
          "git status*": "allow",
          "git diff*": "allow",
          "git log*": "allow",
          "grep*": "allow",
          "find*": "allow",
          "uv run*": "ask"
        }
      }
    },
    "plan": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-20250514",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      }
    },
    "code-reviewer": {
      "description": "코드를 리뷰하고 잠재적 이슈를 식별. git-pre-commit-review 규칙 적용",
      "mode": "subagent",
      "tools": {
        "write": false,
        "edit": false
      }
    },
    "explorer": {
      "description": "코드베이스 탐색 및 구조 분석. 참조 관계, 의존성 추적",
      "mode": "subagent",
      "tools": {
        "write": false,
        "edit": false
      }
    }
  }
}
```

#### Antigravity 단일 에이전트 행동 → OpenCode 멀티에이전트 분배

| Antigravity 행동 | OpenCode 분배 |
|-----------------|--------------|
| 코드 분석 + 구현을 순차 수행 | Build가 Explorer에 분석 위임 → 결과 기반 구현 |
| 커밋 전 리뷰를 스스로 수행 | Build가 Code-Reviewer 서브에이전트 호출 |
| `@reference` lazy loading | 각 에이전트가 `skill()` 도구로 필요 스킬 로딩 |
| `/workflow` 실행 | `/command` 실행 (특정 에이전트 지정 가능) |

---

## 4. 변환 규칙 상세

### 4.1 SKILL.md frontmatter 변환 규칙

```diff
# Before (Antigravity rule)
- ---
- trigger: model_decision
- description: "한 줄 설명"
- ---

# After (OpenCode skill)
+ ---
+ name: rule-name
+ description: "더 상세한 설명. 에이전트가 자동 호출을 판단할 수 있을 만큼 구체적으로"
+ ---
```

### 4.2 `@reference` 변환 규칙

| 패턴 | 변환 |
|------|------|
| `@tdd-philosophy` (인라인 참조) | "관련 스킬: `tdd-philosophy` (필요 시 `skill()` 도구로 로딩)" |
| `@git-usage 브랜치 전략` (섹션 참조) | "Git 브랜치 전략은 `git-usage` 스킬을 참조한다" |
| 상호 참조 그래프 | `AGENTS.md`의 "스킬 참조 가이드" 섹션으로 통합 |

### 4.3 Trigger → Description 변환 가이드

| Antigravity Trigger | OpenCode Description 작성법 |
|--------------------|-----------------------------|
| `always_on` | `AGENTS.md`에 직접 포함 (description 불필요) |
| `trigger: glob("**/*.py")` | `description: "Python 파일(.py) 작성·수정 시 적용하는 스타일 및 타입 규칙"` |
| `trigger: model_decision` | description에 **적용 조건**을 명시적으로 기술 |

---

## 5. 마이그레이션 체크리스트

### 5.1 준비

- [ ] OpenCode 설치 (`npm install -g opencode-ai`)
- [ ] LLM 프로바이더 API 키 설정
- [ ] 프로젝트에서 `opencode` 실행 → `/init`으로 초기 `AGENTS.md` 생성

### 5.2 구조 생성

- [ ] `.opencode/skills/` 디렉토리 구조 생성
- [ ] `.opencode/commands/` 디렉토리 구조 생성
- [ ] `.opencode/agents/` 디렉토리에 커스텀 에이전트 생성
- [ ] `opencode.json` 기본 설정 작성

### 5.3 규칙 변환 (44개)

- [ ] `always_on` 규칙 (2개) → `AGENTS.md` 통합
- [ ] `glob` 규칙 (~16개) → `.opencode/skills/` 변환
- [ ] `model_decision` 규칙 (~26개) → `.opencode/skills/` 변환
- [ ] 모든 `@reference` 참조를 자연어 스킬 참조로 변환

### 5.4 스킬 변환 (4개)

- [ ] `init-python` → `.opencode/skills/init-python/SKILL.md`
- [ ] `init-sveltekit` → `.opencode/skills/init-sveltekit/SKILL.md`
- [ ] `scan-agent-config` → `.opencode/skills/scan-agent-config/SKILL.md`
- [ ] `scan-agent-refs` → `.opencode/skills/scan-agent-refs/SKILL.md`
- [ ] Python 스크립트 의존성 관리 방식 검토

### 5.5 워크플로우 변환 (9개)

- [ ] 모든 워크플로우를 `.opencode/commands/` 형식으로 변환
- [ ] 내부 경로 참조를 `.opencode/` 기준으로 업데이트
- [ ] `/turbo` 어노테이션을 `permission` 설정으로 대체

### 5.6 검증

- [ ] 모든 스킬이 `skill()` 도구로 로딩되는지 확인
- [ ] 모든 커맨드가 `/` 자동완성에 표시되는지 확인
- [ ] 에이전트 전환 (Tab 키)이 정상 작동하는지 확인
- [ ] 서브에이전트 호출 (`@agent-name`)이 정상 작동하는지 확인

---

## 6. 주의사항 및 트레이드오프

### 6.1 잃게 되는 것

| 기능 | Antigravity | OpenCode 대안 |
|------|-------------|---------------|
| **Glob 트리거 자동 적용** | 파일 패턴에 따라 규칙 자동 로딩 | description 기반 자율 판단 (정확도 낮을 수 있음) |
| **`@reference` 정밀 참조** | 정확한 파일 지정 lazy loading | `skill()` 도구 호출 (에이전트 판단에 의존) |
| **별도 Git 저장소 관리** | `.agent/`를 독립 저장소로 관리 | `.opencode/`는 프로젝트에 포함 (별도 관리 불편) |
| **참조 그래프 시각화** | `scan-agent-refs`로 Mermaid 생성 | 커스텀 스킬로 재구현 필요 |

### 6.2 얻게 되는 것

| 기능 | 설명 |
|------|------|
| **멀티에이전트 병렬 처리** | Explorer로 탐색하면서 Implementer가 구현 |
| **세밀한 도구 권한 제어** | 에이전트별 `tools` + `permission` 설정 |
| **플러그인 에코시스템** | 이벤트 훅, 커스텀 도구, npm 패키지 활용 |
| **커뮤니티 확장** | opencode-workspace, oh-my-opencode 등 |
| **Claude Code 호환성** | `.claude/` 폴백 지원으로 다른 도구와 공존 |

### 6.3 대안 접근: `.agents/` 호환 경로 활용

OpenCode는 `.agents/skills/*/SKILL.md` 경로도 지원한다.
기존 `.agent/skills/`에서 `.agents/skills/`로 이름만 변경하면 스킬은 바로 사용할 수 있다.

```bash
# 최소 변경으로 스킬 마이그레이션
cp -r .agent/skills/* .agents/skills/
```

단, rules와 workflows는 이 호환 경로를 지원하지 않으므로 별도 변환이 필요하다.

---

## 7. 권장 마이그레이션 순서

1. **Phase 1**: `AGENTS.md` 생성 + `opencode.json` 기본 설정
2. **Phase 2**: 핵심 스킬 5~10개만 먼저 변환하여 워크플로우 검증
3. **Phase 3**: 나머지 규칙을 스킬로 변환 (glob → skill description 주의)
4. **Phase 4**: 워크플로우 → Commands 변환
5. **Phase 5**: 멀티에이전트 구조 최적화 (서브에이전트 추가, 권한 조정)
6. **Phase 6**: 플러그인 활용 (알림, 보안 정책 등)

> [!TIP]
> 한 번에 모두 변환하지 않는다. Phase 2에서 핵심 스킬로 OpenCode의 `skill()` 로딩 동작을
> 충분히 검증한 후 나머지를 진행하는 것이 안전하다.

---

## 8. 요약

Antigravity에서 OpenCode로의 마이그레이션은 세 가지 축으로 요약된다:

1. **규칙의 계층화**: 단일 `rules/` → `AGENTS.md`(항상 적용) + `skills/`(온디맨드) 이중 구조
2. **참조의 자율화**: `@reference` 명시적 지정 → `description` 기반 에이전트 자율 판단
3. **에이전트의 분산화**: 단일 에이전트 → Primary + Subagent 멀티에이전트 협업

이 패러다임 전환을 성공적으로 수행하면, Antigravity에서는 불가능했던 **병렬 작업 분배**,
**에이전트별 권한 격리**, **플러그인 기반 확장**이 가능해진다.
