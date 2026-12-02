<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"/>
  <img src="assets/banner-light.svg" alt="Kyubum Jang - 제품을 만들고 검증하는 엔지니어" width="100%%"/>
</picture>

<br/>

<a href="https://www.notion.so/lawrencejang/KYUBUM-JANG-681280b273b04d4ca9f6bcd6d81e335d"><img src="https://img.shields.io/badge/Resume-10B981?style=for-the-badge" alt="Resume"/></a>&nbsp;<a href="https://www.linkedin.com/in/kyubumjang"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=for-the-badge" alt="LinkedIn"/></a>&nbsp;<a href="https://kyubumjang.github.io/"><img src="https://img.shields.io/badge/Blog-0F172A?style=for-the-badge" alt="Blog"/></a>&nbsp;<a href="https://www.notion.so/lawrencejang/2bc378e1e50f43349f0c968e9ba65768"><img src="https://img.shields.io/badge/About-0F172A?style=for-the-badge" alt="About"/></a>

<sub>장규범 · Seoul, Korea</sub>

</div>

---

문제를 정하고, 제품을 만들고, 그 결과가 맞는지까지 확인하는 엔지니어입니다. 프론트엔드 개발로 시작해, 지금은 커머스·B2B 서비스의 배포 품질을 맡으면서 그 일에서 반복되는 병목을 AI 기반 QC 플랫폼으로 만들어 사내에서 운영합니다.

AI로 만드는 속도는 누구나 빨라졌습니다. 그래서 저는 「내보내도 되는가」를 판단하는 쪽에 힘을 둡니다. 만든 것이 맞는지 재는 기준을 먼저 정하고, 못 잰 것은 0이 아니라 「미측정」으로 남깁니다.

프론트엔드 개발 경험이 있어 컴포넌트 상태와 API 응답을 직접 확인합니다. 결함은 "버튼이 안 눌려요"가 아니라 "이 조건에서 이 요청이 이 응답을 받고 이 상태로 남습니다"로 적고, 고치는 쪽과 확인하는 쪽이 한 번에 끝납니다.

> 나무처럼 꾸준히 가지를 뻗어, 결국 열매를 맺는 사람이 되고 싶습니다.

<details>
<summary><b>English</b></summary>

<br/>

I define the problem, build the product, and verify that what I built is right. I started as a frontend developer; today I own release quality for commerce and B2B services, and I turn the bottlenecks I keep hitting there into an AI-based QC platform that runs in-house.

Everyone can build faster with AI now, so I put my weight on the question "is this safe to ship?" I decide how something will be measured before I build it, and anything I could not measure is recorded as "not measured," never as zero.

Having written production frontend code, I read component state and API responses myself. A defect report says "under this condition this request returns this response and leaves this state," not "the button doesn't work," so the fix and the verification both finish in one pass.

</details>

## What I'm Building

배포 검수에서 반복되는 병목을 제품으로 만듭니다. 기획서에서 테스트 케이스를 뽑는 일과, 그 케이스를 실행해 결함까지 추적하는 일을 두 축으로 AI 기반 QC 플랫폼을 0→1로 설계·개발·배포했고, 지금은 팀 제품으로 함께 운영합니다.

> 사내에서 운영 중이며, 저장소는 비공개입니다.

**TC 생성 엔진** - 기획서와 Figma를 입력으로 테스트 케이스를 만들고, 만든 것을 다시 검사합니다. 중복은 임베딩 유사도로 걸러내고, 임베딩을 쓸 수 없는 환경에서는 문자 3-gram 자카드 유사도로 대신합니다. 커버리지는 요구사항 추적 매트릭스(RTM)로 계산하고, 기획서와 Figma가 어긋나는 구간은 갭으로 따로 뽑아 사람이 채웁니다.

**실행 · 결함추적 워크플로** - TC 실행부터 결함 추적, 역할별 대시보드까지. 14단계 TC 상태 머신을 서버에서 검증해 임의 전이를 막고, 결함 상태와 자동으로 연동합니다.

| 영역 | 내용 |
| :-- | :-- |
| **백엔드** | FastAPI · SQLAlchemy · Alembic - 상태 머신·권한 검사를 서버에서, LLM 호출은 단일 진입점으로 |
| **프론트엔드** | Next.js App Router · TypeScript · Zustand · React Query |
| **테스트** | pytest, Playwright E2E, pre-commit(ruff · eslint · gitleaks) + CI |
| **LLM** | Claude - 호출 진입점을 단일 서비스로 묶어 프롬프트·모델 교체와 실패 처리를 한 곳에서 관리 |

## How I Solve Problems

**AI에게는 사실을, 판단은 규칙과 사람에게 맡깁니다.**
같은 날 여러 서비스가 배포되는데 「어디를 얼마나 볼지」가 담당자 머릿속에만 있었습니다. 손으로 칸을 채우게 하면 아무도 쓰지 않으니, AI는 변경 제목에서 돈·권한·데이터·노출이 걸렸는지만 근거와 함께 뽑고 등급은 규칙이 계산하게 했습니다. 처음 몇 번은 사람이 먼저 고른 뒤에 AI 값을 보여 줘서 일치율을 잽니다.

**권한은 화면이 아니라 서버 한 곳에서 막습니다.**
다른 직무가 QC의 공식 판정을 덮어쓸 수 있는 경로를 발견했을 때, 화면을 막는 대신 모든 상태 전이가 지나는 함수 하나에서 막고 직무별 테스트를 붙였습니다. 화면에서 숨기는 것은 보안이 아닙니다.

**규칙이 많을수록 코드가 단일 진실원이어야 합니다.**
검수 기준을 사람이 외우게 하는 대신 서버가 거절하게 만들면, 그 기준은 팀이 바뀌어도 남습니다. 결정은 배경 → 선택지 → 결정 → 하지 않는 것 순서로 기록해 다음 사람이 이유까지 이어받게 합니다.

## How I Verify

QC로 일하며 얻은 습관을 제가 만드는 제품에도 그대로 씁니다.

**위험한 것부터 봅니다.** 기능 목록 순서로 테스트하면 시간이 모자랄 때 하필 마지막 항목이 잘립니다. 틀리면 되돌리기 어려운 구간을 먼저 확인하고 그 다음을 잘라냅니다.

**AI가 만든 것은 「만든 수」가 아니라 「남은 수」로 셉니다.** AI 생성 TC는 채택 ÷ 생성으로 재고, 놓친 것은 사람이 만든 목록과 대조해 따로 셉니다. 모델을 바꿀 때는 고정 평가셋으로 무엇을 잃었는지 먼저 확인합니다.

**지표가 오해를 부르면 지표를 고칩니다.** 결함을 못 잡은 AI TC가 만점을 받는 점수, 한 건만 통과해도 100%가 되는 검증률처럼 숫자가 실제를 가리는 곳을 찾아 분모부터 바로잡습니다.

**반복되는 확인은 자동으로 넘깁니다.** 회귀 검증을 병렬 스위트와 Playwright 자동점검으로 옮기고, 반복 작업은 AI 에이전트 스킬로 만들어 팀이 같은 방식으로 쓰게 합니다. 사람은 판단이 필요한 곳을 봅니다.

## What I Own

| 영역 | 대상 | 범위 |
| :-- | :-- | :-- |
| **QC&nbsp;Platform** | AI 기반 QC 플랫폼(사내) | TC 생성 엔진, 실행·결함추적 워크플로, 지표·대시보드 |
| **Release&nbsp;QC** | 애드콘 · 애드콘비즈 · 비즈애드콘 · 애드웰 | 위험 기반 배포 검수, 운영 환경 핵심 시나리오 점검, QC 리포트 |
| **Automation** | 서비스 자동점검 · 회귀 스위트 | Playwright · Python 검증 스크립트, AI 에이전트 스킬 |
| **External&nbsp;QA** | 외부 고객사 WEB / MOBILE | 테스트 계획서, 결함 관리, 품질 통계 대시보드 |

## Experience

| 기간 | 소속 | 역할 |
| :-- | :-- | :-- |
| 2025.04 ~ | **다우기술** 품질관리팀 | QC - 커머스·B2B 서비스 배포 검수, 자동점검, AI TC |
| 2022.12 ~ 2023.06 | **aaant** 개발팀 | Frontend - React · TypeScript |
| 2021.06 ~ 2021.08 | **시너지** 개발팀 | Frontend (인턴) |

## Toolbox

| 분류 | 스택과 쓰임 |
| :-- | :-- |
| **프론트엔드** | TypeScript, React, Next.js, React Query, Zustand, Recoil, Emotion, vanilla-extract |
| **백엔드** | Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL |
| **AI 개발** | Claude Code - 에이전트 워크플로, 스킬로 반복 작업 표준화, LLM 평가 |
| **테스트 자동화** | Playwright, pytest - 회귀 스위트와 서비스 자동점검 |
| **협업 · 관리** | Redmine, Notion, Slack, Excel |

## Work with me

이력서는 [Notion](https://www.notion.so/lawrencejang/KYUBUM-JANG-681280b273b04d4ca9f6bcd6d81e335d)에 정리해두었고, 커피챗과 문의는 [LinkedIn](https://www.linkedin.com/in/kyubumjang)으로 받습니다. 공부한 것은 [트리규의 개발 블로그](https://kyubumjang.github.io/)에 쓰고 있습니다.
