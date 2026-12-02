# STAR-MCP v1.2.0 — WP12 읽기 전용 설정 Snapshot 및 D-V8-04 보고서

- 작성일: 2026-12-02
- WP12 최초 개발 Commit: `491a5d4` (코드·시험); 후속 보고서 문서 Commit: `335e48e`.
- 판정: **개발 완료(Mock API 시험 + 실제 설치 STAR API JAR 외부 컴파일 기준).** ~~실제 STAR GUI Snapshot은 미검증.~~ → **2026-12-02 실제 STAR 읽기 전용 검증 조건부 합격**([실제 검증 보고서](./STAR_MCP_v120_WP12_Live_Validation_Report.md)). 5개 scope는 COMPLETE이고 solver·all은 INCOMPLETE(Time Step 계산값 CALL_FAILED 1건)이다. 실제 검증 절차: [WP12 실제 검증 계획](./STAR_MCP_v120_WP12_Live_Test_Plan.md)
- 후속 상태: D-WP12-01 개발 수정은 `c0095bd`에 기록했고 실제 JAR 외부 컴파일 및 전체 회귀로 검증했다(§12). **수정 후 실제 STAR 재검증은 미수행**이므로 기존 L-1/L-2의 INCOMPLETE 판정은 유지한다. WP9 구현은 별도 작업이며 [WP9 보고서](./STAR_MCP_v120_WP9_Change_Verification_Report.md)에 기록한다.
- 착수 근거: [WP11 최종 보고서](./STAR_MCP_v120_WP11_Final_Report.md)의 B-9 PASS·WP11 완료.
- WP12 `491a5d4` 범위에서 변경하지 않은 것: 운영 Runtime, Bridge V7, 전역·사용자 MCP 설정, SDK PoC, 승인·Permit 정책, Instructions. 당시 WP9·WP10·WP13·WP15는 범위 밖이었다. WP9는 이후 별도 사용자 승인 작업으로 구현했고 WP10·WP13·WP15는 미착수다.

## 1. 목적

- 동적 조회 Macro를 생성·컴파일·승인하지 않고, 결정적 순서와 완전성 표시를 가진 읽기 전용 설정 Snapshot을 제공한다.
- WP9(변경 전후 평가)가 사용할 데이터 계약을 확정한다. 평가 로직은 이번 범위가 아니다.

## 2. 기존 구현 조사

| 대상 | 조사 결과 |
|---|---|
| `BridgeLiveProbeV8.java` 내장 조회 | `inspect_simulation/region/boundary/physics/field_functions/solver`가 사람이 읽는 요약을 제공. 한 Request 결과를 `snapshot_id`(결과 SHA)로 고정해 Pagination(최대 200행)하고 변경 시 `SNAPSHOT_CHANGED` |
| `star_inspect_simulation` | Simulation 요약(사람이 읽는 형식) |
| `star_inspect_region` | 지정 Region의 Physics Continuum 표시명과 Boundary 목록·Type |
| `star_inspect_boundary` | 단일 Boundary의 Type·Condition/Value 객체 이름·클래스·요약(값·단위·Expression의 구조화 필드 없음) |
| `star_inspect_physics` | Continuum과 Model 이름 목록 |
| `star_inspect_field_functions` | 실제 Tool 명칭 그대로. Field Function 이름·Definition 요약 |
| `star_inspect_solver` | Solver·Stopping criterion 요약 |
| Universal Workflow / Setting Trial Snapshot | 사용자 Macro의 Readback 출력 텍스트를 전후 비교(Macro 생성·컴파일·승인 필요). 구조화된 상태·완전성 필드 없음 |
| V8 Pagination·Snapshot ID | 결과 전체 SHA 기반 `snapshot_id`, `next_offset`, `has_more`, `SNAPSHOT_CHANGED`. 행당 2,000자 API 한도 |
| 실제 JavaDoc·설치 JAR | 사용 Getter 30종(아래 §5)을 실제 설치 JAR와 Auto Classpath로 컴파일·reflection 형태로 확인. STAR 내부 동작은 실제 GUI 미검증 |

- 기존 inspect 출력은 사람이 읽는 요약이고 상태·값 종류·단위·digest가 없다. 출력을 바꾸면 기존 Tool 계약이 깨진다.
- **선택: 신규 Snapshot Tool 1개 + 기존 V8 내장 조회 경로 재사용.**
  - 기존 inspect 확장 방식은 기존 응답 형식 변경, WP9용 구조화 계약과 사람용 요약 혼합, 하위 호환 시험 재작성이 필요하다.
  - 신규 Tool 방식은 기존 6개 inspect Tool을 그대로 두고 Pagination·`snapshot_id`·Request 처리 경로를 재사용한다. WP9는 하나의 기계 판독 계약만 의존하면 된다.
- 기존 inspect의 중복 기능은 새로 만들지 않았다. D-V8-04 상태 분리만 `star_inspect_boundary`에 추가 필드로 반영했다(§6).

## 3. Tool 및 Bridge 변경

| 항목 | 내용 |
|---|---|
| 신규 Tool | `star_get_settings_snapshot` (annotations `readOnlyHint=true`). 목록 마지막에 추가 |
| Schema | `scope`(필수, enum: all/regions/boundaries/physics/global_parameters/field_functions/solver), `offset`(0~1,000,000), `limit`(1~200, 기본 50), `snapshot_id`(64자 소문자 hex). 정의 외 인자는 거부 |
| 동작 | 페이지 인자가 없으면 Server가 같은 `snapshot_id`로 전체 페이지를 읽고 검증한 요약(개수·상태 수·`comparison_digest`·완전성·`usable_for_verification`)을 반환. 페이지 인자가 있으면 원시 1페이지 반환 |
| Tool 수 | 기본 31→**32**, 실행 허용 32→**33**, 실행+stop 33→**34** |
| Instructions | **불변**(기존 고정 해시 시험 유지). Tool 설명에 계약 요약 |
| Bridge | V8에 capability `snapshot_v1` 추가(Heartbeat `bridge_capabilities`, ping 응답). `action=inspect`, `target=settings_snapshot`, `scope` 키 |
| 버전 판단 | 새 Bridge 버전(V9)은 불필요하다. 근거: 기존 Request·Session·Root·Pagination·Lock 계약을 그대로 쓰는 추가 조회이고, 실행 경로를 바꾸지 않는다. capability 문자열로 지원 여부를 판별할 수 있다 |

### 3.1 하위 호환과 안전한 거부

- Python은 Heartbeat에 `snapshot_v1`이 없으면 **Request를 만들지 않고** `SnapshotUnsupported`를 반환한다(구버전 V8 harness에서 requests_written 0 확인).
- 구버전 V8(`4bce6de`)에 원시 Snapshot Request를 직접 넣으면 Java가 `IllegalArgumentException: unsupported request key: scope`로 거부한다(실측).
- V7에는 Snapshot을 요청하지 않는다. V7 소스 SHA `df6f042d…`는 불변이며 재컴파일 rc 0이다.
- 승인·Permit·Source SHA·Session·Root 보호와 `executeApprovedMacro` 경로는 변경하지 않았다. Snapshot은 승인·Permit·실행 Request·Operation을 만들지 않는다(시험으로 확인).
- 기존 V8 출력 파서·Lifecycle과 D-V8-05 Java Writer 교차 언어 회귀는 전체 회귀에 포함해 통과했다.

## 4. Snapshot 데이터 계약 (schema 1)

### 4.1 레코드 구조 (탭 구분, 값 escape)

| 구분 | 레코드 |
|---|---|
| 헤더 | `snapshot_schema 1`, `snapshot_capability snapshot_v1`, `snapshot_scope`, `simulation`, `bridge_session` |
| 본문 | `object <oid> <kind> <parent_oid> <identity> <name> <class>`<br>`collection <parent_oid> <collection> <status> <expected> <reported>`<br>`property <oid> <name> <status> <value_kind> <units> <part_i> <part_n> <sha256> <chunk>` |
| 꼬리 | `expected_object_count`, `reported_object_count`, `status_count <STATUS> <n>`, `snapshot_row_count`, `comparison_digest`, `snapshot_truncated`, `completeness_scope DECLARED_SCOPE_ONLY`, `incomplete_reason*`, `snapshot_completeness`, 필요 시 `truncated`·`warning` |
| 변동 메타데이터 | `generated_ms`, `iteration_at_read`는 Pagination 대상 행 **밖**에 추가되어 `comparison_digest`와 `snapshot_id` 비교를 흔들지 않음 |

- **객체 식별자·경로**: `oid`는 결정적 순서의 일련번호(o1, o2…)이고 비교 키가 아니다. 비교 키는 `kind` + 부모 경로 + 이름으로 만든 경로다(`property_map`, `object_path`).
- **결정적 순서**: 모든 컬렉션은 이름(표시명) 기준으로 정렬한다. 동명은 클래스명·원래 순서로 안정 정렬한다. 속성 순서는 코드에 고정했다.
- **값 종류**: TEXT, NUMBER, BOOLEAN, ENUM, CLASS, REFERENCE, EXPRESSION, NONE. Profile은 `value_mode` CONSTANT / FIELD_FUNCTION / UNSUPPORTED_METHOD로 설정 방식을 표시한다.
- **값·단위·Expression**: 원문 문자열을 그대로 보존한다. 단위 환산, 실수 반올림, Expression 공백 정규화는 하지 않는다(`1.0E-5`, `0.30000000000000004`, `W/m^2-K` 보존 시험).
- **긴 값**: escape 후 1,000자 이하 chunk로 나눈다(`part_i/part_n`). 각 행은 2,000자 이하(V8 API 한도 유지)다. 모든 part는 결합 원문 SHA-256을 공유하며, Python이 순서·개수·SHA를 검증한다. 한국어·이모지·U+2028·탭·개행 원문의 왕복 일치를 시험했다.
- **상태**:

| 상태 | 의미 | 완전성 영향 |
|---|---|---|
| OK | 정상 조회 | 없음 |
| EMPTY | 정상 조회, 대상 객체 없음(빈 컬렉션 또는 선택적 값 null) | 없음 |
| METHOD_MISSING | 해당 조회 메서드 없음 | INCOMPLETE |
| CALL_FAILED | 메서드 호출 예외 | INCOMPLETE |
| INCOMPLETE | 필수 속성 null 등 일부/전체 데이터 미확보 | INCOMPLETE |
| UNSUPPORTED | 지원 범위 밖 객체·방식(클래스명만 기록) | 없음(범위 밖으로 명시, 값 비교 불가) |

- **필수 속성 누락은 EMPTY가 아니다**: 필수 속성(예: `boundary_type`, Quantity `definition`, UFF `definition`, Solver `frozen`)의 null은 INCOMPLETE로 처리한다.
- **완전성**: `snapshot_completeness=COMPLETE`는 선언한 scope 범위 안에서 모든 객체·속성 조회가 실패 없이 끝났음을 뜻한다(`completeness_scope DECLARED_SCOPE_ONLY`). **모델 전체 완전성이 아니다.** Python 판정 `usable_for_verification`은 COMPLETE이면서 잘림·검증 오류가 없을 때만 true다.
- **digest**: `comparison_digest`는 본문 행만의 SHA-256이다. 같은 상태를 두 번 읽으면 일치하고(시험), 시각 메타데이터는 포함하지 않는다. `snapshot_id`는 Pagination 고정용이다.
- **잘림·부분 조회**: 객체 수 상한(Java `SNAPSHOT_MAX_OBJECTS`=100,000) 초과 시 `snapshot_truncated true`와 INCOMPLETE를 쓴다. Python은 행 수·개수·digest 불일치, 끊긴 스트림, 알 수 없는 행, 중복 행을 모두 거부하거나 INCOMPLETE로 처리한다.
- **Pagination·변경 감지**: 첫 페이지 `snapshot_id`를 유지하고 `next_offset`으로 순회한다. 응답 크기 예산 때문에 요청 limit보다 적은 행이 올 수 있다. `SNAPSHOT_CHANGED`면 재시도 없이 오류로 반환하고 offset 0부터 다시 시작하라고 안내한다.

### 4.2 WP9가 처리할 객체 변화 (데이터 제공 범위)

| 상황 | Snapshot이 제공하는 데이터 |
|---|---|
| 속성 변경 | 같은 경로·속성의 값/단위/상태/SHA 차이 |
| 객체 추가·삭제 | 경로 집합의 차이(`expected/reported` 개수 포함) |
| 이름 변경 | 이전 경로 삭제 + 새 경로 추가로 나타난다. 동일성 추론으로 "이름 변경"이라고 단정하지 않는다 |
| 중복 이름 | `identity DUPLICATE_NAME`, `property_map`의 `ambiguous`로 분리, 병합하지 않음 → 완전성 INCOMPLETE |
| 이름 없음·표현 불가 | `NAME_UNAVAILABLE` / `NAME_UNREPRESENTABLE` → INCOMPLETE |
| 조회 실패 | METHOD_MISSING/CALL_FAILED/INCOMPLETE 상태 + `incomplete_reason` |
| 지원 범위 밖 | UNSUPPORTED + 클래스명. 값 비교 대상 아님 |

- WP9 계약 요구: `usable_for_verification=false`인 Snapshot(INCOMPLETE·잘림·검증 실패)은 검증 성공 근거로 쓸 수 없다. WP9는 이를 `INCONCLUSIVE`로 처리해야 한다(WP9 구현 시 적용).

## 5. 지원·미지원 범위 (1차: 배터리 팩 열유동, TEST 6~12 주요 설정)

| 대상 | 지원 속성 | 미지원·제한 |
|---|---|---|
| Region | 이름, `region_type`(CLASS, 필수), `physics_continuum`(REFERENCE, 선택) | Region 세부 물성·Mesh |
| Boundary | 이름, `boundary_type`(CLASS, 필수), conditions/values 컬렉션 상태 | — |
| Boundary Condition | `selected_option`(ENUM) 또는 Profile/Quantity | 그 외 클래스는 UNSUPPORTED |
| Boundary Value | Profile: `method_class`, `value_mode` CONSTANT(Quantity의 `definition`·`units`·`value`) / FIELD_FUNCTION(`field_function` REFERENCE) | Table·기타 Profile 방식은 UNSUPPORTED_METHOD. Vector 상수의 실제 STAR 표현은 미검증 |
| Physics Continuum | 이름, `is_active`, 활성 Model 목록(이름·클래스) | PhysicsContinuum 외 Continuum은 UNSUPPORTED. Model 개별 세부 속성 |
| Global Parameter | Quantity의 `definition`·`units`·`value` | Quantity 없는 Parameter는 UNSUPPORTED |
| User Field Function | `function_name`, `definition`(EXPRESSION, 필수), `type`(선택) | 시스템 Field Function(UserFieldFunction 아닌 것)은 제외 |
| Solver | `frozen`(필수), `time_step_*`(Quantity), `time_discretization` | Solver별 세부 수치 설정 |
| Stopping Criterion | 이름·클래스 | 세부 값은 UNSUPPORTED |

- 범용 리플렉션 전체 순회는 하지 않는다. `SNAPSHOT_GETTERS` 허용 목록(모두 인자 없는 `get*` 30종)만 호출하고, 그 밖의 호출은 "snapshot getter not allowlisted"로 거부한다.
- **WP8 차단 Getter 미사용**: `Profile.getMethod(Class)`와 `FieldFunctionManager.getFunction(String)`을 호출하지 않는다. Profile은 인자 없는 `getMethod()`만 쓴다. 정적 시험(코드 구간 검사)과 Mock Trap(호출 시 계수 증가, 결과 `blocked=0`)으로 확인했다.
- 객체 생성, setter, evaluate, Solver 실행·step, 저장 호출이 없음을 정적 시험으로 확인했다.

## 6. D-V8-04 해결

- `star_inspect_boundary`에 `condition_collection_status` / `value_collection_status` (상태, 개수)를 추가했다. 상태가 OK·EMPTY가 아니면 `warning "<tag> collection <STATUS> (<getter>)"`를 쓴다.
- 고정 note: EMPTY는 manager를 읽었는데 객체가 없다는 뜻이다. 모든 Boundary 속성을 읽었다는 증명이 아니다.
- 수정 전후(같은 Mock harness, failures 시나리오):

| Boundary | 수정 전(`4bce6de`) | 수정 후 |
|---|---|---|
| 정상 빈 값 | "value enumeration unavailable or empty" | `value_collection_status EMPTY 0` |
| 호출 예외 | "getValues unavailable" | `CALL_FAILED` + warning |
| 메서드 없음 | "getValues unavailable"(위와 **구분 불가**) | `METHOD_MISSING` + warning |

- B-5 실제 결과(values=0 317개, values>0 4개)는 참고 증빙으로만 사용했다. Mock 대형 시나리오가 같은 분포(EMPTY 317 / OK 4)를 재현한다. 특정 Boundary의 빈 Value 컬렉션을 상세 속성 전체 성공으로 확대 해석하지 않는다.

## 7. 시험

### 7.1 Mock API stub 시험 (신규 `tests/test_wp12_snapshot.py`, 19개)

- 방식: 가짜 STAR API 패키지(33개 클래스)와 `BridgeLiveProbeV8`를 상속한 harness를 javac로 빌드했다. 실제 `execute()` 루프를 격리 Root에서 실행하고, 실제 `StarMCP.call_tool`로 읽는다(**실제 Java 작성 → Python 판독 교차 언어 계약**).

| 시험 | 확인 내용 |
|---|---|
| normal_snapshot_complete_and_side_effect_free | 정상 COMPLETE(원시 116행, 본문 83행). 승인·Permit·실행 Request·Operation 0 |
| scope_selection_and_deterministic_order | scope별 범위와 결정적 순서 |
| empty_collection_vs_failures | EMPTY / METHOD_MISSING / CALL_FAILED / INCOMPLETE 구분 |
| inspect_boundary_reports_collection_status | D-V8-04 상태 필드 |
| required_missing_and_unsupported | 필수 누락 INCOMPLETE, 범위 밖 UNSUPPORTED |
| duplicate_names_are_never_merged | DUPLICATE_NAME 분리, INCOMPLETE |
| units_expressions_and_long_values_preserved | 단위·Expression·긴 값 분할·특수문자 원문 보존 |
| large_model_pagination_200_and_50 | Region 45 / Boundary 321 / 2,205행. limit 200(12페이지)과 limit 50의 결과 동일, 누락·중복 0, digest 일치 |
| snapshot_changed_is_detected_without_retry | 조회 중 변경 시 SNAPSHOT_CHANGED, 재시도 없음 |
| comparison_digest_ignores_volatile_metadata | 두 번 조회한 결과의 digest 일치 |
| add_remove_change_rename_data | 추가·삭제·변경·이름 변경 데이터 |
| bridge_rejects_invalid_snapshot_requests | 잘못된 scope·키·limit 거부 |
| page_is_shortened_to_response_budget | 응답 예산에 따른 페이지 축소 |
| trap_getters_never_called | 차단 Getter·setter·evaluate 호출 0 |
| valid_stream / corruptions_are_rejected / truncated_and_cut_streams_are_never_usable | Python 계약: SHA·값·중복·알 수 없는 행·행 수 손상 거부, 잘림·끊김은 사용 불가 |
| gate_sends_nothing | capability 없는 Bridge에는 Request 0 |
| snapshot_code_uses_no_blocked_getter | 정적 검사 |

- 기존 시험 수정: `test_wp06_lifecycle.py`와 `test_wp07_output.py`의 Tool 개수 기대값을 바꿨다(31/32/33 → 32/33/34). 기존 31개 Tool의 고정 해시 비교는 그대로 유지한다. 시험 삭제나 안전 조건 완화는 없다.
- 구버전 V8(`4bce6de`) 대조 결과(§3.1, §6)는 별도 실측이며 회귀에는 포함하지 않았다.

### 7.2 실제 설치 STAR API JAR 외부 컴파일 (Mock과 별도)

- `BridgeLiveProbeV8.java`(SHA-256 `8a2f07eb2e728347e8cd5dbb6a615abb985d51d7201b91a5343827b5df95457f`)를 JDK 25.0.1과 WP3 Auto Classpath로 컴파일했다. 설치 JAR 148개, 설치 경로 밖 항목 0, stub 0. 결과는 **rc 0**이고 단일 class 파일이 생성됐다.
- V7(`df6f042d…`)도 같은 조건에서 rc 0이며 소스는 불변이다.
- 이 결과는 시그니처·타입 호환만 증명한다. 실제 STAR 내부 동작은 증명하지 않는다.

### 7.3 전체 회귀

- `tests\run_tests.ps1`: **333/333 OK (기존 314 + 신규 19), 242.9초, 종료 코드 0**.
- Preflight: Python 3.14.3, MCP SDK 1.30.0, 고정 패키지 31개, javac 25.0.1.
- 이전 원인 미확인 간헐 실패는 재발하지 않았다.

## 8. 오류 및 해결 (개발 중)

| 오류 | 원인 | 해결 |
|---|---|---|
| reflection 호출 실패(Mock) | 비공개·익명 클래스의 메서드 접근 | Mock 클래스를 public named class로 작성 |
| 시험 harness 컴파일 실패 | 기존 `MCPHarness.java`가 V7을 요구 | WP12 컴파일은 `javastub\star` + `javastub_wp12` + V8만 사용 |
| 시험의 예외 기대 불일치 | `call_tool`이 ValueError를 isError 결과로 변환 | 시험이 isError 결과를 확인하도록 수정 |
| 정적 검사 오탐 | 주석과 `StringBuilder.setLength(` | 주석 제거, `setLength(` 제외(정적 검사 강도는 유지) |
| incomplete_reason 기대 차이 | `ENUMERATION_FAILED_*`는 Bridge 상세 사유 | 시험이 Bridge 사유를 Python에서 재계산하지 않음(완전성은 INCOMPLETE 유지) |

## 9. 변경 파일 (개발 복사본 `491a5d4`)

- `runtime/BridgeLiveProbeV8.java`: Snapshot 수집기, capability, D-V8-04 상태 분리.
- `runtime/star_settings_snapshot.py`(신규): 수집, 검증, `property_map`, `read_snapshot`.
- `runtime/star_mcp_server.py`: Tool `star_get_settings_snapshot`과 dispatch.
- `tests/test_wp12_snapshot.py`, `tests/javastub_wp12/`(신규): Mock API, harness.
- `tests/test_wp06_lifecycle.py`, `tests/test_wp07_output.py`: Tool 개수.

## 10. 미검증·제한

- ~~**실제 STAR GUI Snapshot 미수행**: 실제 API의 null·예외 동작, 실제 클래스명(Profile method 이름 등), 대형 모델 성능은 [실제 검증 계획](./STAR_MCP_v120_WP12_Live_Test_Plan.md)에서 확인한다.~~ → 2026-12-02 실제 검증을 수행했다(§11, [실제 검증 보고서](./STAR_MCP_v120_WP12_Live_Validation_Report.md)). 실제 Profile 클래스는 `ConstantScalarProfileMethod`와 `FunctionScalarProfileMethod`이다. Region 45·Boundary 321 모델에서 scope=all 약 13 s가 걸렸다. Solver Time Step 계산값 `getValue()`는 실제 CALL_FAILED였고 원인 예외는 미기록이다.

## 11. 실제 검증 결과와 WP9 연계 계약 (2026-12-02 추가)

### 11.1 실제 결과 요약

| scope | 완전성 | 상태 분포 |
|---|---|---|
| regions | COMPLETE | OK 136 |
| boundaries | COMPLETE | OK 1,120, EMPTY 323, UNSUPPORTED 3 |
| physics | COMPLETE | OK 57 |
| global_parameters | COMPLETE | OK 105 |
| field_functions | COMPLETE | OK 373 |
| solver | **INCOMPLETE** | OK 11, UNSUPPORTED 6, CALL_FAILED 1 |
| all | **INCOMPLETE** | OK 1,756, EMPTY 323, UNSUPPORTED 9, CALL_FAILED 1 |

- `comparison_digest` 재현, Pagination(limit 200/50) 일치, D-V8-04 EMPTY/OK 분리, GUI 표본 6군 일치, 읽기 전용 기록 증가 0을 확인했다.
- 결함 후보는 다음 1건이다. Solver `time_step_value`가 CALL_FAILED이고 예외 정보가 기록되지 않는다(`probe()`). 최소 수정안은 실제 검증 보고서 §6에 있으며 **승인 전 미구현**이다.

### 11.2 Snapshot 완전성과 속성 비교 가능성 (WP9 필수 확인 사항)

| 개념 | 의미 | WP9가 확인할 필드 |
|---|---|---|
| Snapshot 수집 완전성 | 선언된 scope의 객체 열거와 상태가 완전함(`completeness=COMPLETE`, `completeness_scope=DECLARED_SCOPE_ONLY`) | `completeness`, `usable_for_verification`, `incomplete_reasons`, `truncated`, expected/reported 객체 수 |
| 요청 속성의 비교 가능성 | 변경을 요청한 (object_path, property)의 레코드가 전·후 모두 존재하고 `status=OK` | `property_map(snapshot)["properties"]`의 해당 항목 `status`, `value_kind`, `units`, `value`와 `ambiguous` 목록 |
| 선언 외 변경 감지 범위 | Snapshot이 읽는 속성 집합 안에서만 가능하다(§5 지원 범위). 모델 전체 변경 감지가 아니다 | `completeness_scope`, 지원 속성 목록 |
| 지원하지 않는 속성·값 | UNSUPPORTED 레코드 또는 레코드 부재. 이 경우 비교 불가로 판정한다 | `status=UNSUPPORTED`, 레코드 존재 여부 |
| 직접 비교할 수 없는 속성 | 계산값(CALL_FAILED 포함), Report 의존 Field Function의 평가값, Vector·Table Profile, Physics Model의 개별 속성, Stopping criterion 기준값, UFF Dimension | 해당 속성의 status와 value_kind |

- `usable_for_verification=true`라도 요청 속성이 UNSUPPORTED·부재·OK 아님이면 WP9는 검증 성공으로 판정하면 안 된다. 결과는 "비교 불가"로 둔다.
- `usable_for_verification=false`인 Snapshot(현재 solver·all)은 그 scope 전체를 검증 성공 근거로 쓸 수 없다. WP9는 변경 대상에 맞는 COMPLETE scope를 선택해야 한다.

### 11.3 직접 변경과 파생 변경

| 대상 | 직접 변경(설정값) | 파생 변화 | 참조 관계 |
|---|---|---|---|
| Global Parameter | `definition` 문자열 | `value`(다른 Parameter 참조 `${…}`로 재계산) | definition 안의 `${이름}` |
| Quantity(Solver Time Step 등) | `*_definition`, `units` | `*_value`(현재 일부 CALL_FAILED) | definition의 `${이름}` |
| User Field Function | `definition`, `type`, `function_name` | 평가값은 Snapshot이 읽지 않음 | definition의 `${이름}`, 표 함수 |
| Profile | `method_class`/`value_mode`, Constant `definition`, `field_function` 참조 이름 | Constant `value` | `field_function` 이름 |

- WP9는 변경 판정의 1차 비교 대상을 definition·방식·참조 이름으로 둔다.
- `value`만 변하고 definition이 같은 경우는 다음 순서로 처리한다.
  - 참조 대상(`${…}`·`field_function`)의 변경이 같은 Snapshot 쌍에서 확인되면 **파생 변경**으로 분류한다.
  - 그 근거가 없으면 "원인 미확인 변화"로 보고한다.
  - 무조건 UNDECLARED_CHANGE로 판정하지 않는다.
- Snapshot이 참조 그래프를 별도 필드로 제공하지는 않는다. 참조는 definition 원문에서 추출해야 하며, 정규화하지 않은 원문을 그대로 쓴다.
- 비교 범위 밖의 변화(해석 결과, Mesh, 지원되지 않는 속성)는 Snapshot으로 감지하지 못한다. WP9는 이를 "범위 밖"으로 명시한다.

### 11.4 신선도와 동시 변경

- `snapshot_id`는 저장된 불변 Snapshot의 식별자가 아니다. **매 요청마다 모델을 재수집한 스트림의 SHA-256**이다(실제 L-4: 재수집 결과 동일 ID).
- 변경 직전 Snapshot은 WP9가 변경 Request 직전에 새로 수집해야 한다. 판정 근거는 다음과 같다.
  - 같은 `bridge_session`·`simulation`.
  - Snapshot의 `generated_ms` < 실행 Request 생성 시각 < 사후 Snapshot의 `generated_ms`.
  - 그 사이 실행 기록(Operation)이 해당 변경 1건뿐일 것.
- 수집 중 변경 감지 범위는 Pagination 페이지 사이의 내용 변화(`SNAPSHOT_CHANGED`)뿐이다. 한 페이지 수집 도중 변화나, 변경 후 되돌아간 경우는 감지하지 못한다.
- 같은 Session·Simulation이라는 것만으로 상태 불변이 보장되지 않는다. GUI 사용자 조작은 MCP 기록에 남지 않는다.
- **실제 STAR에서 원자적 Snapshot은 입증되지 않았다.**

### 11.5 객체 식별

| 상황 | 계약 |
|---|---|
| 비교 키 | `object_path`(종류:이름 경로). oid는 스트림 내 순번이라 비교 키로 쓰지 않는다 |
| 동일 이름·중복 경로 | identity `DUPLICATE_NAME`(또는 `NAME_UNAVAILABLE`·`NAME_UNREPRESENTABLE`)로 표시한다. `property_map`은 이를 `ambiguous` 목록으로 분리하며 병합하거나 비교에 쓰지 않는다(실제 모델 0건) |
| 추가·삭제 | 한쪽 Snapshot에만 있는 `object_path` |
| 이름 변경 | 삭제+추가로 표시한다. 근거 없이 같은 객체로 추론하지 않는다 |
| 조회 실패·NULL | 해당 레코드 status(CALL_FAILED 등)와 INCOMPLETE 사유로 표시한다. 값 비교에 쓰지 않는다 |

### 11.6 성능 (실제)

- 페이지당 약 0.75 s이다(매 페이지 전체 재수집).
- 전체 시간: all 약 13 s, boundaries 약 9 s, 기타 scope 0.5~2.1 s.
- limit 50은 limit 200보다 약 3.8배 느리다.
- 1회 변경의 전후 요약 비용은 all 기준 약 26 s, scope 한정 시 수 초이다.
- 성능 장애가 없어 캐시는 추가하지 않았다.
- Mock API는 실제 API와 다를 수 있다. 실제 JAR 컴파일은 시그니처만 증명한다.
- Java `SNAPSHOT_MAX_OBJECTS` 잘림은 Java에서 실행하지 않았다. Python 잘림 계약 시험으로만 확인했다.
- `ENUMERATION_FAILED_*` 사유는 Python이 독립적으로 다시 계산하지 않는다. 완전성 승격은 불가하다.
- `star_lifecycle`의 처리 기록 스캔 창(`MAX_OPERATIONS` 500)은 기존 제한으로 유지한다.
- 운영 반영 없음. Bridge V7·운영 Runtime 불변.

## 12. D-WP12-01 개발 수정 후속 (2026-12-02)

### 12.1 원인과 최소 수정

- 실제 STAR 시험에서 Solver Time Step의 계산값 getter `getValue()`가 CALL_FAILED였고, Java Bridge가 진단 정보를 내보내지 않아 예외 원인을 확인할 수 없었다(§11.1).
- 설치된 STAR API에서 `getValue()`는 deprecated이고 `getRawValue()`가 제공됨을 확인했다. Snapshot Quantity 경로를 allowlist된 `getRawValue()`로 바꿨다. getter가 없으면 값을 추측하거나 다른 getter로 대체하지 않고 `UNSUPPORTED`로 둔다.
- `probe_diagnostic` 레코드는 단계, getter, 예외 클래스, root-cause 클래스만 제한 개수로 기록한다. 예외 메시지는 저장하지 않아 Simulation명·Expression·경로가 진단에 섞이지 않게 한다. Python은 이를 비교용 속성 행과 분리하고 페이지 시간 및 부분 수집 메타데이터를 보존한다.
- 기존 `getValue()`는 Snapshot 코드에서 fallback으로 호출하지 않는다. WP8 차단 Getter, setter, evaluate, Solver 실행/step, 저장 경로를 추가하지 않았다.

### 12.2 검증 결과

수정된 `runtime/BridgeLiveProbeV8.java` Source SHA-256: `e9e8264a372eee43b77728148926d78ec7e0b30d61d4f553f2cd784a8ac8c3a2`.

| 검증 | 결과 |
|---|---|
| Mock API 교차 언어 회귀 | `getRawValue()` 정상 값 및 getter 예외·root cause 클래스 파싱 확인. 진단 출력에 fixture의 비공개 모델명·Expression·경로 토큰이 없음 |
| 실제 설치 STAR API JAR 외부 컴파일 | JDK 25.0.1, Auto Classpath 148개 설치 JAR, stub 0, `javac` return code **0**, class file 1개 생성 |
| Classpath 진단 | 선택 JAR 간 중복 클래스 이름 94건 경고를 기록. `javac` 자체 출력은 비어 있었고 컴파일 오류는 없음 |
| 전체 Runtime 회귀 | `tests/run_tests.ps1`: **347/347 OK, 250.631초, 종료 코드 0**. Python 3.14.3, MCP SDK 1.30.0 사전 점검 통과 |
| 실제 STAR 재검증 | **미수행**. 수정 후 Solver·all이 COMPLETE인지, 원문 값이 GUI와 일치하는지 주장하지 않는다 |

전체 회귀는 WP12 수정과 WP9 개발 변경을 함께 포함한 현재 작업 트리에서 실행했다. 기존 WP12 live 결과는 과거 관측으로 보존하며, 재검증 전까지 solver·all scope는 WP9 검증 입력에서 제외한다.
