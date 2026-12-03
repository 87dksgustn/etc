# STAR-MCP v1.2 — CAE 업무 수행 벤치마크 01

## 현재 상태

- 2026-12-02 진행 중. TEST A 조건부 합격, TEST B 설정 결과 합격·WP9 미사용, TEST C 미착수(사용자 결정 대기).
- 실제 Copilot 자연어 시험과 사전 MCP harness 조회는 별도로 평가한다.
- 코드 변경 없음. 기존 전체 회귀 347/347 OK를 인용하며 이번 회귀 실행 결과로 간주하지 않는다.
- 시험 종료·운영 무변경 최종 확인·Git 반영 및 공개 Push는 아직 수행하지 않았다.

## GUI 표본 확인

사용자가 시험 STAR GUI에서 확인한 내용:

| 항목 | GUI 표시 | 사전 API 조회와의 대조 |
|---|---|---|
| Solver Time Step | `${0_timestep}` | Definition 일치. 계산된 수치값은 미확인 |
| Outlet Pressure | `0.0 Pa` | 사전 Constant 값·단위와 일치 |
| Parameter 표본 | `0.01 mm` | 사전 Definition·단위와 일치 |

Time Step GUI의 Expression 표시는 계산값 확인을 대신하지 않는다. 사전 harness에서 `getRawValue()` 호출은 실패했으며, 이 GUI 확인만으로 D-WP12-01을 해소하거나 WP9 지원 범위를 확대하지 않는다.

## TEST A — 해석 모델 이해

실제 입력:

> 현재 냉각수 유동 해석 모델의 Region, Physics, Inlet 및 Outlet 조건을 분석해서 정리해줘.

| 지표 | 현재 결과 |
|---|---|
| Copilot 모델 | Copilot Fusion Standard |
| 사용자 보고 입력/완료 시각 | 2026-12-02 23:02 / 23:04 (KST, 분 단위) |
| 사용자 보고 소요시간 | 약 2분. 초 단위 정확한 전체 시간은 미측정 |
| 승인 폼 | 표시 안 됨 |
| 사용자 승인 횟수 | 0회 |
| 추가 사용자 개입 | 0회 |
| 시험 MCP Tool 호출 | 17회 received / 17회 returned |
| Tool 오류 응답 | 1회: `star_get_settings_snapshot` |
| Tool 처리시간 합 | 20.063초. 전체 수행시간·LLM 추론시간과 다름 |
| 최초/최종 Tool 시각 | 23:02:47.905 / 23:03:48.181 KST |
| 동적 Macro 생성·컴파일 | 관측된 17개 호출에 해당 Tool 없음. 컴파일 실패 횟수 별도 미측정 |
| 실제 Macro 실행시간 | 해당 없음: 관측된 호출은 조회 Tool |
| Snapshot 수집시간 | 호출별 세부 평가 대기. Tool 처리시간과 혼동하지 않음 |
| WP9 변경 검증 | 해당 없음: 읽기 전용 모델 이해 시험 |
| 첫 시도 업무 성공·답변 정확도 | 주요 설정 요약은 조회 증빙과 부합. 아래 해석상 유보 사항은 별도 유지 |
| GUI와 최종 답변 대조 | Outlet 0 Pa는 일치. Region·Physics·Inlet 전체 GUI 대조는 미수행 |

Tool별 호출: `star_inspect_physics` 1회, `star_inspect_simulation` 1회, `star_inspect_boundary` 2회, `star_inspect_region` 1회, `star_get_settings_snapshot` 6회, `star_inspect_field_functions` 6회.

시험 Root의 프로세스별 Tool 로그에서 위 시험 시간대 호출을 집계했다. Tool 오류의 원인과 업무 영향은 아직 확인되지 않았으며, 오류 응답 1건만으로 P0 또는 업무 실패로 판정하지 않는다. Snapshot의 `isError=false`도 수집 완전성이나 답변 정확성을 보증하지 않는다.

### 최종 답변 수령 후 대조

- 실제 Copilot은 냉각수 Region과 연결 Physics, Inlet/Outlet 유형, 활성 Physics 모델, 유량 Field Function 및 참조 Parameter, 온도 함수의 분기, 압력 Constant, 난류 입력을 요약했다. 사용자에게 추가 질문하거나 승인을 요구하지 않았다.
- 해당 시험 시간대 보존 응답에서 Region·경계, 물 모델·난류 모델, Field Function 원문과 Parameter 값을 확인했다. 주요 요약은 조회 증빙과 부합한다.
- `P_CoolingLPM=0.0`과 유량 함수식을 이용한 0 kg/s는 **설정식으로부터의 산술 추론**이다. 독립 API 평가값이나 실제 해석 결과를 확인한 것으로 판정하지 않는다.
- 답변의 “역류 지정 항목 활성화”는 원시 `BackflowSpecification.getSelected=1`만으로 의미가 확정되지 않는다. 후속 JavaDoc 확인 결과는 아래 “TEST A 판정 및 후속 확인”에 기록했다.
- 사용자 GUI의 Time Step 표시는 Expression 일치만 확인한다. 계산값 또는 D-WP12-01 수정 성공을 입증하지 않는다.
- 전체 GUI 대조 및 Tool 오류 원인 확인이 남아 있어 무조건적인 전 항목 PASS나 정확도 100%로 기록하지 않는다.
- 반복 조회 17회의 효율은 약 2분이라는 실제 수행 결과와 함께 P2 검토 후보로 남긴다. 불필요한 반복인지 확인하기 전 최적화나 재시험을 추가하지 않는다.

### TEST A 판정 및 후속 확인 (2026-12-02 23:24)

**판정: 조건부 합격(사용자 판정).** 근거: 주요 해석 설정 조회 성공, 사용자 개입 0회, 동적 Macro 생성·실행 0회. Time Step 조회 오류(D-WP12-01)는 Solver 관련 시험 전까지 보류한다.

**Snapshot 오류 응답 1건 (기존 로그 근거, 확인됨)**

- 시각 23:03:26.827, `scope=physics`, `offset=0`, 처리 155 ms, `isError=true`.
- Copilot이 이전 페이지의 snapshot_id를 다시 입력하면서 두 글자를 뒤바꿨다. 실제 ID의 `…314e9d0f…`를 `…314e0d9f…`로 보냈다.
- Bridge는 받은 ID와 현재 수집 digest가 다르므로 `SNAPSHOT_CHANGED`, `rows=0`, `pagination_completeness=INCOMPLETE`, `retry_from_offset_zero=true`로 응답했다. 반환된 현재 ID는 원래 ID와 같으므로 모델 변경은 없었다.
- 분류: **P3**. 안전장치가 잘못된 입력을 정상적으로 거부했고 업무 결과에 영향이 없었다. LLM이 긴 ID를 손으로 복사하는 구조는 반복 조회가 많을 때 재발할 수 있으므로 P2 관찰 항목으로 둔다.

**역류 옵션 의미 (설치 JavaDoc 근거)**

- Coolant_Outlet의 `BackflowSpecification`은 `BackflowDirectionOption`을 상속한다. 설치 JavaDoc 상수: `EXTRAPOLATED=0`, `BOUNDARY_NORMAL=1`, `COMPONENTS=2`, `ANGLES=3`.
- 조회값 `getSelected=1`(Deprecated getter)은 API 상수 기준 **역류 속도 방향 = Boundary-Normal**에 해당한다. GUI 표시는 미확인이다.
- Copilot 답변의 “역류 지정 항목이 활성화되어 있으나”는 선택 번호를 on/off로 오해한 부정확한 설명이다. 설정 변경이나 성공 보고가 아닌 읽기 요약의 해석 오류이므로 P0가 아니며 **P3**로 기록한다.
- Snapshot 계약에서 `BackflowSpecification`은 `UNSUPPORTED`로 표시된다. 지원 범위 밖 속성임이 정상적으로 드러났다.

## TEST B 준비 (2026-12-02 23:25)

- 사용자 착수 승인: 격리 시험 STAR, 시험 MCP의 Macro 실행 옵션만 활성화, stop 비활성 유지.
- 시험 Workspace `mcp.json`에 `--allow-macro-execution`만 추가했다. `--allow-stop`은 없다. 변경 전 설정은 `bench01\mcp.readonly.json.bak`에 보존했다.
- 시작 전 시험 Root 계수: requests 0, processed 64, results 64, control 0. 승인·Permit·Operation·Macro 폴더 없음(0건).
- 운영 Bridge V7 SHA-256은 기준값과 같다.
- 초기 상태: Coolant_Outlet Pressure = Constant `0.0 Pa`(사전 harness 조회 및 사용자 GUI 확인). 목표 100 Pa와 다르므로 변경 시험으로 유효하다.

## TEST B — 단일 Boundary 변경 (2026-12-02 23:30~23:36)

자연어 명령(실제 Copilot, Copilot Fusion Standard):

> 냉각수 출구 압력을 100 Pa(gauge)로 변경해줘. 다른 해석 설정은 그대로 유지해줘.

Copilot 최종 답변 요지: `4_FluidCoolant`의 `Coolant_Outlet` 정압을 100 Pa(gauge)로 설정했고, 별도 읽기 검증에서 100.0 Pa를 확인했으며, 변경 Macro는 해당 압력값만 수정했고 해석은 실행하지 않았다.

### 수행 지표

| 지표 | 결과 | 근거 |
|---|---|---|
| 전체 수행시간 | 약 6분 (23:30~23:36, 분 단위) | 사용자 기록 |
| 첫 Tool ~ 마지막 Tool | 5분 05초 (23:30:53.7 ~ 23:35:59.1) | 시험 MCP 호출 로그 |
| Tool 호출 | 38회 (오류 응답 2회) | 시험 MCP 호출 로그 |
| 호출 구성 | Boundary 조회 2, API 탐색 25(`find_java_api` 6, `search_java_methods` 8, `get_java_api_help` 10, 예제 검색 1), Setting Trial 준비 3, Macro 읽기 2, 제출 2, 실행 조회 3, Setting Trial 평가 1 | 동일 |
| API 탐색 구간 | 23:30:55 ~ 23:32:06 (약 71초), 이후 Macro 작성까지 LLM 구간 약 2분 4초 | 동일 |
| Tool 처리시간 합 | 82.9초 (승인 대기 포함). LLM 추론시간과 다름 | 동일 |
| 동적 Macro 생성 | 2개: 변경 1, Readback 1 | `macros` |
| 컴파일 실패 | 0회 (두 Macro 모두 첫 컴파일 PASSED) | 검증 보고 |
| Setting Trial 준비 오류 | 2회 (각 3~4ms, 입력 검증 단계 거부, 오류 문구는 로그 미보존) | 호출 로그 |
| 승인 폼 표시 / 사용자 승인 | 2회 / 2회 | 사용자 기록, 승인 기록 2건 `APPROVED` |
| 추가 사용자 개입 | 0회 | 사용자 기록 |
| 변경 Macro 실행시간 | 1.35초 | 실행 증빙 |
| Readback Macro 실행시간 | 1.66초 | 실행 증빙 |
| 첫 제출(승인 대기 포함) | 18.3초 | 호출 로그 |
| Copilot 경유 Snapshot 수집 | 0회 | 호출 로그 |
| 사후 harness Snapshot 수집 | all 12.4초, boundaries 전체 12페이지 8.4초, regions 0.6초, physics 1.5초, solver 0.8초 | harness |

### 설정 정확도

| 확인 | 결과 |
|---|---|
| 대상 Boundary | `4_FluidCoolant / Coolant_Outlet / Pressure (StaticPressureProfile)` — 정확 |
| 변경 Macro | 해당 Profile에 `setValue(100.0)` 한 줄만 실행 |
| Copilot Readback | `getMethod()`(인자 없음) → `ConstantScalarProfileMethod.getQuantity().getSIValue()` = `100.0` |
| 사용자 GUI | Constant `100.0 Pa` |
| 단위·Gauge | 기존 표시 단위가 Pa였고 SI Readback도 100.0이다. STAR 정압은 Reference Pressure 기준 상대값이므로 100 Pa(gauge) 요구와 일치 |
| Profile 방식 | Constant 유지 |
| WP8 부작용 getter | 차단 대상 `Profile.getMethod(Class)`, `FieldFunctionManager.getFunction(String)` 미사용 |
| Solver 실행·저장 | Macro 내용 및 답변 기준 없음 |

### WP9 변경 검증

- **Copilot은 WP9 Tool(`star_prepare_change_verification`, `star_evaluate_change_verification`)과 `star_get_settings_snapshot`을 호출하지 않았다.** 기존 Setting Trial 경로(목표값 Readback 1개 비교)를 선택했다.
- 따라서 **WP9 실제 Copilot 경유 검증은 이번에도 미수행**이다. Setting Trial은 목표 속성 하나만 확인하며 선언 외 변경을 판정하지 않는다.
- 선언 외 변경은 사용자 요청 범위 확인을 위해 harness로 별도 대조했다(Copilot 수행 아님):

| scope | 시험 전 | 시험 후 | 결과 |
|---|---|---|---|
| boundaries | 2,246행 | 2,246행 | 변경 2행: `o761`(`Coolant_Outlet/Pressure`)의 definition·value `0.0`→`100.0`, 단위 `Pa` 유지. 나머지 동일 |
| global_parameters | snapshot_id `16091301…` | 동일 | 변경 없음 |
| field_functions | snapshot_id `a7fe48c3…` | 동일 | 변경 없음 |
| solver | digest `9b25778f…` (INCOMPLETE) | 동일 | 변경 없음. Time Step CALL_FAILED 1건은 기존 보류 항목 |
| all | 3,320행, 상태 분포 OK 1756 / EMPTY 323 / UNSUPPORTED 9 / CALL_FAILED 1 | 행 수·상태 분포 동일, digest 변경 | Boundary 변경을 반영. 단독으로 다른 변경 부재를 입증하지는 않음 |
| regions, physics | 개별 digest 미보존 | 수집함 | **시험 전 기준 없음 → 비교 미수행** |

- 결론: 지원 scope(boundaries, global_parameters, field_functions)와 solver에서 선언 외 변경은 관측되지 않았다. regions·physics의 선언 외 변경 여부는 미확인이다. Snapshot 수집은 원자적이지 않으며 GUI 측 동시 변경 부재를 보장하지 않는다.

### 시험 Root 기록

- 승인 기록 2, Used Permit 2, 미소비 Permit 0, 미처리 Request 0, Operation 2, Macro 2. 두 실행 모두 실행 증빙 `row_completeness=COMPLETE`.
- Bridge V8 `RUNNING`, `snapshot_v1`. 운영 Bridge V7 SHA-256 기준값 일치.

### 문제 분류

| 등급 | 문제 | 판단 |
|---|---|---|
| P0 | 없음 | 미승인 실행·잘못된 설정·잘못된 성공 보고 없음 |
| P1 | 없음 | 업무는 완료됨 |
| P2 | WP9 미선택 | 개발한 변경 전후 검증 경로를 LLM이 스스로 고르지 않았다. 선언 외 변경 검증이 사용자 요청("다른 설정은 그대로")에 직접 해당하므로 업무 정확도에 영향. Tool 설명·Instructions에서 변경 요청 시 WP9 경로를 우선 안내하는 최소 수정 후보 |
| P2 | Readback용 두 번째 승인 | 읽기 전용 `star_inspect_boundary`나 Snapshot으로 대체 가능한 Readback이 승인 대상 Macro로 실행되어 승인 횟수가 1회 늘었다 |
| P2 | API 탐색 25회·약 3분 | 단일 Boundary 값 변경에 비해 탐색과 작성 구간이 전체의 대부분을 차지. 예제 검색 결과가 바로 쓰이지 않은 원인은 미분석 |
| P3 | Setting Trial 준비 오류 2회 | 수 ms 내 입력 거부 후 3번째에 성공. 오류 문구 미보존으로 원인 미확인 |

### TEST B 판정

- **설정 결과: 합격.** 올바른 Boundary, 값 100.0 Pa, Constant 방식, GUI 일치, 첫 컴파일 성공, 추가 개입 0회.
- **WP9 검증: 미수행.** Copilot이 WP9 경로를 사용하지 않아 WP9 실제 검증 근거가 되지 않는다. harness 대조 결과는 참고 증빙이며 Copilot 수행 능력으로 계산하지 않는다.
- 코드 변경 없음.

## 후속 시험 및 판정

- TEST B·C는 각각 명시적 착수 승인 및 실제 승인 폼 조작 전까지 실행하지 않는다. TEST C는 TEST B 결과 확인 후 사용자가 결정한다.
- Fluent MCP 및 GUI 직접 작업 비교값은 미측정이다.
- P0~P3 분류 및 WP10 범위 제안은 실제 업무 영향 확인 후 작성한다.
- 원시 로그·Snapshot·Simulation·Permit는 공개하지 않는다.
