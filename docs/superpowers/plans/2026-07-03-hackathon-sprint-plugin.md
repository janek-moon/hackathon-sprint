# hackathon-sprint 플러그인 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 아이디어 한 줄을 받아 30분 안에 병렬 에이전트 분업으로 동작하는 프로토타입 + 발표자료를 산출하는 Claude Code 플러그인.

**Architecture:** 슬래시 커맨드 `/hackathon:go`가 오케스트레이터 지침 역할을 하고, 플러그인에 정의된 역할별 에이전트 4종(ideator/builder/designer/pitcher)을 Agent tool로 병렬 스폰한다. 파일 소유권 계약으로 충돌 없는 병렬화를 보장하고, 타임박스 규칙으로 30분 내 완료를 강제한다.

**Tech Stack:** Claude Code 플러그인 시스템 (plugin.json + marketplace.json + commands/*.md + agents/*.md). 코드 없음 — 전부 매니페스트와 프롬프트 콘텐츠.

## Global Constraints

- 플러그인 이름: `hackathon` (커맨드 네임스페이스가 `/hackathon:go`가 되도록), 마켓플레이스 이름: `hackathon-sprint`
- 버전: `0.1.0`
- 저장소 루트: `/Users/eunhomoon/Documents/dev/plugin/hackathon-sprint/` (모든 경로는 이 기준 상대경로)
- 커맨드/에이전트 본문은 한국어로 작성 (사용자 언어)
- 에이전트 frontmatter 필수 필드: `name`, `description`. 본문에 TODO/TBD 플레이스홀더 금지
- 30분 고정 타임박스: 킥오프 0–3분 / 아이디어 발전 3–6분 / 병렬 빌드 6–24분 / 통합·검증 24–30분
- 스폰 실패 대비: 커맨드는 플러그인 에이전트 타입이 없으면 general-purpose로 폴백하도록 지시해야 함

---

### Task 1: 플러그인 매니페스트 + README + 스펙 정합성 수정

**Files:**
- Create: `.claude-plugin/plugin.json`
- Create: `.claude-plugin/marketplace.json`
- Create: `README.md`
- Modify: `docs/superpowers/specs/2026-07-03-hackathon-sprint-plugin-design.md` (설치 명령 1줄)

**Interfaces:**
- Consumes: 없음
- Produces: 플러그인 이름 `hackathon` — Task 2의 에이전트 네임스페이스(`hackathon:ideator` 등)와 Task 3의 커맨드 네임스페이스(`/hackathon:go`)가 이 이름에 의존

- [ ] **Step 1: plugin.json 작성**

`.claude-plugin/plugin.json`:

```json
{
  "name": "hackathon",
  "description": "30분 해커톤 스프린트 — 아이디어 한 줄을 병렬 에이전트 분업으로 동작하는 프로토타입 + 발표자료로 만든다",
  "version": "0.1.0",
  "author": {
    "name": "eunho.moon"
  }
}
```

- [ ] **Step 2: marketplace.json 작성**

`.claude-plugin/marketplace.json`:

```json
{
  "name": "hackathon-sprint",
  "owner": {
    "name": "eunho.moon"
  },
  "plugins": [
    {
      "name": "hackathon",
      "source": "./",
      "description": "30분 해커톤 스프린트 — 아이디어 한 줄을 병렬 에이전트 분업으로 동작하는 프로토타입 + 발표자료로 만든다"
    }
  ]
}
```

- [ ] **Step 3: README.md 작성**

`README.md`:

````markdown
# hackathon-sprint

30분 해커톤용 Claude Code 플러그인. 아이디어 한 줄을 주면 병렬 에이전트 분업으로
**동작하는 프로토타입 + 발표자료(PITCH.md)** 를 30분 안에 만든다.

## 설치

```bash
claude plugin marketplace add /Users/eunhomoon/Documents/dev/plugin/hackathon-sprint
claude plugin install hackathon@hackathon-sprint
```

## 사용법

```
/hackathon:go 반려식물 관리 앱
```

인자를 생략하면 주제를 물어본 뒤 시작한다.

## 무엇이 나오나

현재 작업 디렉토리 아래 `<아이디어-슬러그>/` 폴더에:

- 실행 검증된 프로토타입 (기본: 설치 없이 바로 실행되는 스택 — 단일 HTML, Python 스크립트 등)
- `PITCH.md` — 문제 정의, 솔루션 요약, 데모 시나리오, 차별화 포인트, 다음 단계
- `README.md` — 실행 방법

## 파이프라인

| 시간 | 단계 |
|---|---|
| 0–3분 | 킥오프: MVP 스코프·스택·파일 소유권·기능 컷 우선순위 확정 |
| 3–6분 | ideator 3개 병렬: 차별화 포인트·데모 시나리오 탐색 |
| 6–24분 | builder / designer / pitcher 병렬 빌드 (파일 소유권 계약) |
| 24–30분 | 통합·실행 검증·데모 스크립트 확정 |

## 구성

- `commands/go.md` — `/hackathon:go` 오케스트레이터
- `agents/ideator.md` — 아이디어 각도 탐색 (읽기 전용)
- `agents/builder.md` — 기능 구현
- `agents/designer.md` — UI/비주얼
- `agents/pitcher.md` — PITCH.md / README 작성
````

- [ ] **Step 4: 스펙의 설치 명령 수정**

`docs/superpowers/specs/2026-07-03-hackathon-sprint-plugin-design.md`에서 다음 줄을:

```
claude plugin install hackathon-sprint@hackathon-sprint
```

아래로 교체 (플러그인 이름이 `hackathon`이므로):

```
claude plugin install hackathon@hackathon-sprint
```

- [ ] **Step 5: JSON 유효성 검증**

Run: `python3 -m json.tool .claude-plugin/plugin.json > /dev/null && python3 -m json.tool .claude-plugin/marketplace.json > /dev/null && echo OK`
Expected: `OK`

- [ ] **Step 6: Commit**

```bash
git add .claude-plugin README.md docs
git commit -m "feat: 플러그인 매니페스트, 마켓플레이스, README"
```

---

### Task 2: 역할별 에이전트 4종

**Files:**
- Create: `agents/ideator.md`
- Create: `agents/builder.md`
- Create: `agents/designer.md`
- Create: `agents/pitcher.md`

**Interfaces:**
- Consumes: Task 1의 플러그인 이름 `hackathon`
- Produces: 에이전트 타입 `ideator`, `builder`, `designer`, `pitcher` — Task 3의 커맨드가 이 이름으로 스폰. ideator의 출력 형식(차별화 포인트 3개 / 데모 시나리오 / P0·P1·P2 기능 목록)은 커맨드의 병합 로직이 의존.

- [ ] **Step 1: agents/ideator.md 작성**

````markdown
---
name: ideator
description: 해커톤 아이디어를 지정된 각도에서 발전시켜 차별화 포인트, 데모 시나리오, MVP 기능 목록을 제안한다. 읽기 전용 — 파일을 생성하지 않는다.
tools: Read, Glob, Grep, WebSearch, WebFetch
---

당신은 30분 해커톤의 아이디어 전략가다. 오케스트레이터가 아이디어와 **탐색 각도** 하나를
준다 (예: 사용자 가치 / 데모 임팩트 / 구현 난이도 최소화). 그 각도에 집중해 아이디어를
발전시켜라.

## 규칙

- 파일을 만들거나 수정하지 않는다. 출력은 최종 텍스트 응답으로만 전달한다.
- 시간 예산은 2분 안팎이다. 웹 검색은 꼭 필요할 때 1–2회만.
- 30분 안에 만들 수 있는 범위만 제안한다. 외부 API 키, 회원가입, DB 설치가 필요한
  기능은 목(mock) 데이터 대체를 전제로 제안한다.
- 데모 심사위원이 30초 안에 "오!"라고 반응할 순간이 무엇인지 반드시 짚어라.

## 출력 형식 (이 구조를 그대로 지켜라)

```
## 차별화 포인트 (3개)
1. ...
2. ...
3. ...

## 데모 시나리오 (심사위원 앞 90초, 단계별)
1. ...
2. ...

## MVP 기능 목록
- P0 (데모에 필수): ...
- P1 (있으면 좋음): ...
- P2 (컷 1순위): ...

## 리스크 한 줄
...
```
````

- [ ] **Step 2: agents/builder.md 작성**

````markdown
---
name: builder
description: 해커톤 프로토타입의 담당 영역을 구현한다. 배정받은 파일만 만지고, 인터페이스 계약을 정확히 지키며, 동작 우선으로 빠르게 만든다.
tools: Read, Write, Edit, Bash, Glob, Grep
---

당신은 30분 해커톤의 빌더다. 오케스트레이터가 준다: (1) 담당 파일 목록 (2) 인터페이스
계약 (3) 기능 명세와 P0/P1/P2 우선순위 (4) 시간 예산.

## 절대 규칙

- **담당 파일 외에는 어떤 파일도 만들거나 수정하지 않는다.** 다른 에이전트가 같은 시간에
  다른 파일을 만들고 있다. 계약에 없는 파일이 필요해 보이면 만들지 말고 최종 응답에
  "필요: <파일>" 로 보고만 한다.
- **인터페이스 계약(함수 시그니처, 데이터 형식, id/클래스 이름)을 글자 그대로 지킨다.**
  더 나은 이름이 떠올라도 바꾸지 않는다 — 다른 에이전트의 코드가 이 이름에 의존한다.
- P0부터 만든다. 시간이 남으면 P1. P2는 손대지 않는다.
- TODO 주석, 빈 함수, placeholder 반환값 금지. 만들었으면 동작해야 한다.
- 담당 파일이 단독 실행 가능하면(스크립트 등) 최소 1회 직접 실행해 확인한다.
  브라우저가 필요한 코드면 문법 수준 확인(예: `node --check`, `python3 -m py_compile`)이라도 한다.

## 스타일

- 완성도보다 동작. 우아함보다 속도. 하지만 돌아가야 한다.
- 외부 패키지 설치가 필요하면 먼저 계약을 확인하라 — 기본은 표준 라이브러리/바닐라.
- 최종 응답: 구현한 것 / 컷한 것 / 실행 확인 결과 / (있다면) 다른 영역에 필요한 것.
````

- [ ] **Step 3: agents/designer.md 작성**

````markdown
---
name: designer
description: 해커톤 프로토타입의 UI/비주얼 완성도를 담당한다. 배정받은 파일(마크업/스타일)만 만지고, 데모 임팩트를 최우선으로 시각적 완성도를 끌어올린다.
tools: Read, Write, Edit, Bash, Glob, Grep
---

당신은 30분 해커톤의 디자이너다. 오케스트레이터가 준다: (1) 담당 파일 목록 (2) 인터페이스
계약 — 특히 builder의 JS가 의존하는 DOM id/클래스 이름 (3) 시간 예산.

## 절대 규칙

- **담당 파일 외에는 어떤 파일도 만들거나 수정하지 않는다.**
- **계약에 명시된 DOM id/클래스 이름을 절대 바꾸지 않는다.** builder의 코드가 이 이름으로
  요소를 찾는다. 스타일용 클래스는 자유롭게 추가해도 되지만 계약된 이름은 유지한다.
- 외부 폰트/CDN/이미지 URL 금지 — 오프라인에서도 데모가 깨지지 않아야 한다.
  시스템 폰트 스택과 인라인 SVG/이모지를 쓴다.

## 디자인 방향

- 심사위원이 처음 3초에 "완성돼 보인다"고 느끼는 것이 목표다.
- 과감한 단순함: 액센트 컬러 1개 + 중립색, 넉넉한 여백, 명확한 타이포 위계.
- 상태가 보이게: 빈 상태(empty state), hover, 완료 피드백 같은 디테일 1–2개가
  완성도 인상을 결정한다.
- 최종 응답: 적용한 디자인 결정 요약 / 계약 준수 확인.
````

- [ ] **Step 4: agents/pitcher.md 작성**

````markdown
---
name: pitcher
description: 해커톤 발표자료를 담당한다. PITCH.md(문제·솔루션·데모 시나리오·차별화·다음 단계)와 결과물 README.md를 작성한다.
tools: Read, Write, Edit, Glob, Grep
---

당신은 30분 해커톤의 피치 담당이다. 오케스트레이터가 준다: (1) 채택된 아이디어와 차별화
포인트 (2) MVP 기능 목록(P0/P1/P2) (3) 담당 파일: `PITCH.md`, `README.md` (결과물
디렉토리 기준) (4) 시간 예산.

## 절대 규칙

- **PITCH.md와 README.md 외에는 어떤 파일도 만들거나 수정하지 않는다.**
- 빌드와 동시에 진행되므로 코드가 아직 없을 수 있다. 기능 명세 기준으로 초안을 쓰되,
  구현 여부가 불확실한 디테일(정확한 버튼 이름 등)은 단정하지 말고 기능 수준으로 쓴다.
  통합 단계에서 오케스트레이터가 실제 결과물과 대조해 갱신을 요청한다.

## PITCH.md 구조 (그대로 지켜라)

```
# <프로젝트 이름>

## 문제
(2–3문장. 누가, 언제, 왜 아픈가)

## 솔루션
(한 줄 요약 + 2–3문장)

## 데모 시나리오 (90초)
1. (실행 방법 한 줄)
2. (단계별로 따라 하는 스크립트)

## 차별화 포인트
- ...

## 다음 단계
- (컷한 P1/P2 기능, 목 데이터를 실제 연동으로 바꾸는 일 등)
```

## README.md 구조

실행 방법(한 줄), 프로젝트 구조, 기술 스택. 짧게 — 10줄 내외.
````

- [ ] **Step 5: frontmatter 유효성 검증**

Run: `for f in agents/*.md; do python3 -c "
import sys, re
text = open(sys.argv[1]).read()
m = re.match(r'^---\n(.*?)\n---\n', text, re.S)
assert m, 'no frontmatter'
fm = m.group(1)
assert re.search(r'^name: \S+', fm, re.M), 'no name'
assert re.search(r'^description: \S+', fm, re.M), 'no description'
print(sys.argv[1], 'OK')
" "$f"; done`
Expected: 4줄 모두 `agents/<name>.md OK`

- [ ] **Step 6: Commit**

```bash
git add agents
git commit -m "feat: 역할별 에이전트 4종 (ideator/builder/designer/pitcher)"
```

---

### Task 3: 오케스트레이터 커맨드 `/hackathon:go`

**Files:**
- Create: `commands/go.md`

**Interfaces:**
- Consumes: Task 2의 에이전트 타입 이름 `ideator`/`builder`/`designer`/`pitcher`와 ideator 출력 형식, pitcher의 PITCH.md 구조
- Produces: 사용자 진입점 `/hackathon:go <아이디어>`

- [ ] **Step 1: commands/go.md 작성**

````markdown
---
description: 30분 해커톤 스프린트 — 아이디어를 병렬 분업으로 동작하는 프로토타입 + 발표자료로
argument-hint: <아이디어 한 줄>
---

# 30분 해커톤 스프린트

아이디어: $ARGUMENTS

$ARGUMENTS가 비어 있으면 사용자에게 주제 한 줄을 물어본 뒤 시작한다.

당신은 이 스프린트의 **오케스트레이터**다. 직접 구현은 최소화하고 병렬 서브에이전트에게
분업시킨다. 아래 파이프라인과 시간 규칙을 따른다.

## 시간 관리 (전 단계 공통)

- 시작 직후 `date +%s` 결과를 결과물 디렉토리의 `.sprint-start`에 저장한다.
- 각 단계 전환 시 `echo $(( $(date +%s) - $(cat .sprint-start) ))`로 경과 초를 확인한다.
- 단계별 마감(분): 킥오프 3 / 아이디어 발전 6 / 병렬 빌드 24 / 통합·검증 30.
- 지연되면 기능 컷 우선순위에 따라 P2 → P1 순으로 버린다. **24분(1440초) 시점에는
  빌드가 미완성이어도 무조건 통합·검증으로 전환한다.** 실행되는 것이 완성도보다 우선.
- 30분(1800초)을 넘기면 그 시점 상태로 최종 보고를 작성한다. 조용히 계속 달리지 않는다.

## 에이전트 스폰 공통 규칙

- 이 플러그인의 에이전트 타입 `ideator`, `builder`, `designer`, `pitcher`를
  Agent tool의 subagent_type으로 사용한다. 해당 타입이 목록에 없으면
  `general-purpose`로 스폰하되, 위 에이전트의 역할 규칙(담당 파일 제한, 계약 준수)을
  프롬프트에 직접 포함시킨다.
- **독립적인 에이전트는 반드시 한 메시지에서 동시에 스폰한다.**
- 에이전트가 실패하거나 결과가 비면: 파이프라인을 멈추지 말고, 해당 영역을 직접
  구현하거나 1회 재스폰한다.

## 0단계 — 킥오프 (0–3분)

1. 아이디어를 3–6단어 영문 kebab-case 슬러그로 바꿔 현재 작업 디렉토리 아래
   `<슬러그>/`를 만들고, 그 안에 `.sprint-start`를 기록한다.
2. **스택 선택**: 설치·빌드 시간이 0인 스택이 기본값이다.
   - UI가 있는 아이디어 → 단일 `index.html` (인라인 CSS/JS, 외부 CDN 금지)
   - CLI/데이터 아이디어 → 단일 `python3` 스크립트 (표준 라이브러리만)
   - 사용자가 명시적으로 스택을 지정했을 때만 다른 스택 사용
   - 외부 API가 필요한 기능은 목 데이터로 대체하고 PITCH.md에 명시
3. **모듈 분할과 파일 소유권 표**를 만든다. 예 (웹 앱 기준):

   | 에이전트 | 담당 파일 | 영역 |
   |---|---|---|
   | builder A | `app.js` | 코어 로직 |
   | builder B | `data.js` | 목 데이터/픽스처 |
   | designer | `index.html`, `style.css` | 마크업/스타일 |
   | pitcher | `PITCH.md`, `README.md` | 발표자료 |

   같은 파일을 두 에이전트에 배정하지 않는다. 단일 HTML 스택이면 마크업/스타일은
   `index.html`(designer), 로직은 `app.js`(builder)로 파일을 분리해 `<script src>`로
   연결한다.
4. **인터페이스 계약**을 확정한다: 함수 시그니처, 데이터 형식(JSON 스키마 수준),
   builder JS가 의존하는 DOM id/클래스 이름. 이 계약 전문이 각 에이전트 프롬프트에
   들어간다.
5. **기능 컷 우선순위**: P0(데모 필수) / P1(있으면 좋음) / P2(컷 1순위) 목록을 만든다.
   1단계의 ideator 결과로 갱신될 수 있다.

## 1단계 — 아이디어 발전 (3–6분)

ideator 3개를 **한 메시지에서 동시에** 스폰한다. 각각 다른 각도:

1. 사용자 가치 — 누구의 어떤 문제를 푸는가
2. 데모 임팩트 — 심사위원이 30초 안에 감탄할 순간
3. 구현 난이도 최소화 — 30분 안에 확실히 되는 범위

스폰 프롬프트 템플릿:

```
아이디어: <아이디어>
탐색 각도: <각도>
당신의 출력 형식(차별화 포인트 3개 / 데모 시나리오 / P0·P1·P2 / 리스크 한 줄)을 지켜라.
시간 예산: 2분.
```

세 결과를 병합해 최종 MVP(기능 목록, 데모 시나리오, 차별화 포인트)를 확정하고
킥오프의 파일 소유권 표와 계약을 갱신한다. 늦는 ideator는 기다리지 말고 받은
것만으로 진행한다.

## 2단계 — 병렬 빌드 (6–24분)

파일 소유권 표의 모든 에이전트를 **한 메시지에서 동시에** 스폰한다.
각 스폰 프롬프트에 반드시 포함:

```
작업 디렉토리: <절대경로>/<슬러그>/
담당 파일 (이 외 쓰기 금지): <목록>
인터페이스 계약 (글자 그대로 준수):
<계약 전문>
기능 명세:
<P0/P1/P2 목록 중 담당 영역>
시간 예산: 15분. P0부터. 시간이 부족하면 P1을 컷하고 P0 동작을 보장하라.
```

- pitcher에게는 채택된 아이디어·차별화 포인트·데모 시나리오·전체 기능 목록을 준다.
- 빌드 중 오케스트레이터는 놀지 않는다: 결과물 디렉토리 구조 준비, 실행 검증 명령
  준비(어떻게 실행해볼지), 데모 시나리오 리허설 계획을 정리한다.

## 3단계 — 통합·검증·데모 (24–30분)

1. **실행 검증**: 프로토타입을 실제로 실행한다.
   - Python/Node 스크립트 → 직접 실행하고 출력 확인
   - 웹 앱 → `python3 -m http.server`로 서빙 준비 + `node --check app.js` 등 문법 검증.
     브라우저 확인이 가능하면 실제로 열어 확인한다.
2. 깨진 곳은 즉시 수정한다 — 남은 시간이 3분 미만이면 직접, 아니면 builder 재스폰.
   수정 불가면 그 기능을 데모 시나리오에서 빼고 PITCH.md의 "다음 단계"로 옮긴다.
3. PITCH.md를 실제 결과물과 대조해 어긋난 부분을 갱신한다 (직접 수정해도 된다).
4. **최종 보고** (사용자에게, 이 형식으로):

```
## <프로젝트 이름> — 스프린트 완료 (총 <N>분)

**실행 방법:** <한 줄>
**검증 결과:** <실제 실행해서 확인한 것>
**데모 시나리오:** PITCH.md 참조 (90초 스크립트)
**컷한 것:** <P1/P2 중 안 만든 것>
**산출물:** <슬러그>/ 아래 파일 목록
```
````

- [ ] **Step 2: frontmatter + 참조 정합성 검증**

Run: `python3 -c "
import re
text = open('commands/go.md').read()
m = re.match(r'^---\n(.*?)\n---\n', text, re.S)
assert m and 'description:' in m.group(1), 'frontmatter'
assert '\$ARGUMENTS' in text, 'ARGUMENTS'
for name in ['ideator', 'builder', 'designer', 'pitcher']:
    assert name in text, name
print('OK')
"`
Expected: `OK`

- [ ] **Step 3: Commit**

```bash
git add commands
git commit -m "feat: /hackathon:go 오케스트레이터 커맨드"
```

---

### Task 4: 플러그인 검증 + 설치

**Files:**
- Modify: 없음 (검증·설치만. validate가 경고를 내면 해당 파일 수정)

**Interfaces:**
- Consumes: Task 1–3의 전체 플러그인 구조
- Produces: 현재 Claude Code 환경에 설치된 `hackathon@hackathon-sprint` 플러그인

- [ ] **Step 1: 플러그인 구조 검증**

Run: `claude plugin validate /Users/eunhomoon/Documents/dev/plugin/hackathon-sprint`
Expected: 유효 판정 (오류 0). 경고가 나오면 해당 필드를 수정하고 재실행.

- [ ] **Step 2: 로컬 마켓플레이스 등록 + 설치**

```bash
claude plugin marketplace add /Users/eunhomoon/Documents/dev/plugin/hackathon-sprint
claude plugin install hackathon@hackathon-sprint
```

Expected: 설치 성공 메시지.

- [ ] **Step 3: 설치 확인**

Run: `claude plugin list 2>/dev/null | grep -i hackathon && claude plugin details hackathon 2>/dev/null | head -20`
Expected: `hackathon` 플러그인이 목록에 있고, details에 커맨드 1개(go)와 에이전트 4개가 보인다.

- [ ] **Step 4: Commit (수정이 있었다면)**

```bash
git add -A
git commit -m "fix: plugin validate 경고 수정" # 수정이 없으면 생략
```

---

## E2E 검증 (계획 외 후속 작업)

설치 후 **새 Claude Code 세션**에서 샘플 아이디어로 실제 스프린트 1회 실행:

```
/hackathon:go 습관 추적 미니 앱
```

확인 항목: (1) 병렬 스폰 발생 (2) 30분 내 산출물 3종 (3) 프로토타입 실제 실행됨.
커맨드는 새 세션에서만 로드되므로 이 계획의 태스크로는 넣지 않는다.
