# STAR-MCP v1.2 — CAE 업무 사용성 Benchmark 02

- 시험일: 2026-12-04. 대상: 격리 사본의 복합 Boundary 변경, Copilot Fusion Standard.
- 개발 Runtime: `9d28c21`. 코드 변경 없음. 기존 전체 회귀 **364/364 OK, 종료 코드 0**을 인용하며 이번에는 반복하지 않았다.

## 사전 상태와 범위

- 시험 Bridge V8은 `snapshot_v1`으로 연결됐다. 별도 harness에서는 읽기 전용 Tool 34개, 실행 허용 시 35개를 확인했다. 실제 VS Code의 `tools/list` 응답은 오류 없이 송신됐지만, Copilot에 등록된 전체 개수와 모든 Schema의 모델 API 수용은 입증하지 못했다. 사용자에게 한계를 알리고 진행 승인을 받았다. 무해한 사전 Chat 응답 성공은 전체 Schema 검증이 아니다.
- Inlet 질량유량은 Field Function 방식으로 `00_Coolant_MassFlowRate`를 참조했다. 수식은 `${P_CoolingLPM}*${00_Coolant_density}/1000/60`, `P_CoolingLPM`은 0.0이다. 실제 유량 숫자와 단위는 직접 확인하지 않았다. Outlet 압력은 Constant 0.0 Pa였다.
- 변경 전 `regions`, `boundaries`, `physics`, `global_parameters`, `field_functions` Snapshot은 전체 페이지 수집 및 무결성 검사에서 COMPLETE였다. COMPLETE는 모든 속성이 지원된다는 뜻이 아니며 boundaries에 UNSUPPORTED 3개가 있었다. solver/all 및 D-WP12-01 제한은 유지한다.
- 시험 MCP에만 실행 옵션을 활성화했고 stop은 비활성이었다. 인간 승인·Permit·Source SHA·Session 보호는 완화하지 않았다. 새 Chat에서 Allow all을 선택했으므로 일반 Chat Tool 승인은 생략될 수 있지만 STAR-MCP 실행 승인은 별도였다.

## TEST D

> 냉각수 Inlet의 질량유량을 Constant 0.02 kg/s로 설정하고 Outlet 압력을 200 Pa(gauge)로 변경해줘. 다른 해석 설정은 그대로 유지하고 변경 결과도 확인해줘.

### 판정

| 구분 | 결과 |
|---|---|
| 업무 설정 | **합격**: 독립 Snapshot에서 Inlet Constant 0.02 kg/s, Outlet Constant 200 Pa. 사용자가 GUI에서 같은 방식·값·단위를 확인했다. GUI 표시 자체의 gauge 기준은 별도로 확인하지 않았다. |
| 선언 외 변경 | 관찰 가능한 5개 scope의 사전·사후 전체 Snapshot을 별도 harness로 대조했다. Inlet 방식 전환의 속성 5개와 Outlet의 definition/value 2개만 달랐고 객체 추가·삭제는 없었다. Field Function 객체는 유지됐다. 지원하지 않는 속성 및 solver/all은 보장하지 않는다. |
| WP9 실사용 | **미사용·미검증**: 준비 및 평가 Tool 호출이 없고 실행 전 변경 계약, WP9 Snapshot readback 및 자동 비교도 없었다. 따라서 WP9 실제 STAR 종단 시험은 여전히 미수행이다. |
| 첫 시도 | 변경 Macro 1개가 첫 컴파일에 성공하고 1회 실행됐다. 독립 Snapshot과 GUI 값이 일치했다. |

Copilot은 자체적으로 읽기 조회와 일부 Snapshot을 사용했고 별도 Readback Macro 없이 답했다. 그러나 전체 페이지를 수집해 5개 scope를 완전 비교한 증빙이나 WP9 판정은 없다. 최종 답변의 다른 설정이 바뀌지 않았다는 설명은 Copilot 자체 증빙만으로 전체 범위를 뒷받침할 수 없다. 위 전체 페이지 대조는 시험 후 별도 harness의 결과이며 Copilot 수행 성과가 아니다.

승인 기록은 APPROVED 1건, 사용된 Permit 1건이다. 변경 Request, 승인 기록, Macro 파일 SHA 및 V8 실행 증빙이 일치했고 실행 증빙은 `macro_COMPLETE`, `row_completeness=COMPLETE`, `evidence_final=true`였다. 이것은 실행 완료 증빙이지 WP9 실행 증빙이 아니다.

### 수행 지표

| 지표 | 관측값과 근거 |
|---|---|
| 전체 시간 | 사용자 기록 01:09~01:13, 약 4분(분 단위). VS Code 응답 표시 3분 39초; 산정 범위는 미확인 |
| 모델·Credit | Fusion Standard가 GPT-6.1 Terra로 라우팅, 표시 9.1 credits. 사전 확인 Chat의 모델·Credit은 제외 |
| 시험 MCP Tool | 41회, 프로토콜 `isError` 0회. 내부 응답 내용 전체가 성공했음을 뜻하지 않는다 |
| API 탐색 | 14회: 설정 관련 11회, 요청 외 저장 관련 3회. 해당 Tool 처리시간 합 25.541초(저장 관련 6.372초 포함); LLM 사고시간은 제외 |
| Macro | 생성 1회, 컴파일 1회·실패 0회, 승인된 실행 1회. 컴파일 Tool 처리 2.891초; 실행 증빙상 약 1.601초 |
| 승인·개입 | 사용자 승인 1회. 승인 외 개입 1회: 요청하지 않은 저장 질문에서 저장하지 않음 선택 |
| 승인 대기·처리 | 제출 Tool 전체 5.932초(승인 대기 및 처리 포함); 순수 대기와 처리의 분리는 미측정 |
| Snapshot | Copilot 호출 15회, Tool 처리시간 합 35.157초(변경 전 28.604초, 이후 6.553초; solver/all 조회 포함). 전체 작업 시간과 별도 |
| 검증 시간 | Copilot의 독립 비교에 대한 별도 시간과 WP9 검증시간은 미측정·해당 없음. 별도 harness 사후 수집은 Copilot 시간에서 제외 |
| 터미널·저장 | 큰 조회 결과를 필터링하는 터미널 1회. 저장 API 탐색 3회, 저장 질문 1회; 사용자는 저장하지 않음 선택 |
| GUI 직접·Fluent MCP 비교 | 미측정. 같은 초기 사본과 목표, 시작·종료 시각, 저장 제외, 검증 범위를 맞춰 별도로 측정해야 한다 |

사후 harness 전체 페이지 검증: regions 194행, boundaries 2247행, physics 335행, global_parameters 170행, field_functions 510행 모두 COMPLETE. 사전·사후 동일 Simulation·Bridge Session이고 모호한 객체 경로는 없었다. 이 비교는 모든 설정의 불변성이나 원자적 Snapshot을 증명하지 않는다.

## Benchmark 01 비교

| 시험 | 전체 시간 | MCP 호출 / API 탐색 | 승인 / 추가 개입 | 결과 / 실제 모델 |
|---|---|---|---|---|
| A 모델 이해 | 약 2분 | 17 / 0 | 0 / 0 | 조건부 합격 / GPT-6 Luna |
| B Outlet | 약 6분 | 38 / 25 | 2 / 0 | 설정 합격, WP9 미사용 / 실제 모델 미확인 |
| C Inlet | 약 10~11분 | 32 / 15 | 2 / 3 | 설정 합격, WP9 미사용 / GPT-6.1 Terra |
| D 복합 | 약 4분 | 41 / 14 | 1 / 1 | 두 값 합격, WP9 미사용 / GPT-6.1 Terra |

각 시험의 난이도와 모델, 승인·응답 대기, 측정 정밀도가 달라 단순한 속도 우열이나 인과관계는 확정할 수 없다. A/B/C 상세와 한계는 [Benchmark 01](./STAR_MCP_v120_CAE_Usability_Benchmark_01.md)을 따른다.

## 문제와 다음 방향

- **P0 관측 없음**: 기록상 승인된 실행 1건과 요청값은 일치했다. 다만 Copilot의 다른 설정 불변 진술은 자체 완전 비교 증빙이 없어 넓게 해석하면 안 된다.
- **P1 검증 목표 미달**: WP9 자율 선택이 없어 새 직접 결합 및 Snapshot 검증의 실제 STAR 종단 동작은 미확인이다. 업무 값 변경 자체는 성공했다. 원인을 LLM 추론 능력 탓으로 단정하지 않는다.
- **P2**: 저장 질문 및 관련 API 탐색이 재발했다. 큰 출력의 터미널 필터링 1회와 API 탐색 14회도 관찰됐다. 1 Macro·1 승인 목표는 달성했지만 추가 개입 0회·저장 질문 0회 목표는 미달이다.
- **P3/기존 제한**: solver/all, 일부 미지원 속성, Snapshot 비원자성과 모델 라우팅 변동을 유지 기록한다.
- WP10은 전체 구현을 전제하지 않는다. 우선 실제 WP9 선택 실패와 페이지 완전성 확인의 원인을 조사하고, 지원 범위에서 자동 변경 계약·독립 검증을 자연스럽게 연결하는 최소 개선을 검토한다. 저장 질문 억제 및 대상별 조회·검증된 API 예제 활용도 실제 효과를 기준으로 검토한다. 코드 변경은 별도 승인 후에만 수행한다.
- 다음 시험은 별도 승인 후 새로운 폐기 사본에서 동일 종류의 복합 변경을 수행하여 WP9 직접 경로의 자율 선택·계약·Snapshot 증빙·선언 외 변경 검증을 확인하는 것이다. 반복 시험 목적과 초기값을 미리 기록하고 GUI 직접 수행 시간은 독립 측정한다.

## 종료 및 보존

- 사용자는 시험 Simulation을 저장하지 않고 시험 STAR를 종료했다고 확인했다. 시험 STAR 창과 해당 경로 프로세스 종료를 확인했다. 마지막 Bridge heartbeat의 RUNNING은 종료 전 기록이며 현재 실행을 뜻하지 않는다.
- 시험 MCP는 UI에서 중지하고 남아 있던 격리 MCP 프로세스만 식별해 종료했다. 시험 Workspace는 읽기 전용으로 복원했고 stop 옵션도 비활성이다. 시험 Chat의 Allow all 결정은 유지했다.
- 운영 Runtime·V7 Bridge·두 전역 MCP 설정의 SHA는 기존 기준과 일치했고 운영 Root의 used_permits 18, operations 18, macros 24, processed 97, requests 0, permits 0으로 동일했다. 이는 확인한 파일과 계수의 불변성이지 모든 운영 상태의 포괄적 증명은 아니다.
- 원시 Snapshot·로그·Permit·Simulation은 비공개로 보존하며 공개하지 않는다. 공개본은 모델 식별자와 민감한 세부사항을 제거한 일반화 요약이다.
- 공개 요약과 공개 로드맵은 기존 Repository에 Commit `12f1466`, `1eaf5ef`로 반영했고 Remote HEAD `1eaf5ef8bdb4481060b28d7a9bad4eb2cb866170`를 확인했다. 개발 Runtime은 변경하지 않아 개발 Commit은 추가하지 않았다. 이 상세 보고서와 로컬 로드맵은 Test1에 있으며 개발 저장소 Commit에는 포함되지 않는다.
