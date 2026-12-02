# STAR-MCP v1.2.0 — WP12 실제 STAR Snapshot 읽기 전용 검증 보고서

- 시험일: 2026-12-02 (15:02 시험 STAR 시작 ~ 15:26 사용자 종료)
- 대상 코드: 개발 복사본 `491a5d4`(V8 capability `snapshot_v1`), 문서 기준 `16d53d0`. **이번 시험 중 코드 변경 없음.**
- 시험 Bridge Macro SHA-256: `8a2f07eb2e728347e8cd5dbb6a615abb985d51d7201b91a5343827b5df95457f` (시험 종료 후 재확인 일치)
- 계획: [WP12 실제 검증 계획](./STAR_MCP_v120_WP12_Live_Test_Plan.md). 개발 내용: [WP12 Snapshot 보고서](./STAR_MCP_v120_WP12_Snapshot_Report.md)
- 최종 판정: **WP12 실제 STAR 읽기 전용 검증 — 조건부 합격.**
  - 수집, Pagination, 상태 분리(D-V8-04), GUI 대조, 읽기 전용 조건, 시험 환경 종료는 합격했다.
  - **L-9의 "운영 STAR 및 운영 Heartbeat 유지" 조건은 미충족이다.** 운영 STAR 프로세스는 유지됐지만, 운영 V7 Heartbeat는 시험 시작 전인 14:55:05부터 STOPPED(24시간 한도)이며 16:12 재확인에서도 갱신되지 않았다(§9.3). WP12 시험이 원인은 아니지만, 이 조건을 충족으로 표시하지 않는다.
  - 단 `scope=all`과 `scope=solver`는 실제로 **INCOMPLETE**이다. 원인은 Solver Time Step 계산값의 `getValue()` 호출 1건이 CALL_FAILED인 것이다.
  - INCOMPLETE를 성공으로 승격하지 않았다.
  - 실패 원인의 예외 정보는 현재 구현이 기록하지 않아 미확정이다(§6).
- 후속 상태(2026-12-02): D-WP12-01은 개발 코드에서 수정했고 전체 회귀 및 실제 STAR API JAR 외부 컴파일을 통과했다. **수정 후 실제 STAR 재검증은 하지 않았으므로 아래 L-1/L-2 결과는 과거 관측 그대로 유지한다.** WP9 개발은 별도 보고서에 있으며 live STAR 검증을 뜻하지 않는다.

## 1. 시험 방식과 구분

| 구분 | 내용 |
|---|---|
| 조회 경로 | 모든 Tool 호출은 **MCP harness**(개발 Runtime `star_mcp_server.py`를 stdio로 기동하는 로컬 스크립트)를 거쳤다. 원시 요청·응답 JSON은 로컬 제한 폴더에 보존했다(Git 제외). **실제 Copilot 경유 조회는 이번에 수행하지 않았다** |
| Bridge 초기화 | 사용자가 시험 STAR GUI에서 V8 Macro를 직접 재생(Play Macro)했다. 이는 MCP 동적 Macro 실행(승인·Permit·`execute_approved_macro`)과 다르다. **MCP 동적 Macro 실행은 0건** |
| 시험 모델 | 폐기 가능한 Simulation 사본(운영 사본과 다른 파일명). 저장하지 않았다. 공개 문서에서는 모델·Region·Boundary·Parameter 명칭을 일반화했다 |
| 격리 | 신규 시험 Root, 신규 Client userdir, 신규 Workspace(`starccm-wp12-dev`). WP11 시험 Root는 읽기만 했다 |
| 금지 사항 준수 | `--allow-macro-execution`, `--allow-stop` 미사용. Computer Use, 강제 종료, Bridge stop, Solver 실행, 설정 변경, 저장 모두 0건 |

## 2. 시험 전 상태 (작업 1·2)

| 항목 | 결과 |
|---|---|
| 개발 Runtime | `master` `16d53d0`, 작업 트리 clean |
| SDK PoC | `wp14-sdk-poc` `745839d`, clean, 미병합 |
| 공개 Repository | Remote `StarMCP` HEAD `e551ec1` (직전 WP12 개발 보고서 반영) |
| 운영 SHA-256 4종 | 운영 Server `54A62AD0F93A6721…`, Bridge V7 `DF6F042DC06BDD8C…`, 전역 MCP 설정 `53CA84EDB434D24A…`, 사용자 MCP 설정 `EF65639DEF9FE949…` (시작·종료 동일) |
| 운영 Root 계수 | permits 0, used_permits 18, requests 0, processed 97, operations 18, macros 24 (시작·종료 동일) |
| WP11 시험 Root | 파일 107개 manifest(SHA-256) 시작·종료 **완전 동일**. approval_records 6, permits 0, used_permits 2, processed 26, operations 2, macros 5, execution_evidence 2 |
| 시험 Root 초기값 | 신규 빈 디렉터리. 승인 기록·Permit·실행 Request·Operation 0 |
| 오프라인 Tool 목록 | 32개, 승인·stop·submit Tool 미노출 |

## 3. 시험 결과 요약

| ID | 결과 | 핵심 근거 |
|---|---|---|
| L-0 | **PASS** | `bridge_version=8`, online, `bridge_capabilities=snapshot_v1`, Root digest(`070f4b83…`)가 Python 계산값과 일치, 새 Session(`started_ms` 1796191407089), Tool 32개, 승인·stop Tool 없음. ping 0.619 s, status 0.021 s |
| L-1 | **INCOMPLETE 그대로 기록** | §4.1. CALL_FAILED 1건 → `usable_for_verification=false` |
| L-2 | 5개 scope COMPLETE, solver INCOMPLETE | §4.2 |
| L-3 | **PASS** | boundaries limit 200/50 결과 동일, all 전체 페이지가 요약과 일치. 누락·중복·잘림 0 (§4.3) |
| L-4 | **PASS** | 재수집 결과의 `comparison_digest`와 `snapshot_id`가 L-1과 동일 (§4.4) |
| L-5 | **PASS** | EMPTY와 OK 분리, METHOD_MISSING·INCOMPLETE 0, CALL_FAILED 1(Solver, Boundary 아님) (§5) |
| L-6 | **PASS (실패 표본은 해당 없음)** | `star_inspect_boundary`와 Snapshot의 컬렉션 상태·개수 일치 (§5.2) |
| L-7 | **PASS (일부 항목 지원 범위 밖)** | GUI 표본 6군 대조 일치. Solver 계산값은 GUI 0.2 s 표시, API CALL_FAILED (§7) |
| L-8 | **PASS** | 실행 관련 기록 증가 0. 처리된 Request 132건이 모두 조회 action (§8) |
| L-9 | **부분 합격 (운영 Heartbeat 조건 미충족)** | 시험 환경 종료 합격: 시험 프로세스 8개 소멸, 시험 Heartbeat 정지 3회 확인, 운영 해시·계수 불변. 운영 STAR 프로세스는 유지됐으나 **운영 V7 Heartbeat는 시험 전부터 STOPPED**로 "운영 Heartbeat 유지" 미충족 (§9.3) |

## 4. Snapshot 수집 결과

### 4.1 L-1 scope=all 요약 (응답시간 13.101 s, 응답 1,364자)

| 항목 | 값 |
|---|---|
| completeness / completeness_scope | **INCOMPLETE** / `DECLARED_SCOPE_ONLY` |
| usable_for_verification | **false** |
| incomplete_reasons | `STATUS_CALL_FAILED` |
| truncated | false |
| 페이지 / source 행 / record 행 | 17 / 3,356 / 3,320 |
| 상태별 개수 | OK 1,756, EMPTY 323, UNSUPPORTED 9, CALL_FAILED 1, METHOD_MISSING 0, INCOMPLETE 0 |
| comparison_digest | `ec2ae31def16be2ad8585c3b18e41a9800bd4e06f38d728c5d3102fa99b2b110` |
| snapshot_id | `72b2ffd8f188228a677a169f4953889d13afe96214bd608bb01369127cd0a341` |

종류별 객체 수는 모두 expected와 reported가 같다.

| 종류 | 객체 수 |
|---|---|
| region | 45 |
| boundary | 321 |
| condition | 402 |
| value | 11 |
| continuum | 28 |
| model | 235 |
| global_parameter | 52 |
| user_field_function | 124 |
| solver | 7 |
| stopping_criterion | 6 |

모든 객체(1,231개)의 identity는 UNIQUE였다. 중복 경로는 0건이다.

### 4.2 L-2 개별 scope

| scope | 완전성 | 페이지/source/record 행 | 객체 | 상태 분포 | 응답시간 |
|---|---|---|---|---|---|
| regions | COMPLETE | 1 / 194 / 181 | region 45 | OK 136 | 0.485 s |
| boundaries | COMPLETE | 12 / 2,246 / 2,225 | region 45, boundary 321, condition 402, value 11 | OK 1,120, EMPTY 323, UNSUPPORTED 3 | 8.975 s |
| physics | COMPLETE | 2 / 335 / 320 | continuum 28, model 235 | OK 57 | 1.539 s |
| global_parameters | COMPLETE | 1 / 170 / 157 | 52 | OK 105 | 0.781 s |
| field_functions | COMPLETE | 3 / 510 / 497 | 124 | OK 373 | 2.144 s |
| solver | **INCOMPLETE** | 1 / 50 / 31 | solver 7, stopping_criterion 6 | OK 11, UNSUPPORTED 6, CALL_FAILED 1 | 0.774 s |

- **scope=all과의 대조.** Region 객체와 그 속성(`region_type`, `physics_continuum`)과 `regions` 컬렉션은 regions scope와 boundaries scope 양쪽에 포함된다(boundaries는 Region 경로가 부모로 필요하기 때문).
  - 6개 scope의 OK 합계 1,802는 all의 1,756보다 46 크다.
  - 46은 regions scope의 컬렉션 상태 행 수(Region 목록 1 + Region별 Boundary 컬렉션 45)와 같다. all에서는 이 행들을 한 번만 센다.
  - EMPTY·UNSUPPORTED·CALL_FAILED 합계는 all과 같다.
  - 따라서 scope별 결과를 단순 합산해 전체 모델 수치로 쓰면 안 된다.
- digest는 scope마다 다르다(scope가 digest 입력에 포함됨). 다른 scope끼리 digest를 비교하면 안 된다.

### 4.3 L-3 전체 Pagination (harness 경유)

| 조회 | 페이지 | 행 | 시간 | 최대 응답 크기 | 결과 |
|---|---|---|---|---|---|
| boundaries limit 200 | 12 | 2,246 | 8.758 s | 21,117자 | `snapshot_id` `beb57252…` 유지, `has_more=false`까지 |
| boundaries limit 50 | 45 | 2,246 | 33.741 s | 6,494자 | 같은 `snapshot_id`, 행 단위로 limit 200과 동일 |
| all limit 200 | 17 | 3,356 | 12.739 s | 30,118자 | `snapshot_id`·digest·상태 수가 L-1 요약과 동일 |

- harness가 다음을 단언했다.
  - 각 페이지의 offset이 이전 `next_offset`과 연속이다.
  - 전체 행 수가 `source_row_count`와 같다.
  - 행 중복이 없다.
  - `SNAPSHOT_CHANGED`와 잘림 표식이 없다.
- 응답 예산 초과로 인한 축약은 없었다. Python 판독기(`star_settings_snapshot.validate`)로 다시 검증한 digest도 Bridge 값과 같았다.
- 원시 페이지 JSON은 로컬 제한 폴더에만 있다.

### 4.4 L-4 동일 상태 재조회

| 항목 | L-1 | L-4 |
|---|---|---|
| bridge_session `started_ms` | 1796191407089 | 1796191407089 (동일 Session) |
| Simulation | 시험 사본 | 동일 |
| comparison_digest | `ec2ae31d…` | `ec2ae31d…` **일치** |
| snapshot_id | `72b2ffd8…` | `72b2ffd8…` **일치** |
| source 행 / 상태 분포 | 3,356 / 동일 | 3,356 / 동일 |
| 응답시간 | 13.101 s | 12.638 s |

- **재수집인지 캐시인지 여부.** 현재 Bridge는 Snapshot을 저장하지 않는다(코드 확인: `paginateInspection`). 요약 호출이든 페이지 호출이든 **매 요청마다 모델 전체 범위를 새로 수집**한다. 그 결과 스트림의 SHA-256을 `snapshot_id`로 계산한다.
  - 따라서 L-4는 캐시 재사용이 아니라 실제 현재 모델을 다시 조회한 것이다.
  - `snapshot_id`가 같다는 것은 Session과 내용이 같다는 뜻이다. 보관된 객체를 가리키는 핸들이라는 뜻이 아니다.
- **변동 메타데이터.** `generated_ms`와 `iteration_at_read`는 digest 계산 뒤에 붙는 메타데이터라 두 digest 모두에 영향을 주지 않는다. 예: 연속한 두 페이지의 `generated_ms`가 1796191497286과 1796191498022로 달랐다.
  - `comparison_digest`는 Session 정보를 제외한 본문만 해시한다.
  - `snapshot_id`는 Session을 포함하므로 STAR를 재시작하면 달라진다.
- **두 개념의 차이.**
  - "새 Snapshot 수집"은 새 요청이 모델을 다시 읽는 것이다.
  - "Pagination 중 같은 `snapshot_id` 유지"는 각 페이지 요청이 다시 수집한 전체 내용이 첫 페이지 시점과 같았다는 확인이다.
  - 이것은 원자적 스냅샷이 아니다. 페이지 사이에 변경되었다가 되돌아간 경우는 감지할 수 없다.
- 이번에는 모델을 바꿔 `SNAPSHOT_CHANGED`를 유도하는 시험을 하지 않았다(Mock 시험으로만 검증).

## 5. D-V8-04 실제 상태 분리 (L-5·L-6)

### 5.1 Boundary 컬렉션 상태 분포 (scope=all 전체 페이지 기준)

| 컬렉션 | OK | EMPTY | 기타 | 비고 |
|---|---|---|---|---|
| values | 4 (총 11개 Profile) | 317 | 0 | B-5 참고값(0: 317, >0: 4)과 같은 분포. 동일 모델 사본이지만 일치는 참고로만 쓴다 |
| conditions | 315 | 6 | 0 | EMPTY 6은 모두 InterfaceBoundary |
| Region별 boundaries | 45 | 0 | 0 | |
| regions | 1 | 0 | 0 | |

- METHOD_MISSING 0, INCOMPLETE 0. **CALL_FAILED 1건은 Boundary가 아니라 Solver**이다(§6).
- UNSUPPORTED 9건은 다음과 같다.
  - condition 1: BackflowSpecification. selected option을 읽는 명시 경로가 없다.
  - value 2: BlendedWallFunction 계열 Profile이 아닌 조건 객체.
  - stopping criterion 6: MonitorIteration 2, InnerIteration, PhysicalTime, Step, AbortFile. 기준값 조회가 1차 범위 밖이다.
- **해석 제한.** values EMPTY는 "Value 관리자를 읽었고 객체가 0개"라는 뜻이다. 그 Boundary의 모든 상세 속성을 읽었다는 뜻이 아니다. 응답 note에도 같은 문구가 있다.

### 5.2 L-6 기존 Tool과 대조

| 표본 | Snapshot | `star_inspect_boundary` | 일치 |
|---|---|---|---|
| EMPTY 표본(접촉 Interface Boundary) | conditions OK 1, values **EMPTY 0** | `condition_collection_status OK 1`, `value_collection_status EMPTY 0`, partial false (0.487 s) | 일치 |
| OK 표본(냉각수 입구 Boundary) | conditions OK 5, values **OK 5** | `condition_collection_status OK 5`, `value_collection_status OK 5`, Profile 5개 이름·클래스 동일, partial false (0.776 s) | 일치 |
| 실패 표본 | 실제 모델에 Boundary 컬렉션 실패 없음 | — | **해당 없음**. METHOD_MISSING/CALL_FAILED 분리는 Mock 시험 근거로만 유지 |

- 기존 Tool은 Profile 방식을 사람이 읽는 표시명(`getMethod=Constant`, `getMethod=Field Function`)으로 보여 준다. Snapshot은 실제 클래스명(`ConstantScalarProfileMethod`, `FunctionScalarProfileMethod`)과 `value_mode`(CONSTANT/FIELD_FUNCTION)로 기록한다. 두 결과는 서로 대응한다.

## 6. 발견 사항: Solver Time Step 계산값 CALL_FAILED

| 항목 | 내용 |
|---|---|
| 위치 | Implicit Unsteady Solver의 `time_step_value` |
| 같은 객체의 다른 속성 | `time_step_definition` = `${UFF-2}` 형태 Field Function 참조 (OK), units `s` (OK), `time_discretization` FIRST_ORDER (OK), `frozen` (OK) |
| GUI | Time-Step Definition은 같은 참조식이다. 정보 버튼으로 본 값은 **0.2 s**이다(§7) |
| 원인 | **미확정.** 같은 Quantity 조회 경로(`snapQuantity`)로 Global Parameter의 식 기반 값(예: `2+${GP-1}*1000` → 2.01)은 정상적으로 읽힌다. 따라서 "식으로 정의되었다"는 것만으로는 설명되지 않는다. 현재 `probe()`는 예외를 잡되 예외 클래스·메시지를 기록하지 않아 근거가 없다. 해당 Field Function이 Report 값(최대 온도 등)에 의존하므로 해석 전 상태에서 평가가 거부되었을 가능성이 있다. 이것은 **가설**이다 |
| 분류 | 모델 결함이 아니다. **조회 구현의 진단 한계**와 **계산값 조회 불가 항목**이다. Snapshot이 이를 INCOMPLETE로 보고한 것은 계약대로 동작한 것이다 |
| 최소 수정 범위 (승인 필요, 미구현) | ① `probe()`의 CALL_FAILED 레코드에 예외 클래스와 root cause 클래스(메시지는 길이 제한)를 진단 필드로 추가한다. digest에는 포함하지 않는 방안을 검토한다. ② 식·Field Function 참조로 정의된 Quantity의 계산값을 "파생값"으로 분류할지 검토한다. 예: 정의 OK이고 값 조회 실패 시 별도 상태로 두되 완전성은 계속 INCOMPLETE로 유지. 비교 대상은 `time_step_definition`이다. ③ Mock 시험 추가와 기존 333개를 포함한 전체 회귀 |

## 7. L-7 GUI 표본 대조 (사용자 직접 확인, 변경 없음)

| 표본 | Snapshot(API 원문) | GUI 확인 | 판정 |
|---|---|---|---|
| S1 Region B(유체) | `region_type` FluidRegion, `physics_continuum` = 냉각수 Continuum | Fluid Region, 같은 Continuum | 일치 |
| S2 냉각수 입구 Boundary Type·Condition | `boundary_type` MassFlowBoundary. Mass Flow Option=MASS_FLOW, Flow Direction=BOUNDARY_NORMAL, Reference Frame=LAB_FRAME, Turbulence=INTENSITY_VISCOSITY_RATIO, Flow Boundary Diffusion=ON | Mass Flow Inlet, 각 옵션 동일 | 일치 (enum 원문과 GUI 표시명은 표기만 다름) |
| S3 입구 Physics Values | Mass Flow Rate·Total Temperature: `FunctionScalarProfileMethod`, FIELD_FUNCTION, 참조 UFF 이름 기록. Turbulence Intensity `0.01`, Turbulent Viscosity Ratio `10.0`, Supersonic Static Pressure `0.0`: `ConstantScalarProfileMethod`. 출구 Pressure `0.0` Pa | Field Function 방식과 참조 이름, Constant 값 동일 | 일치 |
| S4 Global Parameter | GP-1: definition `0.01`, value `0.01` mm. GP-2: definition `2+${GP-1}*1000`, value `2.01`, units `''`. GP-3: `997.561`, units `''` | GP-1 0.01 mm, GP-2 Definition·값, GP-3 값 일치 | 일치. GP-2·GP-3의 GUI Dimension은 별도로 확인하지 않음 |
| S5 User Field Function | UFF-1: `${GP-4}*${GP-3}/1000/60` 형태, SCALAR. UFF-2: 조건식(Report 참조) 원문 그대로 | Definition 원문, Type Scalar 일치. GUI Dimension은 둘 다 dimensionless | 일치. **UFF Dimension은 Snapshot이 읽지 않음(지원 범위 밖)** |
| S6 Solver Time Step | definition `${UFF-2}`, units `s`, FIRST_ORDER. value **CALL_FAILED** | Definition 동일, 1st-order, 정보 버튼의 Time-Step = **0.2 s** | Definition·단위·방식은 일치. 계산값은 API로 조회하지 못함(§6) |
| S7 수정 표시 | — | 시험 중 수정 표시 없음. 종료 시 저장 확인 창 없음 | 부작용 관측 없음 |

- `getMethod()`의 실제 반환 클래스는 `ConstantScalarProfileMethod`(6개)와 `FunctionScalarProfileMethod`(3개)이다. Constant와 Field Function 방식이 클래스 수준에서 정확히 구분된다.
- **Definition과 계산값의 차이.** Constant Profile은 definition과 value가 같은 문자열이다(예: `0.01`/`0.01`). 식 기반 Global Parameter는 definition(식 원문)과 value(계산값)가 다르다.
- **Expression과 단위 보존.** `${…}` 참조, 삼항 조건식, 단위 `mm`·`Pa`·`s`가 API 원문 그대로 보존되었다. GUI 표시 자릿수와 다른 값은 없었다.
- **Vector 값.** 이 모델의 Value Profile 11개는 모두 Scalar이다. Vector Profile 조회는 **해당 없음(미검증)**이며 1차 지원 범위에도 없다.

## 8. L-8 읽기 전용 검증

| 기록 | 시작 | 종료 | 증가량 |
|---|---|---|---|
| Approval record | 없음 | 디렉터리 미생성 | 0 |
| Permit | 없음 | 미생성 | 0 |
| Used Permit | 없음 | 미생성 | 0 |
| Macro 실행 Request(`execute_approved_macro`) | 0 | 0 | 0 |
| Operation | 없음 | 미생성 | 0 |
| Macro Source | 없음 | 미생성 | 0 |
| 미처리 requests | 0 | 0 | 0 |
| 처리된 조회 Request(processed) | 0 | 132 | +132 (모두 조회) |

- 처리된 132건의 action 분포는 snapshot 128, inspect_boundary 2, inspect_solver 1, ping 1이다.
  - snapshot 128 = L-1 17 + L-2 20 + L-3 74 + L-4 17 페이지와 정확히 일치한다.
  - 실행 action은 없다. `star_bridge_status`는 파일 조회만 하므로 Request를 만들지 않는다.
- `readOnlyHint` 표기만으로 판정하지 않았다. 실제 Root 기록과 Request action을 근거로 했다.
- 운영 Root 계수와 WP11 시험 Root manifest는 변하지 않았다.
- GUI 수정 표시가 없었고 종료 시 저장 확인 창도 표시되지 않았다. 다만 GUI 관측만으로 모든 부작용 부재가 증명되는 것은 아니다. 이번 근거는 ① 실행 기록 0, ② 조회 action만 존재, ③ 명시적 getter만 사용하는 코드(부작용 Getter 2종 미사용, WP12 Mock 시험), ④ GUI 관측을 합한 것이다.

## 9. L-9 시험 종료

### 9.1 종료 전 시험 프로세스 체인 (명령줄의 시험 userdir과 Simulation 경로로 식별)

| PID | Parent | 이름 | 시작 시각 |
|---|---|---|---|
| 11520 | 25936 | cmd.exe (`starccm+.bat -noini -nbuserdir <시험 userdir>`) | 15:02:23 |
| 5216 | 11520 | starccm+.exe (시험 GUI) | 15:02:23 |
| 29484 | 5216 | cmd.exe (`ccmpython3.bat -m starccm`) | 15:02:23 |
| 25704 | 29484 | python.exe | 15:02:24 |
| 29312 | 25704 | cmd.exe (`starserver.bat`, 시험 사본 경로) | 15:02:56 |
| 17600 | 29312 | python.exe | 15:02:56 |
| 22776 | 17600 | star-ccm+.exe (시험 Server, encoded-session = 시험 사본) | 15:02:58 |
| 22020 | 29312 | conhost.exe | — |

- 운영 프로세스는 다음과 같다. 실행 파일명과 encoded-session 경로로 시험과 구분했다.
  - starccmw.exe 12932 (2026-11-25 시작)
  - Server star-ccm+.exe 14204 (운영 사본)
- 시험 MCP Server는 상주하지 않았다. harness가 호출마다 기동하고 종료했다. 종료 후 시험 명령줄을 가진 프로세스는 0개다.
- 사용자가 시험 창을 File > Exit로 종료했다. 저장 확인 창은 표시되지 않았다.

### 9.2 종료 확인

| 확인 | 시각 | 시험 프로세스 | 운영 프로세스 | 시험 Heartbeat mtime |
|---|---|---|---|---|
| 1 | 15:27:34 | 0개 | 12932, 14204 | 15:26:48.070 |
| 2 | 15:28:14 | 0개 | 12932, 14204 | 15:26:48.070 |
| 3 | 15:28:55 | 0개 | 12932, 14204 | 15:26:48.070 |

- 81초 동안 Heartbeat 갱신이 정지했다(Heartbeat 간격 2 s). 파일의 마지막 `status`는 `RUNNING`으로 남았다. 정상 GUI 종료 시 V8이 STOPPED를 기록하지 않는 동작으로 보이며, B-9와 같은 방식으로 mtime 정지와 프로세스 소멸로 판정했다.
- 운영 해시 4종과 운영 Root 계수는 종료 후에도 같다.
- **운영 Heartbeat.** 운영 V7 Bridge는 14:55:05에 `maximum runtime reached`(24시간 한도, `started_ms` + 86,400,000 ms)로 자체 STOPPED 상태가 되었다.
  - 시험 STAR 시작(15:02) 전에 발생했으므로 WP12 시험이 원인은 아니다.
  - 운영 STAR 프로세스는 유지되고 있다. 운영 MCP를 다시 쓰려면 운영 창에서 V7 Macro를 다시 재생해야 한다(사용자 조작, 이번 작업에서는 수행하지 않음).

### 9.3 L-9 판정 (항목 분리)

- 운영 Heartbeat 읽기 전용 재확인(2026-12-02 16:12):

| 시각 | 운영 Heartbeat mtime | 내용 | 운영 프로세스 |
|---|---|---|---|
| 16:12:10 | 14:55:05 | `status STOPPED`, `bridge_version 7` | starccmw 12932 → cmd 12656 → python 12756, Server star-ccm+ 14204 |
| 16:12:30 | 14:55:05 | 동일 | 동일 |

| L-9 세부 조건 | 판정 |
|---|---|
| 시험 MCP Server 중지 | 해당 없음(상주 프로세스 없음, 시험 명령줄 프로세스 0개) |
| 시험 STAR 저장 없이 종료(사용자) | 합격(저장 확인 창 없음) |
| 시험 PID·Parent PID·명령줄·시작 시각 기록 | 합격(§9.1) |
| 시험 Client·Server 프로세스 종료 | 합격 |
| 시험 Heartbeat 갱신 중단 2회 이상 확인 | 합격(3회, 81 s) |
| 운영 STAR 프로세스 유지 | 합격 |
| **운영 Heartbeat 유지** | **미충족.** 시험 전 14:55:05부터 STOPPED. 원인은 V7의 24시간 자체 한도이며 WP12 시험과 무관하다고 판단하지만, 조건 자체는 충족되지 않았다 |
| 운영 해시 4종·실행 기록 계수 대조 | 합격(불변) |

- 결론: **시험 환경 종료는 합격, L-9 전체는 부분 합격(운영 Heartbeat 조건 미충족 1건)**으로 기록한다.
- 해소 방법: 사용자가 운영 창에서 V7 Bridge Macro를 다시 재생하고, 운영 Heartbeat mtime 갱신과 `star_bridge_status` online을 확인한다. 이 조작은 이번 작업 범위 밖이며 수행하지 않았다.

## 10. 성능 (작업 4-5)

| 측정 | 값 |
|---|---|
| 페이지당 시간 | 약 0.73~0.77 s(all, boundaries). 각 페이지가 전체 범위를 재수집하기 때문 |
| 전체 시간 | all 요약 12.6~13.1 s, boundaries 9.0 s, 나머지 scope 0.5~2.1 s |
| limit 차이 | boundaries limit 50(45페이지)은 33.7 s로 limit 200(12페이지) 8.8 s의 약 3.8배. 페이지 수에 비례 |
| 응답 크기 | 요약 약 1.4천 자. 페이지 최대 30,118자(all, limit 200) |
| 1회 설정 변경 비용(예상) | 전후 all 요약 2회 약 26 s. 변경 대상 scope만 쓰면 수 초(예: global_parameters 2회 약 1.6 s). 페이지 원문까지 받으면 그 2배 수준 |

- 실제 성능 장애가 없었으므로 캐시나 최적화는 추가하지 않았다.
- WP9에서는 요약 모드와 scope 한정 사용을 권장한다.

## 11. WP9 연계 검토 (구현 없음)

상세 계약은 [WP12 Snapshot 보고서 §11](./STAR_MCP_v120_WP12_Snapshot_Report.md)에 추가했다. 요점은 다음과 같다.

1. **완전성과 비교 가능성은 다르다.** `usable_for_verification=true`는 "선언된 scope의 수집이 완전함"만 뜻한다. WP9는 변경 요청한 속성마다 해당 레코드의 `status=OK`인지 확인해야 한다. UNSUPPORTED, 레코드 부재, 계산값 CALL_FAILED이면 검증 성공으로 판정할 수 없다.
2. **직접 변경과 파생 변경을 구분해야 한다.** definition·selected option·Profile 방식·참조 이름이 변하면 직접 변경이다. 참조 Parameter가 바뀌어 value만 변하면 파생 변경이다. WP9는 비교 대상 속성을 definition 중심으로 두고, 파생 value 변화는 참조 관계 근거와 함께 별도 분류해야 한다.
3. **신선도.** Snapshot은 저장되지 않고 원자적이지 않다. 변경 직전 Snapshot은 변경 Request 직전에 새로 수집하고, Session·Simulation·`generated_ms`·실행 기록 시각으로 순서를 판정해야 한다. 수집 도중의 GUI 변경은 Pagination 중 `SNAPSHOT_CHANGED`로만 일부 감지된다.
4. **객체 식별.** 비교 키는 `object_path`(종류+이름 경로)이다. oid는 스트림 내 순번이라 비교 키가 아니다. 이름 변경은 삭제+추가로 나타난다. 중복 경로는 identity `DUPLICATE_NAME`으로 표시되고 `property_map`의 `ambiguous` 목록으로 분리되어 비교에 쓸 수 없다. 이번 실제 모델에서는 0건이다.

## 12. 판정 (작업 7)

| 항목 | 판정 |
|---|---|
| WP12 개발 완료 | **완료**(`491a5d4`, 333/333, 실제 JAR 컴파일 rc 0. 이번 시험 중 코드 변경 없음, 회귀 재실행 없음) |
| 실제 STAR Snapshot 수집 | **성공**(10개 객체 종류, 1,231개 객체, 3,356행, 결정적 digest 재현) |
| scope별 실제 완전성 | regions·boundaries·physics·global_parameters·field_functions **COMPLETE**. solver·all **INCOMPLETE**(CALL_FAILED 1) |
| 실제 Pagination 완전성 | **합격**(harness 경유. 실제 Copilot 경유 아님) |
| D-V8-04 실제 STAR | **합격**(EMPTY/OK 분리, 기존 Tool과 일치). 실패 경로는 실제 모델에 없어 Mock 근거 유지 |
| GUI 표본 일치 | **합격**(6군 일치). Solver 계산값은 API 조회 불가, UFF Dimension·Vector는 지원 범위 밖 |
| 읽기 전용 조건 | **준수**(실행 기록 증가 0, 조회 action만) |
| 시험 환경 종료 | **합격**(시험 프로세스 소멸, 시험 Heartbeat 정지, 운영 해시·계수 불변) |
| 운영 STAR·운영 Heartbeat 유지 (L-9 조건) | **미충족**: 운영 STAR 프로세스는 유지됐으나 운영 V7 Heartbeat는 시험 전(14:55:05)부터 STOPPED이며 16:12에도 동일. WP12 시험이 원인은 아니다. 사용자의 V7 Macro 재생 후 재확인이 필요하다 |
| WP9 착수 가능 여부 | **조건부 가능.** 선언된 COMPLETE scope 범위(Boundary Type·Condition·Profile 방식·Constant 값·Field Function 참조, Global Parameter, UFF Definition, Region Continuum)의 변경 검증에는 계약이 충분하다. Solver Time Step **계산값**은 비교할 수 없다(Definition 비교는 가능). solver/all을 검증 입력으로 쓰려면 §6 최소 수정을 먼저 승인·적용하거나, WP9가 해당 scope를 쓰지 않도록 제한해야 한다. Stopping criteria, Physics Model 속성, Vector Profile, UFF Dimension은 **지원 범위 부족**이며 구현 결함이 아니다 |

## 13. 미검증·제한

- 실제 Copilot 경유 `star_get_settings_snapshot` 사용(Tool 승인 UI 포함)은 미수행이다.
- 실제 모델 변경을 통한 `SNAPSHOT_CHANGED` 유도와 Java `SNAPSHOT_MAX_OBJECTS` 잘림 동작은 실제 STAR에서 미검증이다.
- CALL_FAILED 원인 예외는 기록되지 않아 미확정이다.
- Global Parameter 단위 `''`이 무차원 정의인지는 GUI Dimension을 확인하지 않아 미검증이다(GP-1 `mm`는 일치 확인).
- 장시간 안정성, 다른 모델 규모, 해석 진행 중(iteration > 0) Snapshot은 미검증이다.
- 운영 V7 Heartbeat 재가동(V7 Macro 재생 후 갱신·online)은 미확인이다. L-9의 운영 Heartbeat 유지 조건은 이것이 확인될 때까지 미충족으로 남긴다.
- 운영 반영 없음.

## 14. D-WP12-01 수정 후속 (2026-12-02)

이 절은 기존 L-0~L-9 결과에 대한 개발 후속 기록이며, 실제 STAR 재검증 결과가 아니다.

| 항목 | 후속 상태 |
|---|---|
| 수정 원인 | 실제 STAR에서 Solver Time Step `getValue()`가 CALL_FAILED였으나 당시 예외 진단을 남기지 않았음 |
| 개발 수정 | Snapshot Quantity getter를 allowlist된 `getRawValue()`로 바꾸고, 실패 시 phase/getter/exception class/root-cause class만 제한 기록. 예외 메시지는 저장하지 않음 |
| Mock 회귀 | `getRawValue()` 정상 값 및 실패 진단의 Java→Python 판독 확인 |
| 전체 회귀 | WP12와 WP9 변경을 포함한 `tests/run_tests.ps1`: **347/347 OK, 250.631초, 종료 코드 0** |
| 실제 설치 JAR 외부 컴파일 | JDK 25.0.1, Auto Classpath 148개 설치 JAR, stub 0, `javac` return code **0**. Classpath index가 94개 duplicate-class 경고를 보고했으나 컴파일러 출력·오류는 없음 |
| 수정 후 실제 STAR | **미수행**. scope=solver/all은 재검증 전까지 INCOMPLETE로 취급 |
| WP9 | 개발 및 Mock 회귀 완료. 실제 STAR 승인·변경·readback end-to-end 미검증. 상세 [WP9 보고서](./STAR_MCP_v120_WP9_Change_Verification_Report.md) |
| 운영 환경 | Bridge V7·운영 Runtime·MCP 설정은 수정하지 않음. 재확인한 운영 Server / Bridge V7 / 전역 MCP / 사용자 MCP SHA-256은 `54A62AD0F93A6721B90DD7F2D87C84D21ED36CE373C3294E1D9A74AA2DDA521C` / `DF6F042DC06BDD8C619F57A02B9D5FE4E1A6927ACB511B9BD196101D5BC832D1` / `53CA84EDB434D24A508AD8132285DB9168FAD660BCE5A1CEA08E5559055DF16A` / `EF65639DEF9FE94904700C141DFAEF547861D6EEA44E0DABDFB60A635BF9678F`로 기존 기준과 일치. V7 Heartbeat는 두 관측(6초 간격)에서 STOPPED이며 mtime `2026-12-02T05:55:05Z`로 불변. 기존 운영 Client·Server는 관측됐으나 이번 작업에서 호출·중지하지 않음 |

다음 실제 검증은 사용자가 격리 시험 STAR에 새 V8 Macro를 직접 재생한 뒤 `scope=solver`와 `scope=all`을 새로 수집하는 것이다. INCOMPLETE가 유지되면 diagnostic class 필드만으로 원인을 조사하며, 예외 메시지나 Simulation 원문을 공개하지 않는다. 기존 시험 Root, WP11 증빙, 운영 Bridge에는 변경을 가하지 않았다.
