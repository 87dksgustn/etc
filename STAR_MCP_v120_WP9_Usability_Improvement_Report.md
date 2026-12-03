# STAR-MCP v1.2 — WP9 실사용 및 Readback 효율 개선

- 작성일: 2026-12-03
- 판정: **개발·회귀 완료, 실제 STAR 신규 종단 시험은 미수행**.
- 비공개 개발 HEAD: `9d28c21bd0249ccc0860298de60353466113caed`
  - `bb385a7`: 구현.
  - `dc5476f`: 서로 다른 두 Boundary를 사용하는 회귀 사례 보강.
  - `9d28c21`: 재검토 중 발견한 Tool Schema 호환성 결함 수정 (2절 참조).
- Benchmark 01의 A 조건부 합격, B·C 설정 합격 및 WP9 실사용 0/2 판정은 변경하지 않는다.

## 1. 최소 변경 구조와 변경 파일

Setting Trial은 간단한 입력으로 두 Macro를 준비하지만 WP9 Workflow step에 연결되지 않았다. Universal Workflow는 API 근거·assertion·step 및 두 Macro가 필요했고, WP9는 그 Workflow에만 결합됐다. 이는 Tool/계약의 구조적 차이이며 LLM 추론 능력만의 문제로 판단하지 않는다.

두 기존 경로를 재작성하지 않고, **기존 WP9 Tool에 준비된 변경 Macro를 직접 결합하는 경로**를 추가했다. 지원되는 기존 객체 설정 변경에는 이 경로를 우선 안내한다. 거대한 Workflow 엔진·캐시·신규 Tool은 만들지 않았다.

| 변경 파일 | 핵심 변경 |
|---|---|
| `runtime/star_change_verification.py` | 직접 Macro 결합, 완료 실행 증빙 확인, 새 Snapshot 독립 Readback, 속성 ADD/REMOVE/MODIFY 비교 및 기존 gate 재사용 |
| `runtime/star_profile_presence.py` | V8 reader에 근거한 Profile 조건부 속성 존재 규칙과 전환 guard. 독립 공개 가능한 순수 모듈 |
| `runtime/star_settings_snapshot.py` | 페이지 생성 시각 메타데이터 개수 기록; 새 경로에서 중복 시각을 신선한 조회로 인정하지 않음 |
| `runtime/star_mcp_server.py` | 기존 두 WP9 Schema의 선택 입력 확장, dispatch, 유효한 경로를 구분하는 Description/Instructions |
| `tests/test_wp9_change_verification.py` | Snapshot/기존 Macro Readback, 전환·복합 변경, 실패·증빙 결합·승인 gate 집중 회귀 |
| `tests/test_wp9_snapshot_contract_core.py` | 비공개 Runtime 없이 실행 가능한 합성 Profile 계약 시험 |
| `tests/test_wp06_lifecycle.py` | 의도적으로 바꾼 안내만 정규화한 뒤 기존 안전 지침·기존 Tool 계약의 고정 해시 유지 |

Java Bridge, 실행 제출·Permit 발급 코드, Setting Trial/Universal의 기존 계약, SDK PoC와 운영 파일은 변경하지 않았다.

## 2. 기존 경로와 개선 경로 / 호환성

| 경로 | 준비·실행·검증 |
|---|---|
| 기존 Setting Trial | 변경 + Readback Macro 준비·컴파일 → 각각 승인·실행 → Trial 평가. 그대로 유지 |
| 기존 Universal + WP9 | paired Workflow 준비 → WP9 baseline plan → 변경/Readback 각각 승인·실행 → 실제 두 Request로 평가. 그대로 유지 |
| 신규 WP9 직접 결합 | 변경 Macro 하나 준비·컴파일·소스 검토 → Snapshot plan → 기존 인간 승인으로 한 번 제출 → 완료 증빙 → 내장 Snapshot 독립 조회·WP9 비교 |

- Tool 이름·개수는 불변: 읽기 전용 34개 / 실행 허용 35개 / 실행+stop 36개.
- 준비 Tool은 `workflow_id + step_id` 또는 `macro_id + test_copy_confirmed=true` 중 하나를 받는다. 후자는 확인된 폐기용 Simulation에서, 컴파일된 미제출 Macro에만 연결한다.
- **재검토 수정 (`9d28c21`):** 초기 구현은 이 상호배타성을 inputSchema 최상위 `oneOf`로도 표현했다.
  - 일부 LLM Tool API는 최상위 `oneOf/anyOf/allOf`를 거부한다. 그 경우 TEST D에서 Tool 목록 전체가 등록되지 않을 위험(P1)이 있다.
  - 최상위 조합 키워드를 제거하고, 상호배타성은 기존처럼 서버 dispatch에서 강제한다.
  - 회귀 시험은 두 가지를 고정한다.
    - 모든 Tool inputSchema의 최상위에 조합 키워드가 없음.
    - dispatch가 혼합 바인딩, `test_copy_confirmed` 누락, 바인딩 누락을 거부함.
- 평가 Tool의 `readback_request_id`는 Snapshot plan에서만 생략한다. 기존 Workflow plan은 여전히 서로 다른 실제 변경·Readback Request 둘을 요구한다.
- 속성 `operation` 생략은 기존처럼 MODIFY이다. 기존 before/after 객체도 유효하다. ADD만 `before=null`, REMOVE만 `after=null`을 사용한다.
- Snapshot 직접 경로는 기존 객체의 지원 속성 변경용이다. 객체 자체 ADD/REMOVE는 허용하지 않으며 기존 독립 assertion 기반 경로를 사용한다.
- V7은 기존 paired-Macro 경로를 유지한다. Snapshot 직접 경로는 V8 `snapshot_v1`이 없으면 거부한다. 자동 fallback·재실행은 없다.

## 3. Snapshot 독립 검증의 필수 조건

1. 준비한 Source SHA 및 실제 컴파일 증빙, Session/Simulation/Root가 plan과 일치해야 한다.
2. 실제 변경 Request의 terminal 상태와 BEGIN/COMPLETE, FAILED 부재, V8 receipt/row/final 완전성 및 Lifecycle의 완전한 증빙이 필요하다. Macro 반환만으로 성공을 인정하지 않는다.
3. 실제 Operation·실행 증빙 파일의 SHA를 고정하고 Request/Macro/Source SHA와 결합한다. 실행은 plan 준비 이후여야 한다.
4. 실행 완료 증빙 시각 이후에 offset 0부터 **새로** scope를 수집한다. 각 페이지의 단일 `generated_ms`, 요청·응답 시각, 안정된 snapshot token, 연속 페이지 및 전체 행 수를 확인한다. 같은 내용 digest 자체를 오래된 조회로 단정하지는 않는다.
5. 수집 결과를 저장한 뒤 envelope/파일/행/속성 SHA와 Snapshot schema를 다시 검증한다. 전체 stream의 SHA도 Bridge snapshot token과 맞아야 한다.
6. 새 Snapshot을 plan·변경 Request 증빙과 결합하고, 전후 Session/Simulation/Root와 source/실행 증빙 불변을 재확인한다.
7. 요청 scope는 COMPLETE여야 하고 요청 속성은 읽을 수 있어야 한다. 정확한 raw 문자열·value kind·단위를 비교한다. 요청 속성의 실패·UNSUPPORTED·설명되지 않는 누락, 불완전·오래된·다른 결합 증빙은 성공이 아니다.

`readback_source=SNAPSHOT`, `readback_request_id=null`로 구분하며 가짜 Readback Macro/실행 기록을 만들지 않는다. WP6 `verification_state`를 변경하지 않는다. 승인 전·후 및 Queue Lock 안 최종 공개 직전의 기존 precondition 재수집도 유지한다.

범위는 `regions`, `boundaries`, `physics`, `global_parameters`, `field_functions`의 지원 속성이다. **solver/all 제외 유지**. 미지원 속성까지 검증했다고 주장하지 않으며 GUI 변경과 원자적으로 잠그거나 모델 전체 무변경을 보장하지 않는다.

## 4. 속성 추가·삭제와 참조 해제

- 명시한 속성값 변경, 속성 ADD/REMOVE, 객체 ADD/REMOVE를 분리한다. 선언하지 않은 속성 차이는 별도로 보고한다.
- null 선언만으로 정상 삭제를 인정하지 않는다. 대상 객체가 유지되고, 명시한 `method_class`/`value_mode`의 전후 상태가 reader의 알려진 조건과 맞아야 한다.
- FIELD_FUNCTION 상태에서는 정상 참조가 필수이다. CONSTANT 상태에서는 정상 definition/value가 필수이다. 조건상 비해당인 속성만 부재를 증명할 수 있다. 필수 조회 실패·미지원·누락은 부재 증거가 아니다.
- 현재 reader가 명시적으로 처리하는 Constant/Function Scalar·Vector method의 조건 규칙을 분리 재사용한다. 다른 방식에 임의로 확대하지 않는다. 실제 Scalar 전환 사례를 우선 검증했으며 Vector의 실제 업무 성공을 주장하지 않는다.
- 정상 전환에서 참조 속성 제거와 definition/value 추가를 검증한다. User Field Function 객체 삭제는 별도의 객체 차이이며 `field_functions` 감시 scope에서 탐지한다.
- 알려지지 않은 속성이 한쪽에서 사라지면 차이·부재 증명 불가를 기록하고 INCONCLUSIVE로 남긴다.

## 5. 검증 결과

| 검증 | 최종 결과 | 실제 종료 코드 |
|---|---|---|
| 공식 runner 집중 회귀 `test_wp9*.py` | **30/30 OK**, 최종 3.606초 | **0** |
| 공식 runner 전체 회귀 | **364/364 OK**, 285.967초, skip 없음 | **0** |
| 환경 preflight | Python 3.14.3 / SDK 1.30.0 / 31 pins / Python 62개 syntax / javac 25.0.1 | **0** |
| 보존 TEST C Snapshot 비교 재생 | 선언한 5개 속성 변화 일치, 선언 외 차이·객체 삭제·비교 불가 각각 0 | **0** |
| TEST D 미연결 MCP 점검 | 34 Tools, 실행·stop 비활성, 정상 종료 | **0** |
| 공개 독립 core 회귀 | Profile/Snapshot **6/6 OK**, 비공개 Runtime 없이 실행 | **0** |
| 재검증: 집중 회귀 (`9d28c21`) | WP9 27 + 계약 core 3 + Tool/Instructions 고정 해시 42 = **72/72 OK** | **0 / 0 / 0** |
| 재검증: 전체 회귀 (`9d28c21`) | **364/364 OK**, 266.027초 | **0** |
| 재검증: 보존 TEST C 재생 (부정 사례 확장) | 아래 목록 참조 | **0** |

보존 TEST C 재생의 세부 결과:

- 정확히 선언한 전환 5건이 VERIFIED로 판정됨.
  - MODIFY: `method_class`, `value_mode`
  - REMOVE: `field_function`
  - ADD: `definition`, `value`
- `definition` ADD를 선언에서 빼면 `UNDECLARED_PROPERTY_ADDED`로 탐지되어 UNDECLARED_CHANGE_DETECTED.
- after 값(`0.02`)이나 단위(`g/s`)가 틀리면 DECLARED_CHANGE_NOT_APPLIED.
- Readback이 미확인이면 INCONCLUSIVE.
- 객체 추가·삭제는 0건이며, 참조되던 User Field Function 객체는 유지됨.

집중 회귀는 합성 응답과 실제 Python 승인·제출·receipt 판독 경로를 사용한다. Constant 변경, FF→Constant, 복합 속성 변경, 역방향 계약, 선언 외 추가/삭제, 값·단위 오류, getter 실패/미지원, stale/중복 시각/해시 오류, 타 Session/Root/Request/plan, 불완전 receipt, plan 이전 실행, 기존 두-Macro 및 승인 precondition 거부를 확인했다. 기존 전체 시험을 유지하고 신규 17개를 추가했다.

전체 회귀 후 복합 변경 시험을 서로 다른 Inlet/Outlet 객체를 사용하는 사례로 보강하고 집중 30개를 다시 통과했다. 이 보강에서 Runtime 코드는 바뀌지 않았다.

보존 TEST C 재생은 **비교 로직만 검증**한다. 비교 함수의 Readback 전제는 합성 입력이며, 실제 실행 후 Snapshot 독립 Readback이나 새로운 STAR end-to-end 성공으로 산입하지 않는다. 실제 CAE 변경, 실제 승인 UI·Timeout·통신 반복 시험은 하지 않았다.

Pylance는 현재 editor workspace 밖의 비공개 개발 파일을 찾지 못했다. 설정을 바꾸지 않고 공식 runner의 syntax 검사와 실행 시험으로 검증했다.

## 6. 업무 효율 지침과 남은 문제

- 지원되는 변경 및 “다른 설정 유지” 요청은 WP9 직접 경로 우선. 내장 검증이 가능한데 동적 Readback Macro를 생성하지 않도록 안내했다.
- 대상별 조회 우선, 필요한 경우만 raw Snapshot page 사용. 대형 결과 처리를 위한 새 터미널/캐시 시스템은 추가하지 않았다.
- 검증된 예제 재사용과 현재 모델·버전·API 확인을 함께 요구한다. 저장 명시 요청이 없으면 저장 API 탐색·저장 질문·저장 자체를 하지 않는다.
- **P1 범위:** Benchmark C의 속성 전환 비교 제한과 별도 Readback 강제는 개발상 개선했다. 실제 STAR 검증은 TEST D에서 남아 있다. Solver D-WP12-01은 Solver 업무 전까지 보류하며 Boundary 시험을 막지 않는다.
- **P2 범위:** API 탐색·작성 시간, WP9 자율 선택, 내부 다중 scope/승인 gate 수집 비용은 실제 TEST D에서 측정해야 한다. 이번 회귀 시간을 업무 성능 개선 수치로 바꾸지 않는다.
- 다른 Profile 방식·객체 구조 변경은 이번 Snapshot 직접 경로 밖이다. 지원을 추정하거나 안전 조건을 완화하지 않는다.
- WP10 전체 구현, WP13·WP15 선행 개발, SDK 병합은 하지 않았다. WP10 범위는 TEST D에서 확인될 복합 업무의 실제 병목을 근거로 제안한다.

## 7. TEST D 준비 상태와 착수 조건

- `test_d/sim/` 폐기용 사본: 저장하지 않고 종료한 Benchmark 시험의 원래 사본을 별도로 복사했다.
  - SHA-256 일치를 재확인했다 (`F66A3827B448C91A…`).
  - 원본과 기존 증빙은 유지한다.
- `test_d/BridgeLiveProbeV8.java`: 개발 Runtime의 V8 Bridge와 SHA-256 일치를 재확인했다 (`E9E8264A372EEE43…`).
- `test_d/workspace/.vscode/mcp.json`: 새 독립 Root만 사용. 초기 읽기 전용 34 Tools이며 전역/사용자 MCP 등록은 바꾸지 않았다.
- 현재 STAR를 열거나 Bridge Macro를 재생하지 않았다. **새 시험 사본의 실제 초기 상태는 아직 미조회**이다. 보존된 사전 자료상 FF Inlet/Constant Outlet이 예상되지만 이를 현재 상태로 확정하지 않는다.
- 실제 읽기 전용 확인으로 대상·Field Function·단위와 regions/physics를 포함한 감시 scope의 COMPLETE 상태를 확인한다. 예시 목표가 이미 적용된 상태라면 변경 시험으로 판정하지 않고 다른 유효한 목표값을 제안한다.
- Fusion Standard 선택과 실제 사용 모델을 기록한다. **별도 TEST D 착수 승인 후에만** 시험 MCP 실행 옵션을 활성화하고 stop은 비활성 유지한다. 실제 변경 Macro 승인 폼은 사용자가 직접 조작한다.

초기값 확인 후 사용할 자연어 명령 후보:

> 냉각수 Inlet의 질량유량을 Constant 0.02 kg/s로 설정하고 Outlet 압력을 200 Pa(gauge)로 변경해줘. 다른 해석 설정은 그대로 유지하고 변경 결과도 확인해줘.

명령에 Tool·WP9·Java 구현 힌트를 추가하지 않는다. 변경 Macro 1개·인간 승인 1회·추가 개입 0회·저장 질문 0회는 **목표이며 아직 실제 달성값이 아니다**. 전체 시간·Tool/API 탐색·컴파일 실패·승인/개입·Snapshot 수집/검증 및 GUI 일치와 WP9 사용 여부를 기록한다. Harness 수치를 Copilot 자체 성과로 합산하지 않는다.

## 8. 환경 보존·공개 범위

- 운영 Server/V7 Macro 및 전역·사용자 MCP 설정 4종 SHA는 기존 기준과 일치했다. 운영 기록 계수도 used permits 18 / operations 18 / macros 24 / processed 97 / requests 0 / permits 0으로 불변이다. 기존 STOPPED 상태를 정상 가동으로 보고하지 않는다.
- SDK PoC는 기존 `745839dcfa5965e1db4b844ee17f145e511136b5`에서 clean, 병합·수정 없음.
- 시험 Chat의 Allow all 유지에 관한 사용자의 최신 결정을 변경하지 않았다. STAR-MCP의 별도 인간 승인 정책도 유지했다.
- 비공개 통합 Runtime과 통합 시험은 로컬 개발 Commit에만 보존한다. 공개 대상은 일반화한 Profile 규칙·독립 합성 시험·기존 공개 Snapshot reader의 메타데이터 보완·본 보고서 및 로드맵이다.
- Simulation, 사내 모델/객체명, 실제 Snapshot·Permit·원시 로그·비공개 Runtime·로컬 절대경로는 공개하지 않는다. 공개 Git 자체 HEAD는 해당 Commit 및 최종 응답으로 확인한다.
