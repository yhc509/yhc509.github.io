---
title: "AI E2E 테스트 자동화 시스템"
date: 2026-12
description: "게임에서 AI 에이전트에게 조작(손)과 관측(눈)을 주고, 탐색과 회귀 스크립트, 자가 진단 루프로 E2E 테스트를 자동화하는 설계 정리."
marp: true
theme: presentation
size: "16:9"
paginate: true
html: true
lang: ko
draft: true
style: |
  section { padding: 48px 60px 42px; }
  section h1 { margin-block: 0.15em 0.45em; }
  section .cases { display: flex; gap: 16px; margin: 14px 0 18px; }
  section .case { flex: 1; background: #f4f7fb; border: 1px solid #dbe4f0; border-radius: 12px; padding: 14px 16px; font-size: 0.74em; line-height: 1.5; }
  section .case h3 { margin: 0 0 8px; font-size: 1.08em; color: #1e3a5f; }
  section .case ul { margin: 0 0 8px; padding-left: 1.2em; }
  section .case .src { margin: 0; font-size: 0.88em; }
  section .box { background: #f4f7fb; border: 1.5px solid #2a7ae2; border-radius: 12px; padding: 14px 18px; margin-top: 14px; font-size: 0.82em; }
  section .box.ok { background: #e9f6ee; border-color: #2e9e5b; color: #175c33; font-weight: 400; }
  section .box.warn { background: #fdf3e0; border-color: #d97706; color: #7a4c00; font-weight: 400; }
  section .box strong { display: block; margin-bottom: 4px; color: #1e3a5f; }
  section .box.ok strong { color: #175c33; }
  section .box.warn strong { color: #8a5a00; }
  section .log { background: #f8fafc; border: 1.5px solid #1e3a5f; border-radius: 12px; padding: 14px 18px; margin: 12px 0 16px; font-size: 0.72em; line-height: 1.55; }
  section .log .hd { font-weight: 700; color: #1e3a5f; margin-bottom: 8px; font-size: 1.05em; }
  section .log table { width: 100%; border-collapse: collapse; margin: 0; font-size: 0.95em; }
  section .log td { border: 0; padding: 4px 8px; vertical-align: top; }
  section .log tr { background: transparent; }
  section .log .ts { font-family: ui-monospace, monospace; color: #55677d; white-space: nowrap; }
  section .log .tag { display: inline-block; min-width: 58px; text-align: center; padding: 1px 8px; border-radius: 999px; font-size: 0.85em; font-weight: 700; color: #fff; background: #2a7ae2; }
  section .log .tag.ui { background: #55677d; }
  section .log .tag.act { background: #2e9e5b; }
  section .log .tag.step { background: #1e3a5f; }
  section .log .tag.err { background: #b03a2e; }
  section .log .res { text-align: right; white-space: nowrap; font-weight: 700; color: #2e9e5b; }
  section .log .res.muted { color: #55677d; font-weight: 500; }
  section .log .res.fail { color: #b03a2e; }
  section.compact table { font-size: 0.72em; }
---

<!-- _class: title -->
<!-- _paginate: false -->

# AI E2E 테스트 자동화 시스템

게임에서 AI 에이전트에게 손과 눈을 주는 설계

2026-12

---

# 목차

- 1. 왜 게임 E2E 자동화인가
- 2. 어떻게 동작하나: 손·눈과 2-Tier 구조
- 3. 사람처럼 조작하고, 사실만 기록한다
- 4. 진단, 보고, 그리고 개선 루프

---

<!-- _class: divider -->

# 1. 왜 게임 E2E 자동화인가

## 웹과 API에서는 이미 돌아가는데, 게임에서는 어디서 막히나

---

###### 1. 배경

# E2E 테스트와 게임에서 자동화가 어려운 이유

E2E(End-to-End)는 사용자가 하는 그대로 처음부터 끝까지 확인하는 테스트다.

![w:1020](img/e2e-flow.svg)

- UI와 게임 로직이 얽혀 있어 자동화 코드를 붙이기 어렵다
- 가능한 게임 상태 조합이 너무 많아 전부 미리 다룰 수 없다
- 랜덤 요소 때문에 결과가 매번 달라져 재현과 판정이 어렵다

<div class="box ok">
<strong>랜덤이 시드 기반이면 재현할 수 있다</strong>
시드를 기록해 두면 같은 시드와 같은 입력으로 같은 결과를 다시 만들 수 있다.
</div>

그래서 게임 테스트는 대부분 사람이 직접 플레이하며 확인한다.

---

###### 1. 배경

# 사람이 직접 확인하는 비용

- 사람이 매번 확인하기엔 비싼 작업이 있다
  - 같은 흐름을 옵션별로 반복하는 확인
  - 특정 재화, 상태, 단계처럼 일부러 만들기 어려운 조건
  - 빌드마다 똑같이 반복하는 회귀 테스트
- 테스트 자동화를 만들어도 유지보수 비용이 계속 든다
  - UI 배치나 흐름이 바뀔 때마다 테스트 시나리오도 함께 깨진다
- AI는 코드를 고칠 수 있지만, 고친 결과를 게임 화면에서 직접 확인하지 못한다

<div class="box">
<strong>AI가 게임을 직접 조작하고 확인할 수 있다면?</strong>
반복 확인과 시나리오 유지보수를 에이전트에게 맡기고, 사람은 판정에 집중할 수 있다.
</div>

---

###### 1. 배경

# 웹·API 쪽의 AI E2E 테스트 사례

웹과 API에서는 이미 AI로 E2E 테스트를 자동화한 사례가 공개되어 있다.

<div class="cases">
<div class="case">
<h3>네이버 · Noir / MAFT (API)</h3>
<ul>
<li>API 문서를 넣으면 멀티 에이전트가 pytest 코드와 PR 생성</li>
<li>Noir API 6개에서 테스트 60개+, 버그 15개+ 발견</li>
<li>비용과 코드 형식 일관성 문제로 CI 통합은 보류</li>
</ul>
<p class="src"><a href="https://d2.naver.com/helloworld/3088532">d2.naver.com/helloworld/3088532</a></p>
</div>
<div class="case">
<h3>사이냅소프트 · 키냅스 (웹)</h3>
<ul>
<li>Playwright 에이전트(Planner · Generator · Healer)로 계획, 코드 생성, 실패 보정</li>
<li>매주 7명이 하던 회귀 테스트를 자동화 구조로 이전 중</li>
<li>병렬 실행 시 세션 꼬임과 멈춤으로 순차 실행으로 조정</li>
</ul>
<p class="src"><a href="https://www.synapsoft.co.kr/blog/38666/">synapsoft.co.kr/blog/38666</a></p>
</div>
<div class="case">
<h3>LY · Giftshop (웹)</h3>
<ul>
<li>구현은 AI가 바꿔도 합격 기준은 사람이 정한 명세에 고정</li>
<li>모호한 조건은 추측하지 않고 사람에게 질문</li>
<li>회귀 테스트 98개 → 196개로 확장, CI로 정기 실행</li>
</ul>
<p class="src"><a href="https://techblog.lycorp.co.jp/ko/ai-e2e-test-automation">techblog.lycorp.co.jp/ko/ai-e2e-test-automation</a></p>
</div>
</div>

- 세 곳 모두 웹 화면이나 API가 대상이라 Playwright, pytest 같은 기존 도구로 조작하고 확인한다
- 게임 화면 속 버튼과 상태는 이런 도구로 찾거나 누를 수 없다. 게임에는 다른 통로가 필요하다

---

<!-- _class: divider -->

# 2. 어떻게 동작하나

## 손·눈의 분리와 2-Tier 테스트 구조

---

###### 2. 구조

# 에이전트 루프: 뇌 · 손 · 눈

<div class="duo">
<div class="side">
<img src="img/react-loop.svg" style="width:480px" alt="ReAct 에이전트 루프">
</div>
<div class="main">
<ul>
<li><strong>뇌 (Thinking):</strong> 에이전트 모델이 현재 상태를 보고 다음 행동을 고른다</li>
<li><strong>손 (Tool):</strong> 게임 런타임 접근 명령과 화면 터치·입력 명령</li>
<li><strong>눈 (Observation):</strong> 현재 게임 상태 값, UI 트리, 스크린샷</li>
</ul>
<p>에이전트가 코드를 읽고 추측하는 대신, 실행 중인 게임을 직접 보고 누르며 판단한다.</p>
</div>
</div>

---

###### 2. 구조

# 전체 구조: 사람 ↔ 에이전트 ↔ 단말·에디터

![w:1020](img/architecture.svg)

- 에이전트는 사람이 자연어로 요청한 테스트를 분석해 시나리오로 바꾼다
- 시나리오를 한 단계씩 단말이나 에디터에 명령으로 보내 실행한다
- 실행 결과를 감시하다 기대와 다르면 원인을 분류한다
- 게임 버그가 아니라 시나리오 오류나 외부 요인이면 스스로 복구·수정한다
- 마지막에 사람이 읽고 판정할 수 있는 보고서를 남긴다

---

<!-- _class: compact -->

###### 2. 구조

# 게임 테스트의 두 층: 탐색 vs 시나리오 스크립트

AI가 게임을 조작하는 방식은 두 가지로 나뉜다.

| 항목 | 탐색 (상황을 보며 행동) | 회귀 (시나리오 스크립트 실행) |
|---|---|---|
| 방식 | 상태 보기 → 행동 → 상태 보기를 매 단계 반복 | AI가 순서를 미리 작성 → 실행 도구가 그대로 실행 |
| 상황 대처 | 예상 못 한 팝업·화면에도 그때그때 판단 | 시나리오에 없는 상황이면 멈추거나 실패 |
| 재현성 | 실행마다 AI 판단이 달라질 수 있음 | 빌드마다 같은 순서를 똑같이 반복 |
| 비용 · 속도 | 행동마다 AI가 추론해서 비싸고 느림 | 추론 없이 정해진 순서대로 진행해 싸고 빠름 |
| 프레임 단위 입력 | 1프레임 차이로 판정이 바뀌는 타이밍 입력을 맞추기 어려움 | 게임 안 코드가 타이밍을 맞춰 입력 |
| 비교 · 개선 | 과정이 확률적이라 전후 비교가 어려움 | 과정이 결정적이라 전후 비교가 쉬움 |
| 용도 | 처음 접하는 기능과 흐름 파악 | 빌드마다 반복하는 회귀 테스트 |

용도에 맞게 둘 다 쓴다. 처음에는 상황을 보며 흐름을 파악하고, 그 흐름을 스크립트로 고정해 다음부터 반복한다.

---

###### 2. 구조

# 스크립트가 있는데 왜 AI E2E인가

![w:1020](img/ai-e2e-loop.svg)

- 실행 자체는 결정적인 스크립트가 맡고, AI는 요청을 파악해 스크립트를 만들고 고치고 유지보수한다
- 실행 결과를 바탕으로 시나리오와 작업 절차를 스스로 보강하며 자동화 범위를 넓힌다
- 무엇을 했고, 무엇을 기대했고, 실제로 어땠는지를 기록으로 남긴다

---

###### 2. 구조

# 기본 명령: 빌드 안에는 원소 기능만 둔다

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">보기 · 읽기 명령</div></div>
<div class="bd">
<p>게임 상황을 같은 프레임에서 읽는다.</p>
<ul>
<li><strong>게임 상태:</strong> 현재 화면, 재화, 인벤토리 등</li>
<li><strong>게임 안 변수:</strong> 서비스·오브젝트 값을 직접 조회</li>
<li><strong>UI 상태:</strong> 활성 여부, 클릭 가능 여부, 텍스트, 가림 판정</li>
<li><strong>스크린샷:</strong> 화면 이미지와 UI 트리를 함께 저장</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">행동 · 입력 명령</div></div>
<div class="bd">
<p>사람이 하는 조작을 그대로 전달한다.</p>
<ul>
<li><strong>누르기:</strong> 버튼 탭, 좌표 터치</li>
<li><strong>고르기:</strong> 드롭다운, 탭 선택</li>
<li><strong>쓰기:</strong> 입력 필드 텍스트 입력</li>
<li><strong>스크롤:</strong> 스크롤 뷰 이동</li>
<li><strong>타이밍 조작:</strong> 프레임 단위 타이밍이 필요한 입력 전용 명령</li>
</ul>
</div>
</div>
</div>

- 빌드와 유지보수 비용을 줄이기 위해 원소적인 기능만 게임 빌드 안에 둔다
- 프레임 단위 타이밍이 필요한 입력만 예외로 게임 안에 전용 명령을 둬 에이전트와 단말 사이의 지연 영향을 줄인다

---

###### 2. 구조

# 시나리오 구성 ①: Step = 기본 명령의 조합

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">기본 명령</div></div>
<div class="bd">
<p><strong>게임 안 코드 · 바꾸면 재빌드 필요</strong></p>
<ul>
<li><strong>보기:</strong> 게임 상태 · 변수 · UI 상태 · 스크린샷</li>
<li><strong>행동:</strong> 누르기 · 고르기 · 쓰기 · 스크롤 · 터치</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">Step (예: 상점 진입)</div></div>
<div class="bd">
<p><strong>게임 밖 스크립트 · 빌드 없이 수정</strong></p>
<ol>
<li>로비 화면인지 상태 읽기</li>
<li>상점 탭 버튼 누르기</li>
<li>상품 카테고리 선택</li>
<li>상품 목록이 로드될 때까지 대기</li>
<li>상점 화면과 보유 재화 읽기</li>
</ol>
</div>
</div>
</div>

- 로비 이동, 튜토리얼 완료, 상점 진입처럼 자주 쓰는 흐름을 기본 명령으로 묶어 Step 하나로 만든다
- Step은 게임 밖 스크립트라서 UI 경로나 순서가 바뀌어도 게임 빌드 없이 고치고 추가할 수 있다

---

###### 2. 구조

# 시나리오 구성 ②: 시나리오 = Step의 조합

<div class="log">
<div class="hd">튜토리얼 완료 후 상점 구매 및 인벤토리 확인 (예시 시나리오)</div>
<table>
<tr><td class="ts">준비</td><td><code>set-state:target=currency,gold=1000</code></td><td class="res muted">테스트용 초기 재화 설정</td></tr>
<tr><td class="ts"></td><td><code>complete-tutorial</code></td><td class="res muted">튜토리얼 완료 후 로비 진입</td></tr>
<tr><td class="ts">구매</td><td><code>open-shop:tab=consumables</code></td><td class="res muted">상점 소비품 탭 열기</td></tr>
<tr><td class="ts"></td><td><code>tap:path={ITEM_CARD}</code></td><td class="res muted">대상 상품 카드 선택</td></tr>
<tr><td class="ts"></td><td><code>tap:path={PURCHASE_BUTTON}</code></td><td class="res muted">구매 버튼 누르기</td></tr>
<tr><td class="ts"></td><td><code>wait-until:condition=purchase-popup-closed</code></td><td class="res muted">구매 완료 팝업 닫힘 대기</td></tr>
<tr><td class="ts">확인</td><td><code>open-inventory</code></td><td class="res muted">인벤토리 화면 열기</td></tr>
<tr><td class="ts"></td><td><code>expect:item=potion_small,count=1,gold=900</code></td><td class="res muted">아이템 수량과 잔액 확인</td></tr>
<tr><td class="ts">정리</td><td><code>tap:path={CONFIRM_BUTTON}</code></td><td class="res muted">안내 팝업 확인 버튼 누르기</td></tr>
<tr><td class="ts"></td><td><code>return-home</code></td><td class="res muted">로비로 복귀</td></tr>
</table>
</div>

- 개별 Step을 이어 붙여 하나의 E2E 시나리오를 구성한다
- 조건이 바뀌면 Step 조합이나 기대값만 수정하고 게임 빌드는 그대로 쓴다

---

<!-- _class: divider -->

# 3. 사람처럼 조작하고, 사실만 기록한다

## 입력 신뢰성, 연결 구조, 타임라인과 이상 징후

---

###### 3. 조작과 연결

# 사람처럼 조작한다

- **버튼 가림 판정:** 실제로 그 좌표를 눌렀을 때 대상 버튼이 맨 위에 있을 때만 누른다
  - 다른 UI에 가려진 버튼은 테스트도 못 누른다. 이 실패 자체가 실제 버그 신호가 된다
- **터치·드래그:** 가상 조이스틱 이동이나 스와이프는 가상 손가락으로 사람 입력과 같은 경로를 태운다

![w:1020](img/virtual-finger.svg)

- **개발용 자동 플레이 기능, 게임 내부 함수 직접 호출은 금지한다**
  - 사람이 할 수 없는 방식으로 통과하면 실제 유저가 겪는 UI·입력 버그를 놓친다
  - 금지된 경로를 호출하는 코드는 자동 검사로 차단한다

---

###### 3. 조작과 연결

# 에이전트와 게임의 연결

![w:1020](img/connection.svg)

- 단말 앱이 접속을 기다리고 PC 실행 도구가 붙는다. 앱 테스트 메뉴에서 켜기 전에는 포트를 열지 않는다
- **USB 포트 포워딩:** PC와 단말이 다른 네트워크에 있어도 USB로 포트를 이어 접속한다
- **같은 네트워크 TCP:** 같은 네트워크에서 단말로 직접 접속하고, 접속을 켤 때마다 바뀌는 코드로 인증한다
- **에디터:** 같은 PC 안이라 네트워크 대신 파일 IPC로 명령과 결과를 주고받는다

---

###### 3. 조작과 연결

# PC와 단말이 주고받는 데이터

| 메시지 | 방향 | 내용 |
|---|---|---|
| 인증 | PC → 단말 | 첫 메시지에 접속용 인증 코드 전달. 틀리면 연결을 끊고 잠시 새 접속을 막는다 |
| 명령 · 결과 | PC → 단말 → PC | 한 줄짜리 명령을 보내면 한 줄짜리 결과 응답이 돌아온다 |
| 생존 신호 | 단말 → PC | 주기적으로 살아 있음과 현재 실행 중인 단계를 보낸다 |
| 결과 파일 | 단말 → PC | 타임라인 보고서와 스크린샷을 작은 조각으로 나눠 전송한다 |

- **연결이 잠시 끊기면:** PC 실행 도구가 재접속을 시도하고, 못 받은 결과는 재접속 뒤 다시 받는다
- **오래 끊기면:** 단말 쪽이 테스트를 중단하고 테스트용으로 바꾼 상태와 설정을 원래대로 돌린다

---

###### 3. 관측과 기록

# 테스트 타임라인: 사실만 시간순으로 남긴다

<div class="log">
<div class="hd">상점 구매 후 인벤토리 반영 확인 (예시 실행 기록)</div>
<table>
<tr><td class="ts">14:10:02</td><td><span class="tag">확인</span></td><td>기대: 초기 재화 설정 → 보유 골드 1000 반영</td><td class="res">충족</td></tr>
<tr><td class="ts">14:10:05</td><td><span class="tag ui">화면</span></td><td>상점 창 열림 · 로비 닫힘</td><td class="res muted"></td></tr>
<tr><td class="ts">14:10:06</td><td><span class="tag">확인</span></td><td>기대: 소비품 목록 로드 완료</td><td class="res">충족</td></tr>
<tr><td class="ts">14:10:08</td><td><span class="tag act">누르기</span></td><td>상품 카드의 '구매' 버튼</td><td class="res">확인 팝업 열림</td></tr>
<tr><td class="ts">14:10:11</td><td><span class="tag">확인</span></td><td>기대: 보유 골드 900 · 인벤토리 아이템 +1</td><td class="res">충족</td></tr>
<tr><td class="ts">14:10:14</td><td><span class="tag">확인</span></td><td>기대: 앱 재시작 후 인벤토리 수량 유지</td><td class="res">충족</td></tr>
<tr><td class="ts">14:10:15</td><td><span class="tag step">단계</span></td><td>상점 구매 및 인벤토리 확인 끝</td><td class="res">PASS</td></tr>
</table>
</div>

- 단계 시작·끝, 기대 vs 실제 결과, 누르기와 직후 화면 변화, 이상 징후를 시간순으로 적는다
- 타임라인은 버그인지 판정하지 않고 사실만 남긴다. 판단은 AI의 진단과 사람의 확인에서 한다

---

###### 3. 관측과 기록

# 성공·실패 외에 이상 징후도 기록한다

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">이상 징후 감지 기준</div></div>
<div class="bd">
<ul>
<li>에러 로그 발생</li>
<li>누르지 않았는데 열린 팝업</li>
<li>다른 UI에 가려져서 안 눌리는 버튼</li>
<li>평소보다 유난히 느린 구간</li>
<li>일정 시간 동안 화면·상태 변화 없음 (멈춤)</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">예: 설정 변경 흐름 중 열린 공지 팝업</div></div>
<div class="bd">
<ul>
<li>시나리오는 팝업이 뜨지 않는다고 기대했으므로 이상 징후로 기록된다</li>
<li>정상 조건에서 뜨는 안내라면 버그가 아니다 → 시나리오에 처리 단계를 보강한다</li>
<li>의도하지 않은 타이밍에 떴다면 → 게임 버그로 보고한다</li>
</ul>
</div>
</div>
</div>

---

###### 3. 관측과 기록

# 예외 상황의 타임라인

<div class="log">
<div class="hd">설정 변경 후 재시작 확인 중 예상 못 한 팝업 발생 (예시 실행 기록)</div>
<table>
<tr><td class="ts">15:20:11</td><td><span class="tag act">누르기</span></td><td>설정 화면의 '효과음 끄기' 토글</td><td class="res muted">상태 변경됨</td></tr>
<tr><td class="ts">15:20:12</td><td><span class="tag act">누르기</span></td><td>'저장' 버튼</td><td class="res muted">저장 완료 표시</td></tr>
<tr><td class="ts">15:20:18</td><td><span class="tag ui">화면</span></td><td>앱 재시작 후 로비 진입</td><td class="res muted"></td></tr>
<tr><td class="ts">15:20:19</td><td><span class="tag ui">화면</span></td><td>'이벤트 안내' 팝업 열림</td><td class="res muted"></td></tr>
<tr><td class="ts">15:20:19</td><td><span class="tag err">이상 징후</span></td><td>기대: 누르지 않았으면 팝업이 열리지 않음</td><td class="res fail">스크린샷 · UI 상태 저장</td></tr>
<tr><td class="ts">15:20:24</td><td><span class="tag step">단계</span></td><td>설정 메뉴 진입 시도</td><td class="res fail">FAIL</td></tr>
</table>
</div>

- 이상 징후가 잡히면 직전 행동 목록, 게임 상태, 스크린샷, UI 상태를 이상 보고서에 함께 묶어 남긴다
- 이 묶음을 보고 게임 버그인지, 시나리오가 놓친 정상 동작인지 가른다

---

###### 4. 진단과 루프

# 시나리오 실패 시 AI의 진단과 자가 수정

![w:1020](img/diagnosis-flow.svg)

| 원인 분류 | 조치 |
|---|---|
| 시나리오 문제 (버튼 경로 변경, 대기 조건 부족) | 시나리오를 고치고 바로 재실행 |
| 예상 못 한 팝업 | 멈춘 상태에서 처리하고 이어서 진행 |
| 간헐적 예외 (네트워크 에러, OS 예외) | 기록하거나 판단 후 다시 실행 |
| **게임 결함으로 의심** | **사람에게 보고** |

---

###### 4. 진단과 루프

# 작업 흐름 ①: 기대값 정하기 → 시나리오 작성

![w:980](img/workflow-loop.svg)

- 기대값을 정하려면 기획과 구현을 알아야 한다. 코드를 몰라도 작성은 가능하지만 참고하면 시행착오가 줄어든다
- **① 기대값 정하기:** AI가 기획서와 코드를 읽고 직접 플레이하며 스크린샷을 확인한다. 모호하거나 충돌하는 기준은 사람이 답한다
- **② 시나리오 작성:** AI가 진입·종료 조건을 코드에서 찾아 Step을 조합한다. 사람은 직접 본 증상과 기대를 답한다

---

###### 4. 진단과 루프

# 작업 흐름 ②: 실행·보고와 작업 절차 개선 루프

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">③ 실행 · 진단</div></div>
<div class="bd">
<ul>
<li>AI가 시나리오를 실행하고 실패 원인을 분류한다</li>
<li>시나리오 문제면 고쳐서 재실행한다</li>
<li>게임 결함으로 의심되는 항목만 보고로 넘긴다</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">④ 보고 · 판정</div></div>
<div class="bd">
<ul>
<li>AI가 기대 vs 실제 결과와 기대값의 출처를 함께 적는다</li>
<li>사람은 결함 의심 항목과 모호한 동작을 최종 판정한다</li>
<li>전체 로그 대신 근거가 모인 보고서만 본다</li>
</ul>
</div>
</div>
</div>

<div class="box warn">
<strong>작업 절차 문서 개선 루프</strong>
작업 중 사람에게 받은 지적과 실패 사례는 작업 절차 문서에 바로 반영해, 다음 시나리오 작성과 실행부터 같은 실수를 반복하지 않게 한다.
</div>

---

###### 요약

# 정리

- AI에게 게임을 직접 누르는 **손**과 같은 프레임의 상태·스크린샷을 읽는 **눈**을 줬다
- 빌드 안에는 원소 명령만 두고, Step과 시나리오는 빌드 밖 스크립트로 분리했다
- 실행 → 사실 타임라인 기록 → 원인 분류 → 시나리오·작업 절차 개선 → 재실행 루프로 자동화 범위를 넓힌다

<div class="box">
<strong>사람의 역할은 그대로 남는다</strong>
모호한 기대값 확정, 결함 최종 판정, 절차 교정은 사람이 맡고, 반복 확인과 스크립트 유지보수는 에이전트가 맡는다.
</div>
