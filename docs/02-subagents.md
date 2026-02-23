# OpenCode 서브에이전트 활용

> 출처: [OpenCode 공식 문서 - Agents](https://opencode.ai/docs/agents/), [Agent Skills](https://opencode.ai/docs/skills/)

## 개요

**서브에이전트(Subagent)** 는 Primary 에이전트가 특정 작업을 위해 호출하는 특화된 어시스턴트이다.
사용자가 `@` 멘션으로 직접 호출할 수도 있고, Primary 에이전트가 description을 기반으로 자동 판단하여 호출하기도 한다.

서브에이전트는 자체 세션(child session)을 생성하여 독립적으로 작업한 뒤 결과를 반환한다.

---

## 빌트인 서브에이전트

### General

- **모드:** subagent
- **특징:** todo를 제외한 모든 도구 사용 가능 (파일 수정 포함)
- **용도:** 복잡한 질문 연구, 멀티스텝 작업 수행, 여러 작업 단위의 병렬 실행

```
@general 이 함수의 모든 호출처를 찾아서 정리해줘
```

### Explore

- **모드:** subagent
- **특징:** 읽기 전용. 파일 수정 불가
- **용도:** 코드베이스 빠른 탐색, 파일 패턴 검색, 키워드 검색, 코드 구조 파악

```
@explore src 디렉토리에서 인증 관련 파일들을 찾아줘
```

---

## 서브에이전트 호출 방법

### 1. 자동 호출

Primary 에이전트가 서브에이전트의 `description`을 참고하여 작업에 적합한 서브에이전트를 **자동으로 판단하여 호출**한다. Task 도구를 사용해 내부적으로 호출된다.

description을 명확하게 작성하면 자동 호출 정확도가 높아진다.

### 2. @ 멘션 수동 호출

메시지에서 `@` + 에이전트 이름으로 직접 호출할 수 있다:

```
@general 이 프로젝트의 데이터베이스 스키마를 분석해줘
```

```
@explore **/*.config.ts 파일들을 찾아서 설정 패턴을 정리해줘
```

### 3. Task 도구를 통한 프로그래밍적 호출

Primary 에이전트가 내부적으로 Task 도구를 사용하여 서브에이전트를 호출한다.
이 과정은 사용자에게 투명하게 이루어진다.

---

## 세션 네비게이션

서브에이전트가 child 세션을 생성하면, 부모 세션과 자식 세션 간에 이동할 수 있다.

| 키 바인드 | 동작 |
|-----------|------|
| `<Leader>+Right` (`session_child_cycle`) | 순방향 이동: parent -> child1 -> child2 -> ... -> parent |
| `<Leader>+Left` (`session_child_cycle_reverse`) | 역방향 이동: parent <- child1 <- child2 <- ... <- parent |

이를 통해 메인 대화와 서브에이전트의 작업 사이를 자유롭게 전환할 수 있다.

---

## Task 권한 (permission.task)

Primary 에이전트가 Task 도구를 통해 호출할 수 있는 서브에이전트를 제어한다.
glob 패턴을 사용하여 유연하게 설정할 수 있다.

```json
{
  "agent": {
    "orchestrator": {
      "mode": "primary",
      "permission": {
        "task": {
          "*": "deny",
          "orchestrator-*": "allow",
          "code-reviewer": "ask"
        }
      }
    }
  }
}
```

| 설정 | 동작 |
|------|------|
| `"allow"` | 서브에이전트를 즉시 호출 가능 |
| `"ask"` | 호출 전 사용자 승인 요청 |
| `"deny"` | Task 도구 설명에서 완전 제거 (모델이 호출 시도 자체를 하지 않음) |

**규칙 평가 순서:** 마지막으로 매칭되는 규칙이 우선한다.
위 예시에서 `orchestrator-planner`는 `*` (deny)와 `orchestrator-*` (allow) 모두 매칭되지만, `orchestrator-*`가 뒤에 있으므로 `allow`가 적용된다.

> 참고: 사용자는 `@` 자동완성 메뉴를 통해 Task 권한과 무관하게 서브에이전트를 직접 호출할 수 있다.

---

## 커스텀 서브에이전트 생성

### JSON 방식

```json
{
  "agent": {
    "code-reviewer": {
      "description": "코드를 리뷰하고 모범 사례 및 잠재적 이슈를 식별",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "You are a code reviewer. Focus on security, performance, and maintainability.",
      "tools": {
        "write": false,
        "edit": false
      }
    },
    "debugger": {
      "description": "버그 조사 및 디버깅 지원",
      "mode": "subagent",
      "tools": {
        "write": false,
        "edit": false,
        "bash": true
      }
    }
  }
}
```

### Markdown 방식

`.opencode/agents/test-writer.md`:

```markdown
---
description: 테스트 코드를 작성하고 테스트 커버리지를 개선
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.2
tools:
  bash: true
  write: true
  edit: true
---

You are a test writer. Focus on:

- Writing comprehensive unit tests
- Edge case coverage
- Clear test descriptions
- Following existing test patterns in the project
```

### hidden 서브에이전트

다른 에이전트가 프로그래밍적으로만 호출하는 내부 서브에이전트는 `hidden: true`로 설정하여 `@` 자동완성 메뉴에서 숨길 수 있다.

```json
{
  "agent": {
    "internal-analyzer": {
      "description": "내부 분석 전용 서브에이전트",
      "mode": "subagent",
      "hidden": true,
      "tools": {
        "write": false,
        "edit": false
      }
    }
  }
}
```

---

## Agent Skills (SKILL.md)

Agent Skills는 리포지토리나 홈 디렉토리에서 **재사용 가능한 지시사항**을 정의하는 방법이다.
스킬은 `skill` 도구를 통해 **온디맨드로 로딩**된다 -- 에이전트가 사용 가능한 스킬 목록을 확인하고, 필요할 때 전체 내용을 로딩한다.

### 스킬 파일 배치 위치

폴더당 하나의 스킬을 생성하고 내부에 `SKILL.md`를 배치한다.

| 위치 | 경로 |
|------|------|
| 프로젝트 (OpenCode) | `.opencode/skills/<name>/SKILL.md` |
| 글로벌 (OpenCode) | `~/.config/opencode/skills/<name>/SKILL.md` |
| 프로젝트 (Claude 호환) | `.claude/skills/<name>/SKILL.md` |
| 글로벌 (Claude 호환) | `~/.claude/skills/<name>/SKILL.md` |
| 프로젝트 (Agent 호환) | `.agents/skills/<name>/SKILL.md` |
| 글로벌 (Agent 호환) | `~/.agents/skills/<name>/SKILL.md` |

프로젝트 로컬 경로의 경우, 현재 작업 디렉토리에서 git worktree까지 상위로 탐색하면서 매칭되는 스킬을 로딩한다.

### 스킬 작성법

각 `SKILL.md`는 YAML frontmatter로 시작해야 한다.

**필수 필드:**
- `name`: 1-64자, 소문자 영숫자 + 하이픈 구분 (`^[a-z0-9]+(-[a-z0-9]+)*$`)
- `description`: 1-1024자

**선택 필드:**
- `license`
- `compatibility`
- `metadata` (string-to-string map)

**이름 규칙:**
- 소문자 영숫자, 단일 하이픈만 허용
- 하이픈으로 시작/끝 불가, 연속 하이픈(`--`) 불가
- **디렉토리 이름과 일치**해야 함

### 스킬 예시

`.opencode/skills/git-release/SKILL.md`:

```markdown
---
name: git-release
description: 일관된 릴리스와 변경 로그를 생성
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

### 스킬 발견 및 호출

OpenCode는 사용 가능한 스킬 목록을 `skill` 도구 설명에 포함한다:

```xml
<available_skills>
  <skill>
    <name>git-release</name>
    <description>일관된 릴리스와 변경 로그를 생성</description>
  </skill>
</available_skills>
```

에이전트가 스킬을 로딩하려면:

```
skill({ name: "git-release" })
```

### 스킬 권한 설정

`opencode.json`에서 패턴 기반으로 스킬 접근을 제어할 수 있다:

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

| 권한 | 동작 |
|------|------|
| `allow` | 스킬 즉시 로딩 |
| `deny` | 에이전트에서 스킬 숨김, 접근 거부 |
| `ask` | 로딩 전 사용자 승인 요청 |

### 에이전트별 스킬 권한 오버라이드

**커스텀 에이전트 (Markdown frontmatter):**

```markdown
---
permission:
  skill:
    "documents-*": "allow"
---
```

**빌트인 에이전트 (opencode.json):**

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

### 스킬 도구 비활성화

특정 에이전트에서 스킬을 완전히 비활성화할 수 있다:

**Markdown 에이전트:**

```markdown
---
tools:
  skill: false
---
```

**JSON 설정:**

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

비활성화 시 `<available_skills>` 섹션이 완전히 생략된다.

### 스킬 트러블슈팅

스킬이 표시되지 않을 때:

1. `SKILL.md` 파일명이 **모두 대문자**인지 확인
2. frontmatter에 `name`과 `description`이 포함되어 있는지 확인
3. 모든 위치에서 스킬 이름이 **고유**한지 확인
4. 권한 설정에서 `deny`로 숨겨져 있는지 확인

---

## 서브에이전트 활용 패턴

### 패턴 1: 탐색 후 구현

Build 에이전트가 Explore 서브에이전트에게 코드베이스 탐색을 위임한 후, 결과를 기반으로 구현한다.

```
이 프로젝트에서 인증 로직이 어떻게 구현되어 있는지 분석하고,
같은 패턴으로 /settings 라우트에 인증을 추가해줘
```

### 패턴 2: 병렬 리서치

General 서브에이전트를 여러 개 병렬로 호출하여 각기 다른 측면을 조사한다.

```
데이터베이스 마이그레이션을 계획해줘.
현재 스키마, API 엔드포인트, 테스트 코드를 각각 분석해야 해
```

### 패턴 3: Orchestrator 패턴

Primary 에이전트를 오케스트레이터로 구성하고, Task 권한으로 전용 서브에이전트만 호출하도록 제한한다.

```json
{
  "agent": {
    "orchestrator": {
      "mode": "primary",
      "description": "작업을 분배하고 서브에이전트를 조율하는 오케스트레이터",
      "permission": {
        "task": {
          "*": "deny",
          "analyzer": "allow",
          "implementer": "allow",
          "tester": "allow"
        }
      }
    },
    "analyzer": {
      "mode": "subagent",
      "description": "코드 분석 전문",
      "tools": { "write": false, "edit": false }
    },
    "implementer": {
      "mode": "subagent",
      "description": "코드 구현 전문"
    },
    "tester": {
      "mode": "subagent",
      "description": "테스트 작성 및 실행 전문",
      "tools": { "bash": true }
    }
  }
}
```

### 패턴 4: 스킬 기반 전문화

서브에이전트가 스킬을 로딩하여 도메인별 전문 지식을 활용한다.

1. `.opencode/skills/deploy/SKILL.md`에 배포 관련 지침 정의
2. 서브에이전트가 작업 중 `skill({ name: "deploy" })`로 로딩
3. 스킬의 지침에 따라 배포 프로세스 수행

---

**이전 문서:** [01-agents.md - 에이전트 정의](./01-agents.md)
**다음 문서:** [03-plugins-and-combinations.md - 플러그인 & 조합](./03-plugins-and-combinations.md)
