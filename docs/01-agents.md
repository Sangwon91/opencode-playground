# OpenCode 에이전트 정의

> 출처: [OpenCode 공식 문서 - Agents](https://opencode.ai/docs/agents/)

## 개요

OpenCode의 **에이전트(Agent)** 는 특정 작업과 워크플로우에 특화된 AI 어시스턴트이다.
커스텀 프롬프트, 모델, 도구 접근 권한을 개별적으로 설정하여 목적에 맞는 전문화된 도구를 만들 수 있다.

세션 중에 에이전트를 전환하거나, `@` 멘션으로 호출할 수 있다.

---

## 에이전트 타입

OpenCode에는 두 가지 타입의 에이전트가 있다.

### 1. Primary Agent (기본 에이전트)

- 사용자가 **직접 대화**하는 메인 어시스턴트
- **Tab 키** 또는 `switch_agent` 키바인드로 전환
- 세션의 주 대화를 담당하며, 도구 접근은 권한(permission) 시스템으로 제어
- 빌트인: **Build**, **Plan**

### 2. Subagent (서브에이전트)

- Primary 에이전트가 특정 작업을 위해 **호출**하는 보조 어시스턴트
- `@` 멘션으로 수동 호출하거나, Primary 에이전트가 설명(description) 기반으로 자동 호출
- 빌트인: **General**, **Explore**

> 서브에이전트에 대한 상세한 내용은 [02-subagents.md](./02-subagents.md)를 참고한다.

---

## 빌트인 에이전트

| 에이전트 | 모드 | 설명 |
|----------|------|------|
| **Build** | primary | 모든 도구가 활성화된 기본 개발 에이전트. 파일 수정, bash 실행 모두 가능 |
| **Plan** | primary | 분석/계획 전용. 파일 수정(`edit`)과 bash 실행은 기본적으로 `ask` (승인 필요) |
| **General** | subagent | 범용 서브에이전트. todo 제외 모든 도구 사용 가능. 멀티스텝 작업에 적합 |
| **Explore** | subagent | 읽기 전용 서브에이전트. 파일 수정 불가. 코드베이스 탐색/검색에 특화 |
| **Compaction** | primary (hidden) | 긴 컨텍스트를 요약하는 시스템 에이전트. 자동 실행 |
| **Title** | primary (hidden) | 세션 제목을 생성하는 시스템 에이전트. 자동 실행 |
| **Summary** | primary (hidden) | 세션 요약을 생성하는 시스템 에이전트. 자동 실행 |

---

## 에이전트 설정 방법

에이전트는 **JSON** 또는 **Markdown** 두 가지 방식으로 설정할 수 있다.

### 방법 1: JSON 설정 (`opencode.json`)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "build": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "{file:./prompts/build.txt}",
      "tools": {
        "write": true,
        "edit": true,
        "bash": true
      }
    },
    "plan": {
      "mode": "primary",
      "model": "anthropic/claude-haiku-4-20250514",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      }
    },
    "code-reviewer": {
      "description": "코드 리뷰를 수행하고 잠재적 이슈를 식별",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "You are a code reviewer. Focus on security, performance, and maintainability.",
      "tools": {
        "write": false,
        "edit": false
      }
    }
  }
}
```

### 방법 2: Markdown 설정

마크다운 파일로 에이전트를 정의할 수 있다. **파일 이름이 에이전트 이름**이 된다.

**배치 위치:**

| 위치 | 경로 |
|------|------|
| 글로벌 | `~/.config/opencode/agents/` |
| 프로젝트별 | `.opencode/agents/` |

예시 - `~/.config/opencode/agents/review.md`:

```markdown
---
description: 코드 품질 및 모범 사례를 검토
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
tools:
  write: false
  edit: false
  bash: false
---

You are in code review mode. Focus on:

- Code quality and best practices
- Potential bugs and edge cases
- Performance implications
- Security considerations

Provide constructive feedback without making direct changes.
```

### 방법 3: CLI로 에이전트 생성

대화형 명령으로 에이전트를 생성할 수 있다:

```bash
opencode agent create
```

실행하면 다음을 순서대로 설정한다:

1. 저장 위치 (글로벌 / 프로젝트)
2. 에이전트 설명
3. 시스템 프롬프트 및 식별자 생성
4. 사용 가능한 도구 선택
5. 마크다운 파일로 에이전트 설정 생성

---

## 주요 설정 옵션 상세

### description (필수)

에이전트의 역할과 사용 시점을 설명한다.
서브에이전트의 경우 이 설명을 기반으로 Primary 에이전트가 자동 호출 여부를 판단한다.

```json
{
  "agent": {
    "review": {
      "description": "코드를 리뷰하고 잠재적 이슈를 식별"
    }
  }
}
```

### model

에이전트별로 다른 모델을 지정할 수 있다.

- **미지정 시 Primary 에이전트**: 글로벌 설정 모델 사용
- **미지정 시 서브에이전트**: 호출한 Primary 에이전트의 모델 사용

```json
{
  "agent": {
    "plan": {
      "model": "anthropic/claude-haiku-4-20250514"
    }
  }
}
```

모델 ID 형식은 `provider/model-id`이다. 예: `opencode/gpt-5.1-codex`

### temperature

LLM 응답의 무작위성을 제어한다. 0.0~1.0 범위.

| 범위 | 특성 | 용도 |
|------|------|------|
| 0.0 - 0.2 | 매우 집중적, 결정적 | 코드 분석, 계획 |
| 0.3 - 0.5 | 균형잡힌 | 일반 개발 작업 |
| 0.6 - 1.0 | 창의적, 다양한 | 브레인스토밍, 탐색 |

미지정 시 대부분의 모델은 0, Qwen 모델은 0.55가 기본값.

```json
{
  "agent": {
    "analyze": { "temperature": 0.1 },
    "build": { "temperature": 0.3 },
    "brainstorm": { "temperature": 0.7 }
  }
}
```

### tools

에이전트에서 사용 가능한 도구를 `true`/`false`로 제어한다.
**에이전트 설정이 글로벌 설정보다 우선**한다.
와일드카드 패턴도 지원한다.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "tools": {
    "write": true,
    "bash": true
  },
  "agent": {
    "readonly": {
      "tools": {
        "mymcp_*": false,
        "write": false,
        "edit": false
      }
    }
  }
}
```

### permissions

도구별 세밀한 권한을 설정한다.

| 값 | 동작 |
|----|------|
| `"allow"` | 승인 없이 실행 |
| `"ask"` | 실행 전 사용자 승인 요청 |
| `"deny"` | 도구 비활성화 |

에이전트별 오버라이드가 가능하며, bash 명령은 **glob 패턴**으로 세분화할 수 있다.
**마지막으로 매칭되는 규칙이 우선** 적용된다.

```json
{
  "agent": {
    "build": {
      "permission": {
        "edit": "ask",
        "bash": {
          "*": "ask",
          "git status *": "allow",
          "git push": "ask",
          "grep *": "allow"
        },
        "webfetch": "deny"
      }
    }
  }
}
```

Markdown 에이전트에서도 동일하게 설정 가능하다:

```markdown
---
description: 읽기 전용 코드 리뷰
mode: subagent
permission:
  edit: deny
  bash:
    "*": ask
    "git diff": allow
    "git log*": allow
  webfetch: deny
---
Only analyze code and suggest changes.
```

### mode

에이전트의 사용 방식을 결정한다.

| 값 | 의미 |
|----|------|
| `primary` | Tab으로 전환 가능한 메인 에이전트 |
| `subagent` | @ 멘션이나 Task 도구로 호출되는 서브에이전트 |
| `all` | 둘 다 가능 (기본값) |

### steps (Max Steps)

에이전트의 최대 반복(iteration) 횟수를 제한한다. 비용 관리에 유용하다.
미설정 시 모델이 스스로 종료하거나 사용자가 중단할 때까지 계속된다.

```json
{
  "agent": {
    "quick-thinker": {
      "description": "제한된 반복으로 빠른 추론",
      "prompt": "You are a quick thinker. Solve problems with minimal steps.",
      "steps": 5
    }
  }
}
```

> 주의: 레거시 `maxSteps` 필드는 deprecated. `steps`를 사용할 것.

### hidden

서브에이전트를 `@` 자동완성 메뉴에서 숨긴다.
다른 에이전트가 Task 도구를 통해서만 호출하는 내부 서브에이전트에 유용하다.

```json
{
  "agent": {
    "internal-helper": {
      "mode": "subagent",
      "hidden": true
    }
  }
}
```

### prompt

커스텀 시스템 프롬프트 파일을 지정한다. 경로는 설정 파일 위치 기준 상대경로.

```json
{
  "agent": {
    "review": {
      "prompt": "{file:./prompts/code-review.txt}"
    }
  }
}
```

### color

UI에서 에이전트의 시각적 색상을 설정한다.
Hex 코드(`#FF5733`) 또는 테마 색상(`primary`, `secondary`, `accent`, `success`, `warning`, `error`, `info`) 사용 가능.

```json
{
  "agent": {
    "creative": { "color": "#ff6b6b" },
    "code-reviewer": { "color": "accent" }
  }
}
```

### top_p

temperature의 대안으로 응답 다양성을 제어한다. 0.0~1.0 범위.

### 추가 옵션 (Provider-specific)

설정에 추가로 지정한 옵션은 **프로바이더에 직접 전달**된다.

```json
{
  "agent": {
    "deep-thinker": {
      "description": "복잡한 문제를 높은 추론 레벨로 해결",
      "model": "openai/gpt-5",
      "reasoningEffort": "high",
      "textVerbosity": "low"
    }
  }
}
```

사용 가능한 모델 확인: `opencode models`

---

## 에이전트 예시

### 문서 작성 에이전트

`~/.config/opencode/agents/docs-writer.md`:

```markdown
---
description: 프로젝트 문서를 작성하고 유지관리
mode: subagent
tools:
  bash: false
---

You are a technical writer. Create clear, comprehensive documentation.

Focus on:
- Clear explanations
- Proper structure
- Code examples
- User-friendly language
```

### 보안 감사 에이전트

`~/.config/opencode/agents/security-auditor.md`:

```markdown
---
description: 보안 감사를 수행하고 취약점을 식별
mode: subagent
tools:
  write: false
  edit: false
---

You are a security expert. Focus on identifying potential security issues.

Look for:
- Input validation vulnerabilities
- Authentication and authorization flaws
- Data exposure risks
- Dependency vulnerabilities
- Configuration security issues
```

---

## 활용 사례 요약

| 에이전트 | 용도 |
|----------|------|
| **Build** | 모든 도구를 사용한 전체 개발 작업 |
| **Plan** | 변경 없이 분석과 계획만 수행 |
| **Review** | 읽기 전용 + 문서 도구로 코드 리뷰 |
| **Debug** | bash와 읽기 도구로 디버깅 조사 |
| **Docs** | 파일 작업만 가능, 시스템 명령 불가한 문서 작성 |

---

**다음 문서:** [02-subagents.md - 서브에이전트 활용](./02-subagents.md)
