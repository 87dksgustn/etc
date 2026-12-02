# STAR-MCP v1.2.0 — WP9 Snapshot 기반 변경 검증 개발 보고서

- 작성일: 2026-12-02
- 상태: **개발 및 Mock 회귀 완료; 실제 STAR에서의 WP9 실행은 미검증**
- WP9 개발 Commit: `335e48e`; D-WP12-01 코드 Commit: `c0095bd`
- 선행 자료: [WP12 Snapshot 계약](./STAR_MCP_v120_WP12_Snapshot_Report.md), [WP12 실제 검증 보고서](./STAR_MCP_v120_WP12_Live_Validation_Report.md)
- 관련 수정: [D-WP12-01 보고서](./STAR_MCP_v120_D_WP12_01_Fix_Report.md)

## 1. 범위와 Tool 계약

WP9는 이미 준비된 Universal Workflow step에 대한 변경 전 상태를 수집하고, 완료된 change/readback Request 증빙과 사후 Snapshot을 검증한다. 설정 변경 Macro 생성·승인·제출·실행·재시도·rollback은 WP9 Tool이 수행하지 않는다.

| Tool | 필수 Schema | 효과 |
|---|---|---|
| `star_prepare_change_verification` | `workflow_id`, `step_id`, `scopes`, `declared_changes`; 선택 `watched_properties`, `allowed_object_changes` | checksum 검증되는 plan/baseline 증빙 저장. 모델, Approval, Permit, Request, Operation은 만들지 않음 |
| `star_evaluate_change_verification` | `plan_id`, `change_request_id`, `readback_request_id` | 완료된 Request와 실행 증빙을 검사하고 사후 Snapshot을 수집해 평가 기록 저장. Macro 실행이나 WP6 `verification_state` 변경 없음 |

Tool 두 개를 추가했다. 총 Tool 수는 기본 **34**, `--allow-macro-execution` 사용 시 **35**, 실행+stop 시 **36**이다. 기존 승인 Tool은 변경하지 않았고, Macro마다 기존 Copilot 인간 승인이 여전히 필요하다. 승인/실행 기능을 포함한 운영 설정은 변경하지 않았다.

## 2. Scope와 비교 계약

- 허용 scope는 `regions`, `boundaries`, `physics`, `global_parameters`, `field_functions`다. `solver` 및 `all`은 WP12 실제 결과가 INCOMPLETE였고, D-WP12-01 수정 후 실제 재검증도 없으므로 입력으로 받지 않는다.
- plan은 Workflow step, Macro ID/Source SHA, Bridge 버전·Session, Simulation, Root digest와 결합한다. WP12 `snapshot_v1` capability가 없거나 Session binding이 변하면 fail-closed한다.
- 선언된 before/after는 값 종류, 단위, 원문 값의 exact string을 사용한다. 숫자 정밀도, 단위, Expression은 정규화하지 않는다.
- 요청한 속성은 각 Snapshot에서 정확한 `object_path`와 `status=OK`로 확인되어야 한다. INCOMPLETE scope, UNSUPPORTED/누락/NULL 속성, 중복 경로는 검증 성공이 될 수 없다.
- 객체의 추가·삭제는 허용된 경로와 kind를 plan에 명시해야 한다. 구조 변경만으로 속성값이 검증되는 것은 아니며 Universal Workflow의 readback assertions도 일치해야 한다.
- OID는 Snapshot 내 순번이므로 객체 동일성 키가 아니다. 이름 변경은 삭제+추가로 나타내며, 동일 객체라고 추론하지 않는다.
- 직접 설정/Definition/참조 변경과 계산값 변화를 구분한다. 값만 달라졌을 때 참조 근거가 있으면 `DERIVED_VALUE_CHANGE_CANDIDATE`로 분류하고 인과관계를 주장하지 않는다. 근거가 없으면 원인 미확인 변화로 보고한다.
- `DECLARED_CHANGES_VERIFIED_WITHIN_SUPPORTED_SCOPE`는 요청한 COMPLETE scope와 지원되는 `status=OK` 속성 안에서만의 판정이다. 모델 전체 무변경 또는 모든 속성 검증이 아니다.

WP12 Snapshot의 `usable_for_verification=true`만으로 특정 요청 속성이 비교 가능하다고 가정하지 않는다. WP9는 요청별 상태·값 종류·단위·원문 값 및 ambiguity를 추가 확인한다.

## 3. Freshness와 제출 전 gate

- Baseline Snapshot 및 plan은 SHA-256 envelope와 실제 저장 파일 hash를 이용해 무결성을 확인한다. 이는 로컬 증빙의 변조 탐지이지 서명·사용자 인증을 뜻하지 않는다.
- `star_review_and_submit_macro`의 승인 경로는 plan이 있을 때 승인 전, 승인 후, 그리고 Queue Lock 안에서 Request 공개 직전에 해당 scope를 다시 수집한다. Baseline digest, target precondition, Bridge Session/Simulation/Root가 달라지거나 Snapshot이 불완전하면 제출을 막는다.
- 최종 precondition 실패 시, 아직 소비되지 않았고 동일 Macro SHA·Session·Simulation에 정확히 결합된 Permit만 대상으로 한다. Used Permit, Operation 또는 Request 증거가 있으면 revoke를 거부한다. 안전한 revoke가 가능하면 Permit 파일을 `revoked_permits`로 이동하고 이유·시각·SHA binding을 별도 기록한다. 실패는 성공처럼 숨기지 않고 제출을 거부한다.
- 실제 승인 후 Queue Lock 아래의 마지막 Snapshot 조회와 Java 실행 사이에 외부 GUI 변경이 경합할 수 있다. STAR GUI 상태에 대한 원자적 lock을 입증하지 않았고, atomic snapshot을 주장하지 않는다.
- 평가는 Request/Lifecycle의 증거를 확인하지만 WP6 lifecycle `verification_state`를 변경하지 않는다. 실패·불확실 증거는 재실행이나 rollback의 근거가 아니다.

## 4. 검증

| 구분 | 결과 |
|---|---|
| WP9 focused test | `tests/test_wp9_change_verification.py`: **13/13 OK**, 종료 코드 0 |
| Coverage focus | exact value/unit, direct vs derived candidate, structural add/remove, rename, incomplete/unsupported/ambiguous evidence, request ordering, file integrity, stale precondition gate 및 Permit revoke |
| 전체 Runtime regression | `tests/run_tests.ps1`: WP12·WP9 변경을 포함해 **347/347 OK**, 250.631초, 종료 코드 0 |
| Mock/API-JAR 구분 | WP9 정책·evidence logic은 Mock Snapshot/요청 기록으로 시험. Bridge API 호환은 실제 STAR 설치 JAR 외부 컴파일로 확인했으나 WP9 live STAR 실행은 하지 않음 |

기존 314개 회귀 시험은 삭제하지 않았다. WP12 신규 회귀, WP9 13개를 포함한 현재 전체 suite가 통과했다.

## 5. 제한 및 미검증

- 이번 작업에서 실제 STAR GUI, 실제 Copilot 승인 UI, 실제 설정 변경 Macro, Solver, 모델 저장을 사용하지 않았다. WP9의 end-to-end live 동작은 미검증이다.
- 변경 선언과 검증 범위는 명시된 WP12 지원 속성에 한정된다. Physics Model 내부 속성, Solver 계산값(수정 후 live 미재검증), Vector/Table Profile, UFF Dimension 등 지원되지 않는 항목의 변경 검증은 불가하다.
- 유효한 scope 안에서도 Snapshot은 원자적이지 않다. 같은 Bridge Session·Simulation은 외부 GUI 변경이 없었다는 증거가 아니다.
- Macro Source 정적 setter scan은 선언과 실행효과의 완전한 동등성을 증명하지 않는다. 사람의 기존 승인·검토를 대체하지 않는다.
- 객체 이름 변경, 중복 경로, 지원 밖 변경은 자동으로 동일 객체/안전 변경으로 추론하지 않는다.
- 실제 STAR 적용 및 실제 Copilot 경유 승인 전에는 운영 적용 또는 실제 해석 변경의 검증 근거로 사용할 수 없다.

## 6. 파일 범위

- `runtime/star_change_verification.py`: WP9 plan, 저장 Snapshot 증빙, 비교·평가 및 사전조건 gate.
- `runtime/star_mcp_server.py`: 두 Tool Schema/dispatch와 기존 승인 경로 gate 연결.
- `runtime/macro_async.py`: 최종 gate 실패 시 정확히 결합된 미소비 Permit의 보수적 revoke 및 별도 기록.
- `runtime/star_settings_snapshot.py`, `runtime/BridgeLiveProbeV8.java`: D-WP12-01의 `getRawValue()`·bounded diagnostic 처리.
- `tests/test_wp9_change_verification.py`, `tests/test_wp12_snapshot.py`, `tests/test_wp06_lifecycle.py`, `tests/test_wp07_output.py` 및 WP12 Java stub fixture.

SDK PoC, Bridge V7, 운영 MCP 설정, 운영 Runtime, STAR 모델 및 Simulation 파일은 변경하지 않았다. Git Remote가 설정되지 않아 이 보고서 작성 시점에 push는 수행하지 않았다.
