# Reusable Notify (Telegram) — v2

PR·리뷰·배포 알림을 **전 레포 공통 서식**으로 텔레그램에 보낸다. 호출 레포는 "언제 보낼지"만 정하고, 메시지 내용은 이 모듈이 GitHub 이벤트와 Actions API 에서 채운다.

```yaml
uses: KPNP-R-D/github-actions-module/.github/workflows/notify-telegram.yml@v2
```

> v1(`push | pr | merge | deploy`, 평문)은 `@v1` 태그에 그대로 남아 있다. v2 는 입력·Secret·서식이 다르므로 레포별로 옮긴다.

---

## 메시지 서식

- 이모지는 🧩(PR) 🟣(PR 머지) ⚫(PR 닫힘) ✅(배포 성공 · 리뷰 승인) ❌(배포 실패) 🔴(리뷰 변경 요청) 💬(리뷰 코멘트) 머리말과 PR 「리뷰」 줄의 🔴(필요) 🟢(불필요) 🟡(미정) ⚪(미기재), PR 「API 변경」 줄의 🔌, 차이 처리 알림의 🆕(등록) 📋(확정) 🚀(API dev 반영)만 쓴다.
- 첫 줄은 굵은 머리말이고 그 바로 아래가 **핵심 묶음**이다(PR 열림은 핵심 묶음 안을 빈 줄로 리뷰 / 레포·프로젝트·PR / 제목 / 작성자·브랜치·링크로 나눈다). 부가 정보는 빈 줄 뒤 **굵은 소제목**으로 묶는다.
- 소제목 줄을 뺀 모든 줄은 `항목: 값` 이다(PR 「PR」 번호 줄은 줄 전체를 굵게 하고, 「리뷰」 줄은 값별 이모지를 앞에 붙이고 줄 전체를 굵게 한다). 값이 없는 항목은 줄째, 항목이 하나도 없는 묶음은 소제목째 빠진다. 리뷰 알림만 예외다(아래).
- `parse_mode=HTML` 로 보내고 모든 값은 HTML 이스케이프한다. 링크 미리보기는 끈다.
- 링크는 `<a>` 로 감싸지 않고 URL 을 값으로 그대로 적는다 — 텔레그램은 보이는 글자와 주소가 다른 링크에 열기 확인창을 띄운다.

### PR

```
🧩 PR 열림                       ← PR 재오픈 / PR 리뷰 준비 완료
🔴 리뷰: 필요                     (굵게 · 🟢 불필요 / 🟡 미정 / ⚪ 미기재 · 본문 「## 👀 리뷰」 절 — 아래)
🔌 API 변경: 비호환 1 · 추가 2 · 동작 0   (굵게 · 본문 「## 🔌 API 변경」 절의 「요약:」 줄 — 아래)

레포: KPNP-Web
프로젝트: kpnp-champs              (inputs.project)
PR: #123                         (굵게)

제목: [fix] 품새 - …

작성자: jw
브랜치: fix/referee → dev
링크: https://github.com/KPNP-R-D/KPNP-Web/pull/123

상세                              (굵은 소제목)
리뷰어: mandykr, front           (이벤트 시점의 requested_reviewers · requested_teams)
변경: 커밋 3 · 파일 5 · +120 −30
라벨: bug, frontend
```

「리뷰」 줄은 PR 본문에서 읽는다. 제목이 `👀 리뷰` 인 `##` 절의 첫 값 줄(`>` 안내 인용·`<!--` 주석·빈 줄 제외)이 `필요` · `불필요` · `미정` 이면 그대로, 다른 값이거나 비었으면 `미기재` 로 적는다. 그 절이 없는 PR 은 줄째(뒤 빈 줄까지) 빠진다.

```markdown
## 👀 리뷰
> 필요 / 불필요 중 하나만 남겨주세요.

필요
```

「API 변경」 줄도 PR 본문에서 읽는다. 제목이 `🔌 API 변경` 인 `##` 절에서 `요약:` 으로 시작하는 첫 줄의 값을 적는다. 값이 `비호환 N · 추가 N · 동작 N` 형식이 아니면 `미기재`, 그 절이 없는 PR 은 줄째 빠진다. 절은 백엔드가 바꾼 API 계약을 프론트에 알리는 자리다(kpnp-tools `spec-gap-backend` 플러그인의 `api-change-notice` 가 쓴다).

```markdown
## 🔌 API 변경
> 프론트가 알아야 할 API 계약 변경입니다.

요약: 비호환 0 · 추가 1 · 동작 1

| 구분 | API | 변경 | 프론트 할 일 |
|---|---|---|---|
```

### PR 머지 · 닫힘

PR 이 닫히면 머지됐는지에 따라 한 건 보낸다. 레포·프로젝트·머지(닫음)·링크만 담는다 — 제목·작성자·브랜치·리뷰 줄·상세 묶음은 열림 알림에서 이미 보냈다. 머지된 PR 본문에 「API 변경」 절이 있으면 그 줄을 머리말 바로 아래에 한 번 더 싣는다(그 계약이 dev 로 간다는 신호).

```
🟣 #412 PR 머지                  ← ⚫ #412 PR 닫힘 (머지 없이 닫음)
🔌 API 변경: 비호환 0 · 추가 1 · 동작 1   (머지 · 절이 있을 때만)
레포: KPNP-Web
프로젝트: kpnp-champs              (inputs.project)
머지: mandykr                     (← 닫음: 닫은 사람)
링크: https://github.com/KPNP-R-D/KPNP-Web/pull/412
```

### 리뷰

PR 리뷰가 제출될 때마다(리뷰어별·회차별) 한 건씩 보낸다. 다른 알림과 달리 `항목: 값` 줄이 없다 — 머리말 아래는 「리뷰어 → 리뷰이」 줄과 링크 줄뿐이다.

```
✅ #412 리뷰 승인                 ← 🔴 #412 리뷰 변경 요청 / 💬 #412 리뷰 코멘트
alice → mandykr                  (리뷰어 → PR 작성자)

https://github.com/KPNP-R-D/KPNP-Web/pull/412#pullrequestreview-123456   (그 리뷰로 바로 가는 주소)
```

### 배포

```
✅ 배포 성공                      ← ❌ 배포 실패
레포: KPNP-Champs-Front
프로젝트: champs-front            (inputs.project)
환경: dev                         (inputs.environment)
브랜치: dev
실패 단계: deploy › 기동 확인       (실패일 때 · 처음 실패한 job › step)

변경 내용                         (굵은 소제목)
커밋: [docs] CI - … 외 2건 (push 에 묶인 커밋 수 · 20건부터 「이상」)
메시지: 긴급 패치                  (inputs.message 첫 줄)
태그: kpnp-champs/v1.2.3          (inputs.tag)

실행 정보                         (굵은 소제목)
실행자: mandykr (수동 실행 · 재실행 2회차)
소요 시간: 4분 42초               (실행 시작부터 알림까지)
실행 로그: https://github.com/KPNP-R-D/KPNP-Champs-Front/actions/runs/123456789
서비스: https://dev.example.com    (inputs.url)
```

### 기획서 차이 처리 (프론트·백엔드)

프론트가 기획서 차이를 Jira 에 올린(🆕 `gap-registered`) 시점, 백엔드가 차이 Story 의 행마다 분류를 확정한(📋 `gap-resolved`) 시점, 바뀐 API 계약이 dev 에 반영된(🚀 `api-deployed`) 시점을 「프론트·백엔드」 방에 알린다.
GitHub 이벤트가 아니라 로컬 Claude Code 스킬(kpnp-tools `spec-gap` · `spec-gap-backend` 의 `gap-resolve` · `api-change-notice`)이 호출 레포의 `workflow_dispatch` 를 실행해 보낸다.

```
🚀 API dev 반영                  ← 🆕 기획서 차이 등록 · 📋 기획서 차이 확정
비호환 0 · 추가 1 · 동작 0         (inputs.summary 첫 줄 · 굵게 · 300자까지)

👤 이백엔드(BE) → 김프론트(FE)      (inputs.from → inputs.to · 각 100자까지)

이슈: KYORUGI-400                 (inputs.issue_key)
제목: [KYORUGI-400] feat(kyorugi): 참가 목록에 QR 코드를 싣는다   (inputs.title · 200자까지)
프로젝트: kyorugi                  (inputs.project)
PR: #601 · https://github.com/KPNP-R-D/KPNP-Web/pull/601   (inputs.pr — 호출 레포의 PR)
링크: https://kpnp.atlassian.net/browse/KYORUGI-400   (inputs.url)
```

담당자 줄은 보내는 쪽 → 받는 쪽이다.

| event_kind | 보내는 쪽(`from`) | 받는 쪽(`to`) | 빈 쪽 표시 |
|---|---|---|---|
| `gap-registered` | 프론트 `(FE)` | 백엔드 `(BE)` | `미기재(FE)` · `미배정(BE)` |
| `gap-resolved` · `api-deployed` | 백엔드 `(BE)` | 프론트 `(FE)` | `미배정(BE)` · `담당 없음(FE)` |

`from`·`to` 가 둘 다 비면 담당자 줄 대신 `보낸 사람: <워크플로를 실행한 GitHub 계정>` 줄을 낸다.

---

## 보내는 조건

| event_kind | 호출 이벤트 | 보냄 | 보내지 않음 (job 은 성공) |
|---|---|---|---|
| `pr` | `pull_request` · `pull_request_target` | `opened` · `reopened` · `ready_for_review` · `closed`(머지 · 닫힘) | Draft PR(닫힘 포함), 그 밖의 action(`synchronize` 등), `pull_request` 이벤트의 Dependabot PR(작성자 기준 — 사람이 머지해도)·fork PR(삭제된 fork 포함) (Secret 이 넘어오지 않는다) |
| `review` | `pull_request_review` | `submitted` 이고 state 가 `approved` · `changes_requested` · 본문 있는 `commented` | 본문 없는 `commented`(인라인 코멘트 답글이 이것이 된다), `submitted` 가 아닌 action, fork PR |
| `deploy` | 아무 이벤트 | `result` = `success` · `failure` | `result` = `cancelled` · `skipped` |
| `gap-registered` · `gap-resolved` · `api-deployed` | 아무 이벤트(보통 `workflow_dispatch`) | 항상 | — |

실패로 끝나는 경우 — 잘못 호출했거나 설정이 빠졌다는 뜻이다.

- `event_kind` 가 위 여섯 값이 아니다
- 차이 처리 알림에 `issue_key` · `title` · `pr` 가 모두 비었거나, `pr` 이 숫자가 아니다
- `event_kind: pr` 를 pull_request 가 아닌 이벤트에서 호출했다
- `event_kind: review` 를 pull_request_review 가 아닌 이벤트에서 호출했다
- `deploy` 의 `result` 가 비었거나 위 네 값이 아니다
- `TELEGRAM_TOKEN` 또는 대상 채팅방 Secret 이 비어 있다 — **다른 방으로 대신 보내지 않는다**
- 텔레그램 API 가 오류를 돌려줬다 (응답 본문을 로그에 남긴다)

---

## 입력

| Input | 대상 | 설명 |
|---|---|---|
| `event_kind` | 공통 · 필수 | `pr` \| `review` \| `deploy` \| `gap-registered` \| `gap-resolved` \| `api-deployed` |
| `result` | deploy · 필수 | `success` \| `failure` \| `cancelled` \| `skipped` |
| `project` | 공통 | 프로젝트/서비스명 — 한 레포에 여러 서비스가 있으면 호출 레포가 변경 경로에서 뽑아 넘긴다 |
| `environment` | deploy | `dev` · `stg` · `prod` 등 |
| `message` | deploy | 배포 메모 (첫 줄만 쓴다) |
| `tag` | deploy | 배포한 태그 |
| `url` | deploy · 차이 처리 | 배포된 서비스 주소 · Jira 이슈 링크 |
| `issue_key` | 차이 처리 | Jira 이슈 키(여럿이면 쉼표) |
| `title` | 차이 처리 | 이슈 summary 또는 PR 제목 |
| `summary` | 차이 처리 | 한 줄 요약 — 행 수·1차 분류·확정 분류·API 변경 요약 |
| `pr` | 차이 처리 | 호출 레포의 PR 번호(숫자) |
| `from` | 차이 처리 | 보내는 쪽 담당자 이름(여럿이면 쉼표) — `gap-registered` 는 프론트, 나머지는 백엔드 |
| `to` | 차이 처리 | 받는 쪽 담당자 이름(여럿이면 쉼표) — `gap-registered` 는 백엔드, 나머지는 프론트 |

입력값은 모두 첫 줄만 쓴다.

## Secret

`secrets: inherit` 로 넘긴다.

| Secret | 쓰는 곳 | 범위 |
|---|---|---|
| `TELEGRAM_TOKEN` | 공통 | 조직 Secret (KPNP_Notifier_bot) |
| `TELEGRAM_TO_PR` | pr · review | **레포 Secret** — PR 방은 레포마다 다르다 |
| `TELEGRAM_TO_DEPLOY` | deploy | 조직 Secret (「배포」 방) |
| `TELEGRAM_TO_FE_BE` | 차이 처리 | 조직 Secret (「프론트·백엔드」 방 · private 레포 전체) |

봇이 대상 채팅방에 들어가 있어야 한다. 조직 Secret 은 Repository access 에 호출 레포가 포함돼야 한다.

⚠️ `TELEGRAM_TO_PR` 을 조직 Secret 으로 만들지 않는다 — `secrets: inherit` 는 레포 Secret 이 없으면 같은 이름의 조직 Secret 을 넘기므로, 레포 Secret 을 빠뜨린 레포의 PR 이 그 방으로 간다.

## 권한

호출 job 에 `permissions` 를 적으면 아래만큼 준다. 적지 않으면 호출 워크플로의 권한(최상위 `permissions`, 없으면 레포 기본값)을 따른다.

| 권한 | 없으면 |
|---|---|
| `actions: read` | 배포 알림에서 「소요 시간」·「실패 단계」 줄이 빠진다 (경고만 남기고 전송은 한다) |
| `contents: read` | push 가 아닌 배포(수동 실행 등)에서 「커밋」 줄이 빠진다 |

---

## 호출 예시

### PR 알림 — `.github/workflows/notify-pr.yml`

```yaml
name: Notify PR

on:
  pull_request:
    types: [opened, reopened, ready_for_review, closed]

jobs:
  notify:
    uses: KPNP-R-D/github-actions-module/.github/workflows/notify-telegram.yml@v2
    with:
      event_kind: pr
      # project: kpnp-champs   (선택 — 모노레포는 변경 경로에서 뽑아 넘긴다. 예: KPNP-Web .github/workflows/notify-pr.yml 의 detect job)
    secrets: inherit
```

### 리뷰 알림 — `.github/workflows/notify-review.yml`

```yaml
name: Notify Review

on:
  pull_request_review:
    types: [submitted]

jobs:
  notify:
    # 보내지 않을 리뷰는 러너를 띄우기 전에 거른다 — 모듈도 같은 조건으로 한 번 더 거른다
    if: github.event.review.state != 'dismissed' && (github.event.review.state != 'commented' || github.event.review.body != '')
    uses: KPNP-R-D/github-actions-module/.github/workflows/notify-telegram.yml@v2
    with:
      event_kind: review
    secrets: inherit
```

이 파일이 들어가기 전에 열린 PR 은 PR 브랜치에 새로 push 해야 알림이 간다 — 리뷰 이벤트가 쓰는 테스트 머지 ref(`refs/pull/N/merge`)는 base 갱신만으로 다시 만들어지지 않는다(2026-11-12 KPNP-Web PR #504 실측: base 반영 후 리뷰에 실행 0건 · ref 생성 시각이 반영 전).

### 배포 알림 — 배포 워크플로우의 마지막 job

```yaml
  notify:
    needs: [build, deploy]
    if: always()
    permissions:
      contents: read
      actions: read
    uses: KPNP-R-D/github-actions-module/.github/workflows/notify-telegram.yml@v2
    with:
      event_kind: deploy
      project: champs-front
      environment: dev
      # 앞 job 이 실패하면 deploy 는 skipped 가 된다 — 실패를 failure 로 접어서 넘긴다
      # needs 에 상류 job 을 전부 적는다. 빠진 job 의 실패는 skipped 로 묻혀 알림이 가지 않는다
      result: ${{ contains(needs.*.result, 'failure') && 'failure' || needs.deploy.result }}
    secrets: inherit
```

### 차이 처리 알림 — `.github/workflows/notify-fe-be.yml`

스킬이 `gh workflow run notify-fe-be.yml --repo <레포> --json < inputs.json` 으로 실행한다. `workflow_dispatch` 는 기본 브랜치에 파일이 있어야 실행된다. 이 알림 종류는 v2.8.0 부터 있다(`gap-resolved` 는 v2.9.0 부터, `from`·`to` 는 v2.10.0 부터) — `v2` 태그가 그 뒤를 가리킨 다음에 호출 워크플로를 넣는다.

```yaml
name: Notify FE-BE

on:
  workflow_dispatch:
    inputs:
      kind:
        type: choice
        options: [gap-registered, gap-resolved, api-deployed]
        required: true
      issue_key: { type: string, required: false }
      title: { type: string, required: false }
      summary: { type: string, required: false }
      project: { type: string, required: false }
      pr: { type: string, required: false }
      url: { type: string, required: false }
      from: { type: string, required: false }
      to: { type: string, required: false }

jobs:
  notify:
    uses: KPNP-R-D/github-actions-module/.github/workflows/notify-telegram.yml@v2
    with:
      event_kind: ${{ inputs.kind }}
      issue_key: ${{ inputs.issue_key }}
      title: ${{ inputs.title }}
      summary: ${{ inputs.summary }}
      project: ${{ inputs.project }}
      pr: ${{ inputs.pr }}
      url: ${{ inputs.url }}
      from: ${{ inputs.from }}
      to: ${{ inputs.to }}
    secrets: inherit
```

---

## v1 에서 옮기기

| v1 | v2 |
|---|---|
| `event_kind: push` | 없다 — 지우거나 실제 배포 job 의 `deploy` 알림으로 바꾼다 |
| `event_kind: merge` | `event_kind: pr` 의 `closed` — PR 알림 `types` 에 `closed` 를 더한다 |
| `event_kind: deploy` + `result: success` 고정값 | 실제 결과를 넘긴다 (위 예시의 `result` 식) |
| PR 알림을 `synchronize` 에도 호출 | `types: [opened, reopened, ready_for_review, closed]` 만 — 그 밖의 action 은 모듈이 건너뛴다 |
| `TELEGRAM_TO` 로 대신 보냄 | 대신 보내지 않는다 — `TELEGRAM_TO_PR`(레포) · `TELEGRAM_TO_DEPLOY`(조직) 를 등록한다 |
| Secret 을 하나씩 전달 | `secrets: inherit` |
| `permissions: contents: read` | 배포 알림 job 에 `actions: read` 를 더한다 |
