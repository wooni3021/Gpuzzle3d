# Grpg2dh - 픽셀 탑다운 액션 로그라이트 x 마을 건설

## Development Guidelines

### Skill & Subagent 작성 가이드라인

**스킬(Skill)과 서브에이전트(Subagent)를 생성하거나 수정할 때는 반드시 최신 Claude Code 공식 문서를 참조해야 합니다.**

| 문서 | URL |
|------|-----|
| **Subagents** | https://docs.anthropic.com/en/docs/claude-code/sub-agents |
| **Skills** | https://docs.anthropic.com/en/docs/claude-code/skills |

#### 필수 형식 (YAML Frontmatter)

**Subagent** (`.claude/agents/{name}.md`):
```yaml
---
name: agent-name           # 필수: 고유 식별자 (소문자, 하이픈)
description: When to use   # 필수: Claude가 위임 시점을 결정하는 설명
model: sonnet              # 선택: sonnet, opus, haiku, inherit
tools: Read, Grep, Bash    # 선택: 허용할 도구 목록
---

에이전트 지시사항 본문...
```

**Skill** (`.claude/skills/{name}/SKILL.md`):
```yaml
---
name: skill-name           # 선택: 표시 이름
description: When to use   # 권장: 자동 호출 시 사용
---

스킬 지시사항 본문...
```

#### 의존성 체인: Subagent → Skill → MCP

서브에이전트, 스킬, MCP는 계층적 의존성을 가집니다. **상위 컴포넌트를 생성할 때 하위 컴포넌트의 필요성을 반드시 검토하세요.**

```
┌─────────────┐
│  Subagent   │  ← 특정 도메인 전문가 (예: literature-researcher)
└──────┬──────┘
       │ skills: literature-browser
       ▼
┌─────────────┐
│    Skill    │  ← 재사용 가능한 기능 (예: 논문 브라우징)
└──────┬──────┘
       │ allowed-tools: mcp__playwright__*
       ▼
┌─────────────┐
│     MCP     │  ← 외부 시스템 연동 (예: Playwright 브라우저)
└─────────────┘
```

**생성 체크리스트:**

| 생성 대상 | 검토 항목 |
|-----------|-----------|
| **Subagent** | 필요한 Skill이 있는가? 없으면 함께 생성 |
| **Skill** | 필요한 MCP 도구가 있는가? `.mcp.json` 설정 확인/추가 |
| **MCP** | 해당 MCP 서버가 설치되어 있는가? |

**예시: literature-researcher 에이전트 생성 시**

1. **Subagent 생성**: `.claude/agents/literature-researcher.md`
   - `skills: literature-browser` 필요 확인
2. **Skill 생성**: `.claude/skills/literature-browser/SKILL.md`
   - `allowed-tools: mcp__playwright__*` 필요 확인
3. **MCP 설정**: `.mcp.json`에 Playwright 서버 추가
   ```json
   {
     "mcpServers": {
       "playwright": {
         "command": "npx",
         "args": ["@anthropic-ai/mcp-playwright"]
       }
     }
   }
   ```

> **주의**: MCP 도구 없이 Skill을 만들거나, Skill 없이 복잡한 Subagent를 만들면 기능이 불완전해집니다.

#### 서브에이전트 생태계 기획

서브에이전트를 생성할 때는 **단일 에이전트가 아닌 에이전트 생태계** 관점에서 기획하세요.

**1. 관계 유형 검토**

| 관계 | 설명 | 예시 |
|------|------|------|
| **헬퍼 (Helper)** | 현재 에이전트의 하위 작업 담당 | `literature-researcher` → `pdf-extractor` |
| **동료 (Peer)** | 같은 레벨에서 다른 도메인 담당 | `test-validator` ↔ `code-reviewer` |
| **상위 (Supervisor)** | 여러 에이전트를 조율/관리 | `project-manager` → `[test, build, deploy]` |

**2. 생성 시 체크리스트**

```
□ 이 에이전트의 작업을 도울 헬퍼 에이전트가 필요한가?
□ 같은 레벨에서 협업할 동료 에이전트가 있는가?
□ 여러 에이전트를 조율할 상위 에이전트가 필요한가?
□ 기존 에이전트와 중복되는 역할은 없는가?
```

**3. 작업 흐름 정의**

에이전트 프롬프트에 다른 에이전트와의 **작업 순서** 또는 **병렬 작업** 가능 여부를 명시하세요.

```markdown
# 에이전트 프롬프트 예시

## 작업 흐름

### 순차 실행 (이전 작업 결과 필요)
1. `literature-researcher` → 논문 검색/다운로드
2. `data-extractor` → 데이터 추출 (1번 결과 필요)
3. `norms-updater` → utils/norms.py 업데이트 (2번 결과 필요)

### 병렬 실행 (독립적 작업)
- `test-validator` | `lint-checker` | `type-checker`
  → 세 작업 동시 실행 가능, 결과 취합 후 리포트
```

**4. 프로젝트 에이전트 맵 예시**

```
                    ┌─────────────────┐
                    │ project-manager │  ← 상위: 전체 조율
                    └────────┬────────┘
           ┌─────────────────┼─────────────────┐
           ▼                 ▼                 ▼
    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │  research   │   │    build    │   │    test     │  ← 동료: 병렬 가능
    └──────┬──────┘   └─────────────┘   └──────┬──────┘
           ▼                                   ▼
    ┌─────────────┐                     ┌─────────────┐
    │  extractor  │                     │  reporter   │  ← 헬퍼: 순차 실행
    └─────────────┘                     └─────────────┘
```

**5. 자동화 기여 포인트**

에이전트 프롬프트에 다음을 포함하면 자동화 효율이 높아집니다:

| 포함 항목 | 효과 |
|-----------|------|
| 선행 조건 | "X 에이전트 작업 완료 후 실행" |
| 후속 작업 | "완료 후 Y 에이전트에 결과 전달" |
| 병렬 가능 여부 | "Z 에이전트와 동시 실행 가능" |
| 실패 시 대응 | "실패 시 W 에이전트에 알림" |

### Reasoning Documentation Rule

**모든 스킬과 서브에이전트를 생성할 때는 반드시 리즈닝(Reasoning) 문서를 함께 작성해야 합니다.**

| 유형 | 리즈닝 파일 위치 | 파일명 규칙 |
|------|------------------|-------------|
| Skill | `SKILL.md`와 같은 폴더 | `{skill-name}_REASONING.md` |
| Subagent | `.claude/agents/` 폴더 | `{agent-name}_REASONING.md` |

**리즈닝 문서에 포함할 내용:**
- 설계 결정의 근거 (Why)
- 대안과 비교 (Alternatives considered)
- 선택의 장단점 (Trade-offs)
- 향후 참조를 위한 컨텍스트

**업데이트 규칙:**
- 스킬 또는 서브에이전트가 수정되면 **리즈닝 문서도 반드시 동시에 업데이트**할 것
- 변경 사항과 변경 이유를 리즈닝 문서에 기록할 것
- 이전 결정이 바뀐 경우 왜 바뀌었는지 명시할 것

> 이 규칙의 목적: 나중에 "왜 이렇게 만들었는지" 설명할 수 있어야 하며, 팀원이나 미래의 자신이 의사결정 과정을 이해할 수 있어야 합니다.

---

## 프로젝트 개요

지하 문명에서 지상으로 올라온 주인공이 100층 탑을 오르며 성장하고, 마을을 재건하는 픽셀 아트 탑다운 액션 로그라이트 게임.

## 기술 스택

- **엔진**: Unity
- **언어**: C#
- **그래픽**: 2D 픽셀 아트 (탑다운 뷰)

## 핵심 시스템

- **탑 시스템**: 100층, 층별 랜덤 생성, 보스전, 스토리 이벤트
- **마을 시스템**: 건물 건설/배치, 주민 교류, 장비 제작
- **클래스**: 전사/마법사/궁수 (왕족의 피로 타 클래스 스킬 해금 가능)
- **등급 시스템**: 일반 → 고급 → 희귀 → 영웅 → 전설 (장비, 무기, 펫 공통)
- **펫 시스템**: 서포트 역할, 진화로만 성장, 등급 상승 시 고유 스킬 해금

## 프로젝트 구조

- `Prompts/PLAN.md` — 전체 게임 기획서 (세계관, 시스템 설계, 개발 가이드라인 포함)
- `Docs/Design/` — 디자인 문서 (스프라이트 스펙, UI 레이아웃 등)
- `.claude/` — Claude Code 에이전트/스킬 설정

## 에이전트 생태계

### 구조도

```
                Main Conversation (Orchestrator)
                            |
        ____________________|____________________
       |         |         |         |           |
       v         v         v         v           v
   [design]  [unity]  [system]  [review]   [research]
    Opus      Sonnet   Sonnet   Sonnet      Haiku
       |         |         |
       v         v         v
  sephiria   unity    game-systems
   -style    -csharp   -knowledge
   Skill     Skill      Skill
               +           + item-data-schema Skill
          unity-editor     + tower-biome-spec Skill
           Skill
```

### 에이전트 Quick Reference

| 에이전트 | 모델 | 역할 | 핵심 스킬 |
|---------|------|------|----------|
| **design** | opus | 비주얼 디자인, 세피리아 스타일 참조 | sephiria-style |
| **unity** | sonnet | C# 코드 작성, Unity Editor 조작 | unity-csharp, unity-editor, game-systems-knowledge |
| **system** | sonnet | 데이터 스키마 설계, 밸런싱 | game-systems-knowledge, item-data-schema, tower-biome-spec |
| **review** | sonnet | 코드 리뷰, 테스트 실행 (읽기 전용) | unity-csharp, unity-editor |
| **research** | haiku | 기술 조사, 레퍼런스 분석 | (없음) |

### 스킬 Quick Reference

| 스킬 | 유저 호출 | 용도 |
|------|----------|------|
| `unity-csharp` | 불가 | C# 코딩 컨벤션, 폴더 구조, 패턴 가이드 |
| `unity-editor` | 불가 | Unity Editor MCP 도구 활용 가이드 |
| `game-systems-knowledge` | 불가 | PLAN.md 핵심 시스템 요약 |
| `sephiria-style` | 불가 | 세피리아 비주얼 스타일 가이드 |
| `/item-data-schema` | **가능** | 아이템/장비 SO 스키마, 등급 스케일링 |
| `/tower-biome-spec` | **가능** | 탑 바이옴, 보스 스케줄, 난이도 커브 |

### MCP 서버

| MCP | 용도 | 사용 에이전트 |
|-----|------|-------------|
| **playwright** | 웹 브라우징 (레퍼런스 참조) | design |
| **unity-editor-mcp** | Unity 에디터 직접 제어 | unity, review |

### 워크플로우 예시

#### 기능 구현 파이프라인
```
1. system → 데이터 스키마 설계
2. unity → C# 코드 작성 + Unity 에디터 배치/테스트
3. review → 코드 리뷰 + Unity 테스트 검증
```

#### 디자인 → 구현 파이프라인
```
1. design → 세피리아 참조 + 스프라이트 스펙 작성
2. unity → 스프라이트 임포트 + Animator 설정
```

## 개발 규칙

- 모든 응답은 **한국어**로 작성
- 스킬/서브에이전트 생성 시 반드시 [공식 문서](https://docs.anthropic.com/en/docs/claude-code/sub-agents) 참조
- 스킬/서브에이전트 생성 시 리즈닝 문서(`_REASONING.md`) 필수 동반 작성
- 기획 변경 시 `Prompts/PLAN.md` 동기화 필수
