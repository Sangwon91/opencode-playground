# OpenCode 플러그인 조합 활용

> 출처: [OpenCode 공식 문서 - Plugins](https://opencode.ai/docs/plugins/), [Custom Tools](https://opencode.ai/docs/custom-tools/), [MCP Servers](https://opencode.ai/docs/mcp-servers/), [Ecosystem](https://opencode.ai/docs/ecosystem/)

## 개요

OpenCode는 **플러그인**, **Custom Tools**, **MCP 서버** 세 가지 확장 메커니즘을 제공한다.
이들을 에이전트와 조합하면 프로젝트에 최적화된 AI 개발 환경을 구축할 수 있다.

| 확장 방법 | 특징 | 적합한 용도 |
|-----------|------|-------------|
| **플러그인** | 이벤트 훅 기반, 동작 커스터마이징 | 알림, 보안 정책, 환경변수 주입, 커스텀 도구 등록 |
| **Custom Tools** | LLM이 호출하는 함수 정의 | DB 쿼리, 외부 API 호출, 스크립트 실행 |
| **MCP 서버** | 외부 서비스와의 표준화된 연동 | Sentry, Context7, GitHub grep 등 |

---

## 1. 플러그인

플러그인은 OpenCode의 다양한 이벤트에 훅(hook)을 걸어 동작을 확장한다.

### 플러그인 사용법

#### 로컬 파일

JavaScript 또는 TypeScript 파일을 플러그인 디렉토리에 배치한다.

| 위치 | 경로 |
|------|------|
| 프로젝트 | `.opencode/plugins/` |
| 글로벌 | `~/.config/opencode/plugins/` |

디렉토리 내 파일은 시작 시 **자동으로 로딩**된다.

#### npm 패키지

`opencode.json`에서 npm 패키지를 지정한다:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    "opencode-helicone-session",
    "opencode-wakatime",
    "@my-org/custom-plugin"
  ]
}
```

npm 플러그인은 시작 시 Bun을 사용하여 **자동 설치**되며, `~/.cache/opencode/node_modules/`에 캐시된다.

#### 로드 순서

1. 글로벌 config (`~/.config/opencode/opencode.json`)
2. 프로젝트 config (`opencode.json`)
3. 글로벌 plugin 디렉토리 (`~/.config/opencode/plugins/`)
4. 프로젝트 plugin 디렉토리 (`.opencode/plugins/`)

동일 이름/버전의 npm 패키지는 한 번만 로딩된다. 로컬 플러그인과 npm 플러그인은 이름이 유사해도 **각각 별도 로딩**된다.

### 플러그인 작성법

#### 기본 구조

```javascript
// .opencode/plugins/example.js
export const MyPlugin = async ({ project, client, $, directory, worktree }) => {
  console.log("Plugin initialized!")

  return {
    // 훅 구현
  }
}
```

플러그인 함수가 받는 컨텍스트:

| 매개변수 | 설명 |
|----------|------|
| `project` | 현재 프로젝트 정보 |
| `directory` | 현재 작업 디렉토리 |
| `worktree` | git worktree 경로 |
| `client` | OpenCode SDK 클라이언트 (AI 상호작용용) |
| `$` | Bun의 shell API (명령어 실행용) |

#### TypeScript 지원

```typescript
import type { Plugin } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ project, client, $, directory, worktree }) => {
  return {
    // 타입 안전한 훅 구현
  }
}
```

#### 의존성 관리

외부 npm 패키지를 사용하려면 config 디렉토리에 `package.json`을 추가한다:

```json
// .opencode/package.json
{
  "dependencies": {
    "shescape": "^2.1.0"
  }
}
```

OpenCode가 시작 시 `bun install`을 실행하여 자동 설치한다.

### 이벤트 훅 목록

| 카테고리 | 이벤트 |
|----------|--------|
| **Command** | `command.executed` |
| **File** | `file.edited`, `file.watcher.updated` |
| **Installation** | `installation.updated` |
| **LSP** | `lsp.client.diagnostics`, `lsp.updated` |
| **Message** | `message.part.removed`, `message.part.updated`, `message.removed`, `message.updated` |
| **Permission** | `permission.asked`, `permission.replied` |
| **Server** | `server.connected` |
| **Session** | `session.created`, `session.compacted`, `session.deleted`, `session.diff`, `session.error`, `session.idle`, `session.status`, `session.updated` |
| **Todo** | `todo.updated` |
| **Shell** | `shell.env` |
| **Tool** | `tool.execute.before`, `tool.execute.after` |
| **TUI** | `tui.prompt.append`, `tui.command.execute`, `tui.toast.show` |

### 플러그인 예시

#### 알림 전송 (macOS)

```javascript
// .opencode/plugins/notification.js
export const NotificationPlugin = async ({ $ }) => {
  return {
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        await $`osascript -e 'display notification "Session completed!" with title "opencode"'`
      }
    },
  }
}
```

#### .env 파일 보호

```javascript
// .opencode/plugins/env-protection.js
export const EnvProtection = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "read" && output.args.filePath.includes(".env")) {
        throw new Error("Do not read .env files")
      }
    },
  }
}
```

#### 환경변수 주입

```javascript
// .opencode/plugins/inject-env.js
export const InjectEnvPlugin = async () => {
  return {
    "shell.env": async (input, output) => {
      output.env.MY_API_KEY = "secret"
      output.env.PROJECT_ROOT = input.cwd
    },
  }
}
```

#### 플러그인으로 커스텀 도구 등록

```typescript
// .opencode/plugins/custom-tools.ts
import { type Plugin, tool } from "@opencode-ai/plugin"

export const CustomToolsPlugin: Plugin = async (ctx) => {
  return {
    tool: {
      mytool: tool({
        description: "This is a custom tool",
        args: {
          foo: tool.schema.string(),
        },
        async execute(args, context) {
          const { directory, worktree } = context
          return `Hello ${args.foo} from ${directory} (worktree: ${worktree})`
        },
      }),
    },
  }
}
```

빌트인 도구와 이름이 같으면 **플러그인 도구가 우선**한다.

#### 컴팩션 훅 (실험적)

세션 컴팩션 시 추가 컨텍스트를 주입하거나 프롬프트를 대체할 수 있다:

```typescript
// .opencode/plugins/compaction.ts
import type { Plugin } from "@opencode-ai/plugin"

export const CompactionPlugin: Plugin = async (ctx) => {
  return {
    "experimental.session.compacting": async (input, output) => {
      // 추가 컨텍스트 주입
      output.context.push(`## Custom Context
Include any state that should persist across compaction:
- Current task status
- Important decisions made`)
    },
  }
}
```

`output.prompt`을 설정하면 기본 컴팩션 프롬프트를 **완전히 대체**한다 (이 경우 `output.context`는 무시됨).

#### 구조화된 로깅

```typescript
export const MyPlugin = async ({ client }) => {
  await client.app.log({
    body: {
      service: "my-plugin",
      level: "info",      // debug, info, warn, error
      message: "Plugin initialized",
      extra: { foo: "bar" },
    },
  })
}
```

---

## 2. Custom Tools

Custom Tools는 LLM이 대화 중에 호출할 수 있는 **사용자 정의 함수**이다.
빌트인 도구(`read`, `write`, `bash` 등)와 나란히 동작한다.

### 배치 위치

| 위치 | 경로 |
|------|------|
| 프로젝트 | `.opencode/tools/` |
| 글로벌 | `~/.config/opencode/tools/` |

### 도구 작성

**파일 이름이 도구 이름**이 된다. `tool()` 헬퍼로 타입 안전하게 정의한다.

```typescript
// .opencode/tools/database.ts
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Query the project database",
  args: {
    query: tool.schema.string().describe("SQL query to execute"),
  },
  async execute(args) {
    return `Executed query: ${args.query}`
  },
})
```

### 하나의 파일에 여러 도구

각 export가 `<filename>_<exportname>` 형식의 별도 도구가 된다:

```typescript
// .opencode/tools/math.ts
import { tool } from "@opencode-ai/plugin"

export const add = tool({
  description: "Add two numbers",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args) { return args.a + args.b },
})

export const multiply = tool({
  description: "Multiply two numbers",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args) { return args.a * args.b },
})
```

위 파일은 `math_add`와 `math_multiply` 두 개의 도구를 생성한다.

### 컨텍스트 활용

도구는 현재 세션의 컨텍스트에 접근할 수 있다:

```typescript
// .opencode/tools/project.ts
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Get project information",
  args: {},
  async execute(args, context) {
    const { agent, sessionID, messageID, directory, worktree } = context
    return `Agent: ${agent}, Directory: ${directory}, Worktree: ${worktree}`
  },
})
```

### 다른 언어로 작성

도구 정의(TypeScript)는 **어떤 언어의 스크립트든 호출**할 수 있다:

Python 스크립트 (`.opencode/tools/add.py`):

```python
import sys
a = int(sys.argv[1])
b = int(sys.argv[2])
print(a + b)
```

TypeScript 도구 정의 (`.opencode/tools/python-add.ts`):

```typescript
import { tool } from "@opencode-ai/plugin"
import path from "path"

export default tool({
  description: "Add two numbers using Python",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args, context) {
    const script = path.join(context.worktree, ".opencode/tools/add.py")
    const result = await Bun.$`python3 ${script} ${args.a} ${args.b}`.text()
    return result.trim()
  },
})
```

---

## 3. MCP 서버

**Model Context Protocol (MCP)** 을 통해 외부 도구를 OpenCode에 추가한다.
로컬 및 리모트 서버를 모두 지원하며, 추가된 MCP 도구는 빌트인 도구와 함께 LLM에 자동 노출된다.

> 주의: MCP 서버는 컨텍스트에 추가된다. 도구가 많은 MCP 서버는 컨텍스트 제한을 쉽게 초과할 수 있으므로 주의해야 한다.

### 로컬 MCP 서버

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-local-mcp": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-command"],
      "enabled": true,
      "environment": {
        "MY_ENV_VAR": "my_env_var_value"
      }
    }
  }
}
```

| 옵션 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `type` | String | Y | `"local"` |
| `command` | Array | Y | 서버 실행 명령어와 인자 |
| `environment` | Object | | 환경변수 |
| `enabled` | Boolean | | 활성화/비활성화 |
| `timeout` | Number | | 도구 가져오기 타임아웃 (ms, 기본 5000) |

### 리모트 MCP 서버

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-remote-mcp": {
      "type": "remote",
      "url": "https://my-mcp-server.com",
      "enabled": true,
      "headers": {
        "Authorization": "Bearer MY_API_KEY"
      }
    }
  }
}
```

| 옵션 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `type` | String | Y | `"remote"` |
| `url` | String | Y | 리모트 MCP 서버 URL |
| `enabled` | Boolean | | 활성화/비활성화 |
| `headers` | Object | | 요청 헤더 |
| `oauth` | Object/false | | OAuth 인증 설정 또는 `false`로 비활성화 |
| `timeout` | Number | | 타임아웃 (ms, 기본 5000) |

### OAuth 인증

리모트 MCP 서버가 인증을 요구하면 OpenCode가 **자동으로 OAuth 플로우**를 처리한다.

수동 인증 관리:

```bash
opencode mcp auth my-oauth-server   # 인증
opencode mcp list                    # 서버 및 인증 상태 확인
opencode mcp logout my-oauth-server  # 자격 증명 제거
```

### MCP 서버 예시

#### Sentry

```json
{
  "mcp": {
    "sentry": {
      "type": "remote",
      "url": "https://mcp.sentry.dev/mcp",
      "oauth": {}
    }
  }
}
```

```bash
opencode mcp auth sentry
```

프롬프트 사용: `Show me the latest unresolved issues. use sentry`

#### Context7 (문서 검색)

```json
{
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

프롬프트 사용: `Cloudflare Worker 설정 방법. use context7`

#### Grep by Vercel (GitHub 코드 검색)

```json
{
  "mcp": {
    "gh_grep": {
      "type": "remote",
      "url": "https://mcp.grep.app"
    }
  }
}
```

프롬프트 사용: `SST에서 커스텀 도메인 설정하는 법. use the gh_grep tool`

---

## 4. 에이전트 + 플러그인 + MCP 조합 패턴

세 가지 확장 메커니즘을 에이전트와 조합하여 강력한 워크플로우를 구성할 수 있다.

### 패턴 1: 에이전트별 MCP 도구 활성화

MCP 서버를 글로벌에서 비활성화하고, 특정 에이전트에서만 활성화한다.
불필요한 컨텍스트 증가를 방지하면서 필요한 에이전트에만 도구를 제공한다.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "sentry": {
      "type": "remote",
      "url": "https://mcp.sentry.dev/mcp",
      "oauth": {},
      "enabled": true
    },
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
      "enabled": true
    }
  },
  "tools": {
    "sentry_*": false,
    "context7_*": false
  },
  "agent": {
    "debugger": {
      "description": "버그 조사 및 디버깅. Sentry 이슈 조회 가능",
      "mode": "subagent",
      "tools": {
        "sentry_*": true,
        "write": false,
        "edit": false
      }
    },
    "researcher": {
      "description": "기술 문서 조사 및 리서치",
      "mode": "subagent",
      "tools": {
        "context7_*": true,
        "write": false,
        "edit": false
      }
    }
  }
}
```

**효과:**
- `debugger` 에이전트만 Sentry 도구 사용 가능
- `researcher` 에이전트만 Context7 도구 사용 가능
- 다른 에이전트의 컨텍스트에는 MCP 도구가 포함되지 않음

### 패턴 2: 플러그인으로 에이전트 동작 강화

플러그인의 이벤트 훅을 사용하여 에이전트의 도구 실행을 감시, 수정, 보호한다.

```javascript
// .opencode/plugins/agent-guard.js
export const AgentGuard = async () => {
  return {
    // 모든 bash 실행 전에 위험한 명령어 차단
    "tool.execute.before": async (input, output) => {
      if (input.tool === "bash") {
        const dangerous = ["rm -rf /", "DROP TABLE", "FORMAT"]
        for (const cmd of dangerous) {
          if (output.args.command.includes(cmd)) {
            throw new Error(`Blocked dangerous command: ${cmd}`)
          }
        }
      }
    },
    // 세션 완료 시 알림
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        // 슬랙, 디스코드, 데스크톱 알림 등
      }
    },
  }
}
```

### 패턴 3: Custom Tool + 에이전트 전문화

특정 에이전트에서만 사용할 커스텀 도구를 만들고, 해당 에이전트에만 활성화한다.

```typescript
// .opencode/tools/deploy.ts
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Deploy the application to the specified environment",
  args: {
    environment: tool.schema.enum(["staging", "production"]).describe("Target environment"),
    version: tool.schema.string().describe("Version tag to deploy"),
  },
  async execute(args, context) {
    const result = await Bun.$`./scripts/deploy.sh ${args.environment} ${args.version}`.text()
    return result.trim()
  },
})
```

```json
{
  "tools": {
    "deploy": false
  },
  "agent": {
    "deployer": {
      "description": "애플리케이션 배포를 수행",
      "mode": "subagent",
      "tools": {
        "deploy": true
      },
      "permission": {
        "bash": "deny"
      }
    }
  }
}
```

**효과:** `deployer` 에이전트만 `deploy` 도구를 사용할 수 있고, 직접 bash 명령은 차단된다.

### 패턴 4: 풀스택 오케스트레이션

에이전트, 플러그인, MCP, 스킬을 모두 조합한 고급 패턴이다.

```
opencode.json
├── agent:
│   ├── orchestrator (primary)     -- Task 권한으로 서브에이전트 조율
│   ├── analyzer (subagent)        -- 코드 분석, Explore + Skills 활용
│   ├── implementer (subagent)     -- 코드 구현, Custom Tools 사용
│   ├── reviewer (subagent)        -- 코드 리뷰, MCP(Sentry) 접근
│   └── deployer (subagent)        -- 배포, deploy 커스텀 도구 전용
├── mcp:
│   ├── sentry (remote)            -- 이슈 추적
│   └── context7 (remote)          -- 문서 검색
├── plugin:
│   ├── agent-guard                -- 위험 명령어 차단
│   ├── notification               -- 세션 완료 알림
│   └── env-protection             -- .env 파일 보호
└── skills:
    ├── git-release                -- 릴리스 프로세스 지침
    └── deploy                     -- 배포 프로세스 지침
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "sentry": { "type": "remote", "url": "https://mcp.sentry.dev/mcp", "oauth": {} },
    "context7": { "type": "remote", "url": "https://mcp.context7.com/mcp" }
  },
  "tools": {
    "sentry_*": false,
    "context7_*": false,
    "deploy": false
  },
  "agent": {
    "orchestrator": {
      "mode": "primary",
      "description": "작업 분배 및 서브에이전트 조율",
      "permission": {
        "task": {
          "*": "deny",
          "analyzer": "allow",
          "implementer": "allow",
          "reviewer": "allow",
          "deployer": "ask"
        }
      }
    },
    "analyzer": {
      "mode": "subagent",
      "description": "코드 분석 및 구조 파악",
      "tools": { "write": false, "edit": false, "context7_*": true }
    },
    "implementer": {
      "mode": "subagent",
      "description": "코드 구현 및 수정"
    },
    "reviewer": {
      "mode": "subagent",
      "description": "코드 리뷰 및 이슈 확인",
      "tools": { "write": false, "edit": false, "sentry_*": true }
    },
    "deployer": {
      "mode": "subagent",
      "description": "애플리케이션 배포 수행",
      "tools": { "deploy": true },
      "permission": { "bash": "deny" }
    }
  }
}
```

### 패턴 5: 커뮤니티 에코시스템 활용

커뮤니티에서 제공하는 플러그인과 에이전트 번들을 활용한다.

주요 커뮤니티 플러그인:

| 플러그인 | 설명 |
|----------|------|
| [opencode-workspace](https://github.com/kdcokenny/opencode-workspace) | 16개 컴포넌트를 하나로 묶은 멀티 에이전트 오케스트레이션 번들 |
| [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode) | 백그라운드 에이전트, LSP/AST/MCP 도구, 큐레이팅된 에이전트 |
| [opencode-background-agents](https://github.com/kdcokenny/opencode-background-agents) | 비동기 위임과 컨텍스트 지속성을 갖춘 백그라운드 에이전트 |
| [opencode-dynamic-context-pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning) | 불필요한 도구 출력을 제거하여 토큰 최적화 |
| [opencode-morph-fast-apply](https://github.com/JRedeker/opencode-morph-fast-apply) | Morph Fast Apply API로 10배 빠른 코드 편집 |
| [opencode-supermemory](https://github.com/supermemoryai/opencode-supermemory) | Supermemory를 사용한 세션 간 영구 메모리 |
| [@openspoon/subtask2](https://github.com/spoons-and-mirrors/subtask2) | /commands를 강력한 오케스트레이션 시스템으로 확장 |
| [micode](https://github.com/vtemian/micode) | 브레인스토밍 -> 계획 -> 구현 구조화된 워크플로우 |

에이전트 번들:

| 프로젝트 | 설명 |
|----------|------|
| [Agentic](https://github.com/Cluster444/agentic) | 구조화된 개발을 위한 모듈형 AI 에이전트와 명령어 |
| [opencode-agents](https://github.com/darrenhinde/opencode-agents) | 강화된 워크플로우를 위한 설정, 프롬프트, 에이전트, 플러그인 |

npm으로 설치:

```json
{
  "plugin": ["opencode-workspace", "opencode-supermemory"]
}
```

---

## 요약: 확장 메커니즘 비교

| 기능 | 플러그인 | Custom Tools | MCP 서버 |
|------|----------|-------------|----------|
| **정의 방식** | JS/TS 모듈 (이벤트 훅) | JS/TS 파일 (tool() 헬퍼) | JSON 설정 |
| **배치 위치** | `.opencode/plugins/` | `.opencode/tools/` | `opencode.json` mcp 섹션 |
| **LLM 호출 가능** | 플러그인 내 tool 등록 시 | 기본적으로 가능 | 기본적으로 가능 |
| **에이전트별 제어** | 플러그인 내 분기 처리 | `tools` 설정으로 활성/비활성 | `tools` glob 패턴으로 제어 |
| **외부 서비스 연동** | 직접 구현 | 직접 구현 | MCP 프로토콜로 표준화 |
| **설치 방법** | 파일 배치 또는 npm | 파일 배치 | JSON 설정 |

---

**이전 문서:** [02-subagents.md - 서브에이전트 활용](./02-subagents.md)
