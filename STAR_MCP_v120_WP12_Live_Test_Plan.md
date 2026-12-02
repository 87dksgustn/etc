# STAR-MCP v1.2.0 — WP12 Snapshot 실제 STAR 검증 계획

- 작성일: 2026-12-02
- 상태: **계획만 작성. 미수행.** 수행하려면 사용자의 별도 승인이 필요하다.
- 대상 코드: 개발 복사본 `491a5d4`(V8 capability `snapshot_v1`). 개발 내용: [WP12 보고서](./STAR_MCP_v120_WP12_Snapshot_Report.md)
- 원칙
  - 읽기 전용이다. 승인 요청, Permit, 실행 Request, Operation을 만들지 않는다.
  - Macro 실행, Solver 실행, 설정 변경, Simulation 저장은 하지 않는다.
  - 운영 Runtime·Bridge V7·전역/사용자 MCP 설정은 변경하지 않는다. 시험은 기존 단계 A와 같은 격리 시험 Client userdir와 격리 시험 Bridge Root를 쓴다.
  - Computer Use를 쓰지 않는다. GUI 시작·종료는 사용자가 직접 한다.

## 1. 사전 조건

| 항목 | 조건 |
|---|---|
| 운영 기준선 | 운영 SHA-256 4종과 운영 기록 계수를 기록한다(시작 전·종료 후 비교) |
| 시험 Bridge | `491a5d4`의 `BridgeLiveProbeV8.java`를 시험 Bridge Root에 배치한다(소스 SHA를 기록하고 실제 JAR 컴파일 rc 0을 확인). 기존 B-4·B-5 증빙과 실행 기록은 수정하지 않는다 |
| 시험 MCP | 실행·stop 옵션 **없이** 시험 Root로 시작한다(Tool 32개). 운영 `starccm-local`과 별도 Server 이름 |
| 시험 모델 | 폐기 가능한 사본을 쓰고 저장하지 않는다. 단계 A와 같은 규모(Region 45, Boundary 321)를 권장한다 |
| 창 식별 | 운영과 시험 창의 제목이 같으므로 시험 STAR의 PID와 명령줄(시험 userdir)을 먼저 기록한다 |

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
- 이 검증은 WP9 착수 전에 수행하는 것을 권장한다(WP9는 실제 Snapshot의 완전성 분포에 의존한다).
