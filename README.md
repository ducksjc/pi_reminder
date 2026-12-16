# pi_reminder

왜 만들었는가?
에이전트는 시간이 흐르고 있다는 것에 대한 감각이 사람과 많이 다르다. 수십분 수시간이 걸리는 1회의 툴콜도 에이전트에게는 그저 다음 토큰결과로 다가올 뿐이기 때문이다. 하지만 local llm을 가지고 있다거나 어떤 이유로든 토큰 비용보다 시간 비용이 더 비싼 상황에서는 그러한 에이전트가 가진 본능적 시간감각은 상당히 비효율적이다. 이를 위해 agents.md에 어떤 말을 남긴다 하여도, 컨텍스트가 쌓이면 다시 본능(토큰량 위주의 사고방식)으로 돌아가기 때문에, 주기적으로 시간당 생산성 위주의 업무수칙을 상기시켜주기 위한 용도로 확장을 만들었다. 약 12시간의 실험을 거쳤고, 효과는 성공적이였다.


> 이 파일은 **사용자 문서**(설정 키·명령어)다. 유지보수 지식은
> `DESIGN.md`(설계 결정과 pi 내부 근거) · `PITFALLS.md`(함정) · `TESTING.md`(검증 3단계, 카피-페이스트 스크립트) 를 볼 것.
> 효과 평가는 `REVIEW.md`(innotant 12시간 감사, 재현 스크립트는 `audit/`). `handoff.md` 는 휘발성 상태만 담는다.

pi 세션에서 **매 n초마다** 아래 내용을 세션 컨텍스트에 주입하는 확장.

```
[reminder 2026-11-03 13:28:22 Tue] | context 123k/1M (12%) | 시간이 토큰보다 중요합니다. 시간당 생산성과 관련된 수칙을 유념하세요.
```

- 현재 시각: `연월일 시분초 요일`
- 컨텍스트 용량: `사용량/창 크기 (퍼센트)` — pi의 `ctx.getContextUsage()` 값(컴팩션/푸터와 동일한 추정치)
- 사용자 메세지: `reminder.json` 의 `message`

## 기본 동작 (context 모드) — 11-04 단순화: pi 에게 맡기고, 새 턴만 만들지 않는다

1. tick(주기 도달) → `pi.sendMessage(draft, { triggerTurn: false })` **한 줄이 전부**
2. 런 중이면 pi 가 `_pendingCustomMessages` 에 넣었다가 **turn_end 직후**(어시스턴트 툴콜과 그 툴 결과가 모두
   붙은 경계)에 단일 컨텍스트 엔트리로 append 한다. 런이 아니면 즉시 append.
   → 어느 쪽이든 **모델 요청은 하나도 늘지 않는다** (아래 실측).
3. **한 턴에 tick 이 여러 개 걸려도 중복 주입은 없다**: 넘긴 엔트리가 아직 flush 되기 전까지(`queuedDraft`) 다음
   tick 을 건너뛴다. `turn_end` / `agent_settled` / `agent_start` 에서 clear.
4. **주기는 세션 시작 기준 고정 그리드** — `agent_start` 에서 타이머를 다시 걸지 **않는다**.
   (11-03 에는 재앵커를 넣었으나 11-04 실조사에서 20~45분 공백의 원인으로 지목됨 — 아래 "11-04 실조사" 참조)
5. 유휴 상태에서는 `busyOnly: true` 면 스킵한다. 그래서 런이 시작하면 다음 그리드 지점(≤ 주기)에 첫 리마인더가 온다.

즉 리마인더는 **주기마다 정확히** 뜨고, 턴 경계에 붙지만, **새 턴을 강제로 시작하지는 않는다**.
`role:"custom"` 은 LLM 요청 직전 `role:"user"` 로 변환되므로 모델은 그대로 본다(`dist/core/messages.js` convertToLlm).
`display: true` 면 TUI에 **본문 한 줄로** 표시된다 (pi 기본 렌더러의 `[reminder]` 라벨·빈 줄·보라색 박스는 쓰지
않는다 — 세로 줄 낭비 때문에 확장이 자체 렌더러를 등록한다). 강제로 지금 띄우려면 `/reminder now`.

### 실측 (세션 jsonl, `P`=reminder 엔트리, `A:`=어시스턴트=모델 요청)

```
# 11-04, 인터벌 5초, 읽기 12회 런
T U A T P A T A T P A T A T A T A T P A T A     assistant=13  reminder=3
# 통제군과 요청 수 동일 (읽기 12 + 마지막 DONE = 13). 리마인더 3개는 툴 결과 뒤 경계에 붙음.
# 5초×50초 런에서 tick 10개 중 주입은 3개 — 한 턴에 하나는 규칙이 중복을 막았다.
```

### 11-04 실조사: 이전 구현에서 10분이 아니라 20~45분마다 떴던 이유 (innotant 세션 12시간, 67회 주입)

| 원인 | 메커니즘 | 실측 |
|---|---|---|
| `agent_start` 재앵커 | goal 모드처럼 런이 1~2분마다 다시 시작되면 600초 그리드가 계속 뒤로 밀려 tick 이 아예 안 온다 | 세션 `20-26-45`: 21:17 → 22:02 **45분 공백**. goal-continuation 이 21:23~21:52 에 20회, 마지막 것(21:52:13) +600s = 22:02:13 에 정확히 주입 |
| "툴콜 없는 턴에서는 폐기" 규칙 | tick 이 런 종료 턴에 걸리면 폐기되고 다음 그리드까지 +10분 | 세션 `12-46-58` 21분, `14-04-34` 20분 공백 |

공백 없는 구간(단일 롱런)은 간격이 563~664초로 정상이었다.

### 참고: pi의 전달 방식 함정 (과거 구현이 여기서 막혔음)

`pi.sendMessage(msg, { triggerTurn: false })` 에서 **`triggerTurn: false` 를 명시해야** 한다. 옵션을 생략하면
pi 의 `sendCustomMessage` 분기 `isStreaming && options?.triggerTurn !== false` 가 참이 되어 **steer로 취급**되고,
런 종료 시 `agent.hasQueuedMessages()` = true 가 되어 **모델 요청이 하나 더 늘어난다**
(실측: 옵션 생략 `U A T A P A` = 요청 3 / `triggerTurn:false` `U A T A P` = 요청 2).
11-04 단순화 이후 **기본 경로가 바로 이 경로다** (`triggerTurn: false`). 확장이 `turn_end` boundary 에 반환하는
것은 아무것도 없다(핸들러는 `queuedDraft` 플래그만 clear 한다).

## 컨텍스트 경계 리마인더 (`contextThresholds`)

주기 리마인더와 병행 동작한다. 경계마다 메세지가 다르다.

- 체크 시점: **매 턴 경계(`turn_end`)** 와 런 종료(`agent_end`) 백스톱에서 `ctx.getContextUsage().tokens` 를 경계와 비교. 12-16 이전에는 `agent_end` 뿐이었는데 goal 모드처럼 런이 수십 분~2시간 이어지면 경계 발화가 세션 끝까지 지연되는 결함이 실측되어(17시간 10세션 전사 감사) `turn_end` 로 확장했다. 체크 비용은 902 엔트리 세션에서 0.46ms/회(pi 의 컴팩션 검사가 이미 매 턴 같은 계산을 한다)
- 경계를 넘고 안 뜬 적이 있으면 그 경계의 `message` 를 주입 (`triggerTurn:false` → **새 턴/요청 없음**)
- 경계당 **세션당 1회**. usage 가 경계 아래로 내려가면(컴팩션 후 등) 다시 무장된다
- `tokens` 가 `null`(컴팩션 직후) 이면 건너뜀
- 한 번에 여러 경계를 넘으면 **오름차순으로 전부** 주입된다 (중복 가드 우회 — 근거는 DESIGN 결정 7)
- 세션 재개(`-c`/`--resume`) 시 fired 집합이 리셋되므로 이미 넘은 경계는 1회 더 뜬다 (설계)

### 실측 (12-15, 로컬 qwen4-35b 358.4k, 경계 20000/30000, `pi -p`)

```
T U A T T T A P P    requests=2  reminders=2   ← 20000·30000 오름차순, 마지막 어시스턴트 뒤 경계에 인접
```

### 실측 (12-16, turn_end 체크 이후, 경계 15000/50000, goal 모드 단일 런, `pi -p`)

```
U A T A T P[KJ15] A T A T A T P[KJ50] A.stop    requests=6 (=통제군)  reminders=2
```

- `P[KJ15]` 는 첫 큰 읽기 직후 턴 경계(추정 18.5k), `P[KJ50]` 는 세 번째 읽기 직후 턴 경계(51k) — **둘 다 런 중간**에 붙었다. 구(舊) 코드라면 두 개가 세션 끝에 몰려 붙었을 자리다 (17시간 감사에서 실측된 결함).

요청 수는 모델 자체 행동분만(리마인더가 새 요청 0건). 세션 재개 런에서 모델이 리마인더를 실제로 보고
지정 숫자("30000")를 출력 — 주입 메세지가 모델에게 도달함도 확인.

## 파일

| 파일 | 설명 |
|---|---|
| `reminder.ts` | 확장 본체 (pi는 jiti로 TS를 바로 로드) |
| `reminder.json` | 워크스페이스 설정 (주기 초, 메세지 등) |

## 설정: `reminder.json`

탐색 순서: `PI_REMINDER_CONFIG` → 세션 cwd → 부모 디렉터리(최대 5단계) → `<agent-dir>/reminder.json`
(기본 `~/.pi/agent/reminder.json`, `PI_CODING_AGENT_DIR` 로 변경)

```json
{
  "enabled": true,
  "mode": "context",
  "display": true,
  "intervalSeconds": 600,
  "message": "시간이 토큰보다 중요합니다. 시간당 생산성과 관련된 수칙을 유념하세요.",
  "contextThresholds": [
    { "tokens": 300000, "message": "컨텍스트가 300k에 도달했습니다. 새 작업은 하지 말고 마무리에 집중하세요." },
    { "tokens": 350000, "message": "컨텍스트가 350k에 도달했습니다. 핸드오프를 작성하세요." }
  ],
  "busyOnly": true,
  "skipWhenPending": true,
  "includeClock": true,
  "includeContext": true,
  "includeModel": false,
  "statusLine": true,
  "notify": true,
  "notifySkipped": false
}
```

| 키 | 기본값 | 의미 |
|---|---|---|
| `enabled` | `true` | reminder 온/오프 |
| `mode` | `"context"` | `context`: 툴콜 루프 안에서만 주입(런 종료 시·유휴 시 미주입, 기본) · `steer`: 예전 동작(`sendUserMessage` steer) · `user`: 항상 실제 사용자 메시지로 보내 새 턴/큐를 만듦 |
| `display` | `true` | context 모드에서 TUI에 표시할지. `false`면 모델 컨텍스트에만 들어간다 |
| `intervalSeconds` | `600` (10분) | 주기(초). 정수 권장 (1 미만은 1초로 반올림) |
| `message` | 위 한국어 문장 | 매 tick마다 함께 넣을 메세지 |
| `contextThresholds` | `[]` | 컨텍스트 경계 리마인더 배열 (위 섹션 참조). 항목 `{ "tokens": 정수, "message": 문장 }`. 매 턴 경계(및 런 종료)에 usage 비교, 경계당 세션당 1회 주입, 아래로 내려가면 재무장. 새 턴/요청 없음 |
| `busyOnly` | `true` | **에이전트가 작업 중일 때만** 보낸다. 유휴 tick 은 스킵되므로 런 시작 후 다음 그리드 지점(≤ 주기)에 첫 리마인더가 온다 |
| `skipWhenPending` | `true` | 이미 대기 중인 steering/follow-up이 있으면 이번 tick 생략 |
| `includeClock` | `true` | 시각 포함 |
| `includeContext` | `true` | 컨텍스트 용량 포함 |
| `includeModel` | `false` | 모델 id 포함 |
| `statusLine` | `true` | 푸터에 `reminder: every 10m (~7m left)` 표시 |
| `notify` | `true` | tick마다 "reminder: context entry at turn_end ..." 같은 짧은 notify 표시 |
| `notifySkipped` | `false` | `false`면 **스킵된 tick은 알림하지 않는다** (유휴 상태에서 매 주기 뜨는 `reminder: idle (busyOnly=true, skipped)` 방지). `true`로 두면 스킵도 알림 |

`reminder.json` 은 **tick마다 mtime 검사 후 재로드**되므로, 세션을 끄지 않고 주기/메세지를 바꿀 수 있다.
경로 덮어쓰기: `PI_REMINDER_CONFIG=C:\path\to\reminder.json`

## 동작 (mode 별 전달)

- `context` (기본) — `pi.sendMessage(draft, { triggerTurn: false })`. pi 가 런 중이면 turn_end 직후(툴콜+결과 경계)에,
  런이 아니면 즉시 컨텍스트 엔트리로 append 한다. 새 모델 요청 없음. 유휴 시에는 `busyOnly` 가 스킵.
- `steer` — `pi.sendUserMessage(text, { deliverAs: "steer" })`. 현재 어시스턴트 턴의 툴 호출이 끝난 뒤 다음 LLM 호출
  직전에 전달된다. 런이 이미 끝난 뒤라면 큐되어 **새 턴을 만든다**.
- `user` — `pi.sendUserMessage(text)`. 항상 사용자 메시지로 취급된다(토큰 소모 큼).
- 유휴 상태 → 기본(`busyOnly: true`)에서는 **보내지 않는다**.
- `pi` 설정의 `steeringMode`(`all` / `one-at-a-time`)은 `steer`/`user` 모드에만 적용된다.

## 명령어

```
/reminder              # 상태 출력 (주기, mode, 다음 시각, 마지막 전송, 마지막 문구, 설정 경로)
/reminder status
/reminder now          # 지금 즉시 전송 (busy/idle 무관, 강제)
/reminder on | off
/reminder every 90      # 이번 세션에서만 주기를 90초로 (숫자만 = 초)
/reminder every 5m      # = 300초 (90s, 0.5m, 1h 도 허용)
/reminder msg <text>   # 이번 세션에서만 메세지 변경
/reminder mode <context|steer|user>   # 이번 세션에서만 전달 방식 변경
/reminder reload       # reminder.json 기준으로 세션 오버라이드 초기화
```

## 로드 방법

임시 (한 번만):

```bash
pi --extension ./reminder.ts
```

항상 로드 (사용자 전역) — **설치됨**:

```
~/.pi/agent/extensions/reminder.ts   # 확장
~/.pi/agent/reminder.json            # 전역 기본 설정 (워크스페이스에 reminder.json 이 있으면 그것이 우선)
```

프로젝트별: `<project>/.pi/extensions/reminder.ts` (프로젝트 신뢰 승인 필요).

## 검증 결과 (실측)

**mock** (jiti로 확장 로드 + mock `ExtensionAPI`, pi-tui 는 alias 로 연결):
- 11-04 단순화 후 7/7: idle tick 미발생 / busy tick 은 `{triggerTurn:false}` 로 send / flush 전 중복 건너뛰기 /
  `turn_end` 후 다음 tick 재전송 / `turn_end` 는 entries 를 아무것도 반환하지 않음 / `/reminder now` → `{triggerTurn:false}` /
  `agent_start` 는 그리드를 재앵커하지 않고 queued 플래그만 clear
- `notifySkipped`: 유휴 tick 알림 없음 / 주입 시 알림 / `notifySkipped:true` 면 스킵도 알림
- 한 줄 렌더: `render(400)` 결과가 **1 줄**, `[reminder]` 라벨·빈 줄·박스 없음

**엔드투엔드** (`pi -p -nc`, 전역 확장 로드, `intervalSeconds: 3`):
```
U A:toolUse1 T P A:stop0      assistant=2  reminderEntry=1   → 마지막 어시스턴트 뒤에 엔트리 없음 ✅
```
(`P`=reminder 엔트리, `A:`=어시스턴트=모델 요청, `T`=툴 결과) 3초 주기였지만 툴콜 경계가 1번이라 주입도 1번,
나머지 tick들은 런 종료 지점에 걸려 폐기됐다.

**함정**: `pi --list-models` 는 확장을 로드하지 **않는다** (오류도 출력되지 않음) → 로드 검증에는 print 모드(`pi -p`)를 쓸 것.

**경계 mock** (`audit/mock_threshold.mjs`, 12-16): 16/16 — 경계 아래 미발화 / 경계 통과 1회 발화(`triggerTurn:false`) /
중복 미발화 / 런 active 중(isIdle=false)에도 발화 / `tokens:null` 스킵 / 부분 하향 시 미발화·재무장 / 한 번에 두 경계 동시 발화 /
`session_start` fired 리셋 / 잘못된 항목(0·문자열·message 없음·null) 필터링 / **turn_end 런 중간 발화 + agent_end 중복 없음**(12-16). **주의: mock ctx 는 `isIdle: () => false` 로 해야** —
agent_end 시점에 런이 아직 active 라는 현실(1차 e2e 에서 발견한 queuedDraft 함정)을 반영해야 한다. 설정을 다시 쓰는
시나리오는 **쓰기 전에** sleep(60ms) — mtimeMs 해상도 충돌로 캐시가 안 갱신되는 flaky 실측(12-16).
