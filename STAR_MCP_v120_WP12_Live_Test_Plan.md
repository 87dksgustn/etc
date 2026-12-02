# STAR-MCP v1.2.0 — WP12 Snapshot 실제 STAR 검증 계획

- 작성일: 2026-12-02
- 상태: **L-0~L-9는 2026-12-02 사용자 승인으로 수행 완료.** 결과는 §5와 [WP12 실제 검증 보고서](./STAR_MCP_v120_WP12_Live_Validation_Report.md)에 보존한다. 당시 solver·all INCOMPLETE였고 L-9 운영 Heartbeat 조건은 미충족이다. D-WP12-01 수정 후 실제 STAR 재검증은 아직 수행하지 않았다.
- 대상 코드: 개발 복사본 `491a5d4`(V8 capability `snapshot_v1`). 개발 내용: [WP12 보고서](./STAR_MCP_v120_WP12_Snapshot_Report.md)
- 원칙
  - 읽기 전용이다. 승인 요청, Permit, 실행 Request, Operation을 만들지 않는다.
  - Macro 실행, Solver 실행, 설정 변경, Simulation 저장은 하지 않는다.
  - 운영 Runtime·Bridge V7·전역/사용자 MCP 설정은 변경하지 않는다. ~~시험은 기존 단계 A와 같은 격리 시험 Client userdir와 격리 시험 Bridge Root를 쓴다.~~ → (2026-12-02 개정) WP11 실행 증빙을 보호하기 위해 **WP12 전용 신규 격리 환경**을 쓴다(§1.1). WP11 시험 Root(`STAR_MCP_v120_bridge_v8_test`)는 읽기만 하며 재사용하지 않는다.
  - Computer Use를 쓰지 않는다. GUI 시작·종료는 사용자가 직접 한다.

## 1. 사전 조건

| 항목 | 조건 |
|---|---|
| 운영 기준선 | 운영 SHA-256 4종과 운영 기록 계수를 기록한다(시작 전·종료 후 비교) |
| 시험 Bridge | `491a5d4`의 `BridgeLiveProbeV8.java`를 시험 Bridge Root에 배치한다(소스 SHA를 기록하고 실제 JAR 컴파일 rc 0을 확인). 기존 B-4·B-5 증빙과 실행 기록은 수정하지 않는다 |
| 시험 MCP | 실행·stop 옵션 **없이** 시험 Root로 시작한다(Tool 32개). 운영 `starccm-local`과 별도 Server 이름 |
| 시험 모델 | 폐기 가능한 사본을 쓰고 저장하지 않는다. 단계 A와 같은 규모(Region 45, Boundary 321)를 권장한다 |
| 창 식별 | 운영과 시험 창의 제목이 같으므로 시험 STAR의 PID와 명령줄(시험 userdir)을 먼저 기록한다 |

### 1.1 WP12 전용 격리 환경 (2026-12-02 개정)

| 구분 | 시험값 |
|---|---|
| 개발 Runtime | `<DEV_RUNTIME>` |
| 시험 Bridge Root | `<WP12_TEST_ROOT>` (승인 기록·Permit·실행 Request·Operation 0으로 준비) |
| STAR Client userdir | `<WP12_CLIENT_USERDIR>` |
| 시험 Workspace | `<WP12_WORKSPACE>` (`.vscode/mcp.json`의 `starccm-wp12-dev`) |
| Bridge Macro | `runtime/BridgeLiveProbeV8.java` (WP12 수정 전 SHA-256 `8a2f07eb2e728347e8cd5dbb6a615abb985d51d7201b91a5343827b5df95457f`) |
| MCP 옵션 | `--allow-macro-execution`, `--allow-stop` 없음. WP3 Auto Classpath(`STAR_CLASSPATH_MODE=auto`). Tool 32개 |

- Bridge 초기화 Macro(Play Macro)는 사용자가 GUI에서 직접 재생한다. 이것은 MCP를 통한 동적 Macro 실행(승인·Permit·`execute_approved_macro`)과 다르며, WP12 시험에서 MCP 동적 Macro 실행은 하지 않는다.
- 원시 MCP 요청·응답은 로컬 제한 폴더의 MCP harness 기록으로 보존한다(Git 제외).

## 2. 시험 항목

| ID | 절차 | 합격 조건 |
|---|---|---|
| L-0 | `star_bridge_status`, `star_ping` | V8 online, `bridge_capabilities`에 `snapshot_v1`, Root digest 일치 |
| L-1 | `star_get_settings_snapshot` scope=all (요약 모드) | `completeness`, `usable_for_verification`, 상태 수, 객체 수, `comparison_digest`를 그대로 기록. INCOMPLETE이면 `incomplete_reason`을 기록하고 합격으로 바꾸지 않는다 |
| L-2 | scope 6종(regions, boundaries, physics, global_parameters, field_functions, solver)을 각각 조회 | 각 scope의 결과와 상태 분포 기록. 지원 범위 밖 항목은 UNSUPPORTED로 표시 |
| L-3 | scope=boundaries 페이지 모드, limit 200과 50 | 첫 `snapshot_id` 유지, `next_offset`으로 `has_more=false`까지 순회. 두 순회 결과 동일, 누락·중복 0, `SNAPSHOT_CHANGED` 없음. 페이지 수는 고정하지 않음 |
| L-4 | L-1을 변경 없이 한 번 더 조회 | `comparison_digest` 일치. 시각 메타데이터만 다름 |
| L-5 | 상태 분리 대조 | Boundary value 컬렉션 EMPTY/OK 분포를 B-5 참고값(0: 317, >0: 4)과 비교하되 참고로만 쓴다. METHOD_MISSING/CALL_FAILED 발생 시 해당 객체와 사유 기록 |
| L-6 | `star_inspect_boundary`로 표본 3개(EMPTY 1, OK 1, 가능하면 실패 1) | `value_collection_status`와 Snapshot 상태 일치 |
| L-7 | GUI 표본 대조(사용자) | Snapshot의 표본 5개 값·단위·Expression·Boundary Type을 GUI 트리와 비교. 정규화 없이 원문 그대로 일치 |
| L-8 | 기록 불변 | 시험 Root의 승인 기록·Permit·used_permits·operations·실행 Request 증가 0. 처리된 조회 Request만 증가 |
| L-9 | 종료 | 시험 MCP Stop, 시험 STAR를 저장 없이 종료(사용자). 시험 PID 부재와 Heartbeat mtime 정지를 2회 이상 확인. 운영 해시·계수 불변 |

## 3. 중단 조건

- Bridge 오류, 예상하지 못한 승인 폼 표시, 실행 관련 기록 증가, 운영 해시 변화.
- Snapshot 조회 중 모델 상태 변화가 관측되는 경우(예: 수정 표시).
- 판정 불명확(창 식별 불가 등). 이때는 추가 조작 없이 기록만 한다.

## 4. 판정과 보고

- L-0~L-9를 모두 충족하면 "WP12 실제 STAR 읽기 전용 검증 합격"으로 기록한다. INCOMPLETE 결과가 나오면 그 사유를 결함 또는 지원 범위로 분류하고, 성공으로 승격하지 않는다.
- 실제 모델명, 경로, 원시 응답은 로컬 제한 폴더에만 보존한다. 공개 Git에는 일반화한 결과만 올린다.
- 최초 권고는 WP9 착수 전 실제 Snapshot 분포 확인이었다. WP9 개발은 이후 별도 승인으로 완료했으나, 수정된 Solver Snapshot 및 WP9 실제 STAR end-to-end 검증은 여전히 미수행이다.

## 5. 수행 결과 (2026-12-02)

| ID | 결과 | 요약 |
|---|---|---|
| L-0 | PASS | V8 online, `snapshot_v1`, Root digest 일치, 새 Session, Tool 32개 |
| L-1 | INCOMPLETE 기록 | 3,356행, OK 1,756 / EMPTY 323 / UNSUPPORTED 9 / CALL_FAILED 1, `usable_for_verification=false`, 13.1 s |
| L-2 | 5 scope COMPLETE, solver INCOMPLETE | CALL_FAILED는 Solver Time Step 계산값 1건 |
| L-3 | PASS | boundaries limit 200(12페이지)·50(45페이지) 결과 동일. all 17페이지가 요약과 일치. 누락·중복·잘림 0 (MCP harness 경유) |
| L-4 | PASS | 재수집 `comparison_digest`·`snapshot_id`가 L-1과 동일 (매 요청 재수집, 캐시 없음) |
| L-5 | PASS | values EMPTY 317 / OK 4, conditions OK 315 / EMPTY 6. METHOD_MISSING·INCOMPLETE 0 |
| L-6 | PASS | EMPTY·OK 표본이 `star_inspect_boundary`와 일치. 실제 실패 표본 없음(Mock 근거 유지) |
| L-7 | PASS(범위 제한) | GUI 표본 6군 일치. Solver 계산값은 GUI 0.2 s, API CALL_FAILED |
| L-8 | PASS | 승인·Permit·실행 Request·Operation·Macro 증가 0. 처리 Request 132건 모두 조회 |
| L-9 | 부분 합격 | 시험 환경 종료 합격(시험 프로세스 8개 소멸, 시험 Heartbeat 정지 3회(81 s), 운영 해시·계수 불변). **운영 Heartbeat 유지 미충족**: 운영 V7 Heartbeat가 시험 전 14:55:05부터 STOPPED(24시간 한도, 시험 무관) |

- 계획과 다르게 수행한 점은 다음과 같다.
  - L-9의 "시험 MCP Stop"은 해당 없음이었다. 시험 MCP는 상주하지 않고 harness 호출마다 기동·종료했다.
  - L-7은 Physics Continuum, Boundary Type·Condition, Profile 방식, Global Parameter, UFF, Solver의 6군으로 대조했다.

## 6. D-WP12-01 수정 후 실제 재검증 계획

이번 개발에서는 Solver Time Step Quantity의 deprecated `getValue()` 호출을 허용 목록의 `getRawValue()`로 바꾸고, 조회 실패 때 예외 메시지 대신 bounded 진단 필드를 기록하도록 수정했다. 수정 Source SHA-256은 `e9e8264a372eee43b77728148926d78ec7e0b30d61d4f553f2cd784a8ac8c3a2`다. 실제 STAR 동작은 아직 확인되지 않았으므로 기존 §5의 INCOMPLETE 결과를 그대로 유지한다.

재검증은 별도 사용자 조작과 승인 후, 기존 WP12 전용 격리 환경에서만 수행한다.

1. 수정된 `BridgeLiveProbeV8.java`를 시험 Client에서 직접 재생하고 V8 capability `snapshot_v1` 및 신규 Session을 확인한다.
2. `scope=solver`와 `scope=all`을 각각 새로 수집한다. 각 Snapshot의 `completeness`, `usable_for_verification`, `incomplete_reason`, diagnostic `phase/getter/exception_class/root_cause_class`, `comparison_digest`를 기록한다.
3. 실패가 사라지면 실제 반환된 원문 값·단위를 GUI와 대조한다. 실패가 지속되면 진단 클래스만으로 원인을 조사하며 예외 메시지, 모델명, Expression 또는 파일 경로는 공개 기록에 넣지 않는다.
4. 기존 PASS/INCOMPLETE를 덮어쓰지 않는다. 재검증 결과는 별도 후속 기록으로 추가하며, INCOMPLETE이면 WP9에서 해당 scope를 계속 제외한다.
5. 조회 전후 실행 관련 기록 증가 0과 운영 해시 불변을 확인한다. 동적 Macro 실행, Solver 실행, 설정 변경, Simulation 저장은 하지 않는다.

이 재검증은 WP9 코드의 실제 STAR 적용 검증과 구분한다. WP9의 개발·Mock 시험 통과는 실제 STAR의 승인·실행 경로가 검증됐다는 뜻이 아니다.
