# STAR-MCP v1.2 — CAE 업무 수행 벤치마크 01

## 현재 상태

- 2026-12-02 진행 중. TEST A 답변 수령 및 주요 설정 대조 완료, TEST B·C 미착수.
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
- 답변의 “역류 지정 항목 활성화”는 원시 `BackflowSpecification.getSelected=1`만으로 의미가 확정되지 않는다. enum 의미나 GUI 대조 전까지 이 문구의 정확도는 보류한다. 잘못된 성공 보고로 확정된 것은 아니며, 확정 시 P0 기준에 따라 시험을 중단한다.
- 사용자 GUI의 Time Step 표시는 Expression 일치만 확인한다. 계산값 또는 D-WP12-01 수정 성공을 입증하지 않는다.
- 전체 GUI 대조 및 Tool 오류 원인 확인이 남아 있어 무조건적인 전 항목 PASS나 정확도 100%로 기록하지 않는다.
- 반복 조회 17회의 효율은 약 2분이라는 실제 수행 결과와 함께 P2 검토 후보로 남긴다. 불필요한 반복인지 확인하기 전 최적화나 재시험을 추가하지 않는다.

## 후속 시험 및 판정

- TEST B·C는 각각 명시적 착수 승인 및 실제 승인 폼 조작 전까지 실행하지 않는다.
- TEST A 답변 전문으로 사실 일치 여부, 누락, 근거 없는 성공 보고 여부를 먼저 확인한다.
- Fluent MCP 및 GUI 직접 작업 비교값은 미측정이다.
- P0~P3 분류 및 WP10 범위 제안은 실제 업무 영향 확인 후 작성한다.
- 원시 로그·Snapshot·Simulation·Permit는 공개하지 않는다.
