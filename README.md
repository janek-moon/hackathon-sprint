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

브랜드 디자인을 입히고 싶으면 아이디어에 덧붙인다:

```
/hackathon:go 반려식물 관리 앱 디자인: linear.app
```

[getdesign.md](https://getdesign.md) 카탈로그(GitHub `VoltAgent/awesome-design-md`,
linear.app·vercel·stripe·notion 등 74개 브랜드)에서 DESIGN.md를 가져와 designer의
스타일 계약으로 쓴다. 지정하지 않으면 아이디어 톤에 어울리는 브랜드를 자동 선택한다.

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
| 6–24분 | builder / data-scout / designer / pitcher 병렬 빌드 (파일 소유권 계약) |
| 24–30분 | 통합·실행 검증·데모 스크립트 확정 |

## 구성

- `commands/go.md` — `/hackathon:go` 오케스트레이터
- `agents/ideator.md` — 아이디어 각도 탐색 (읽기 전용)
- `agents/builder.md` — 기능 구현
- `agents/data-scout.md` — 목 데이터 조사·제작
- `agents/designer.md` — UI/비주얼
- `agents/pitcher.md` — PITCH.md / README 작성
