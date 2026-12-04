# STAR-MCP v1.2 — CAE 업무 사용성 Benchmark 03

- 시험일: 2026-12-04. 격리 사본, Bridge V8 `snapshot_v1`, Copilot Fusion Standard, 개발 Runtime `796758d`.
- 코드 변경 없음. 기존 전체 회귀 369/369, 집중 회귀 36/36 모두 OK, 종료 코드 0을 인용하며 반복하지 않았다.

## TEST D-1 판정

**WP9 직접 경로 기능 합격, 최초 시도는 승인 취소로 미완료.** 사용자 별도 승인에 따른 동일 Macro의 1회 재시도에서 실행 및 검증이 성공했다. WP9를 명시한 기능 시험이므로 D-2 자율 선택 성공은 아니다.

사전 확인: Inlet은 Field Function 방식으로 기존 User Field Function을 참조했고 실제 평가 유량은 미확인이다. Outlet은 Constant 0.0 Pa였으며 사용자가 GUI에서 gauge 방식과 Reference Pressure 101325 Pa를 확인했다. 5개 지원 scope의 baseline은 전체 페이지 수집 COMPLETE였다. 별도 harness에서는 실행 비활성 34개, 활성 35개 Tool을 확인했고 실제 Copilot에서 WP9 준비·평가 Tool 호출도 확인했다. 서버 목록 응답은 모든 Schema가 모델에 전달됐다는 증거가 아니다.

| 항목 | 관측 결과 |
|---|---|
| 값과 GUI | Inlet Constant 0.02 kg/s, Outlet 200 Pa(gauge). 독립 Snapshot과 사용자 GUI 확인이 일치했다. 기존 User Field Function 객체도 사용자가 유지 확인했다. |
| 계약과 실행 | 실행 전 5개 scope baseline 및 7개 속성 계약을 준비했다. Macro 1개 생성, 컴파일 1회 성공, 실제 실행 1회; 읽기용 Macro는 없었다. plan과 변경 Request, Source SHA, Session, Simulation 및 Root가 결합됐고 V8 실행 증빙은 `macro_COMPLETE`, `row_completeness=COMPLETE`, `evidence_final=true`였다. |
| WP9 비교 | Copilot이 평가 Tool을 직접 호출했다. 실행 완료 이후 새 Snapshot, `readback_source=SNAPSHOT`, `readback_request_id=null`, `readback_status=MATCHED`, `DECLARED_CHANGES_VERIFIED_WITHIN_SUPPORTED_SCOPE`. 선언된 MODIFY 4, ADD 2, REMOVE 1 모두 일치; 선언 외 속성 차이와 객체 추가·삭제는 0건이다. |
| 범위 | regions, boundaries, physics, global_parameters, field_functions의 COMPLETE 수집 중 status=OK 지원 속성만 비교했다. 전후 각각 EMPTY 323건과 UNSUPPORTED 3건은 OK 속성 비교가 아니다. Solver/all, 미지원 속성, D-WP12-01 및 비원자적 Snapshot 제한이 남는다. 전체 모델 무변경을 의미하지 않는다. |

최초 승인 폼은 클라이언트가 약 180초 후 취소해 Permit 생성·제출·실행이 없었다. 서버 자체 300초 제한 만료로 단정하지 않는다. 재시도는 사용자가 별도로 1회 승인했고, 동일 Macro ID·SHA·목적을 폼에서 확인한 뒤 사용자의 명시적 위임에 따라 assistant가 승인했다. 승인 요청 2회 중 취소 1회, 유효 승인 1회다. 추가 무단 재실행은 없었다.

## 수행 효율

| 지표 | D-1 관측값 |
|---|---|
| 전체 시간 | 최초 명령 및 최종 답변의 정확한 시각은 확보하지 못해 전체 시간을 확정할 수 없다. 최초 Tool 시작부터 취소 후 마지막 상태 조회까지 약 5분 14초, 재시도 첫 Tool부터 최종 평가 반환까지 약 1분 50초다. 두 시도 사이에는 약 45분의 사용자 판단·대기 공백이 있어 연속 업무 시간으로 비교하면 안 된다. 준비 및 별도 harness는 제외. |
| Tool 및 탐색 | MCP 33회: 최초 30회, 재시도 3회. 예제 검색 2회와 Java API 탐색 10회, 합계 12회; 처리시간 합 약 20.6초. Chat의 Search Tools 등 MCP 외 활동은 제외했다. |
| 승인·개입 | 폼 2회 표시, 취소 1회, 위임 승인 1회. 최초 시험 중 폐기 사본 확인 질문 1회; 별도 재시도 승인·대행 및 사후 GUI 확인은 추가 개입이며 자율 무개입이 아니다. |
| 처리 시간 | 직접 Snapshot Tool 9회 합 45.257초. Inlet 및 Outlet 대상 조회 각각 8.497초, 8.995초. WP9 baseline 준비 Tool 14.032초. 재시도 승인 전·후 및 제출 직전 precondition 수집 각 약 14초; 승인 폼 대기 47.922초. 실행 증빙상 약 2.366초. 사후 Snapshot 수집 14.166초, 최종 평가 Tool 14.368초. |
| 대기·기타 | 평가 Tool 2회: 첫 호출 후 재호출 1회; 각 Tool 처리 0.013초·14.368초. 호출 간 약 1.98초이며 내부 polling 횟수와 순수 대기시간은 미확인. 대형 결과 필터링 터미널 1회, 저장 질문 및 저장 API 탐색 0회. |
| 모델·Credit | 실제 라우팅 GPT-6.1 Terra. 첫 응답 6.8 credits, 재시도 응답 4.7 credits로 UI에 표시됐다. 준비 Chat과 별도 harness는 제외. |
| GUI 직접 업무 | 미측정. 동일 초기 사본, 동일 목표·검증 범위 및 저장 제외 조건에서 별도 측정해야 한다. |

TEST D는 약 4분, MCP 41회, API 탐색 14회, 승인 1회, 추가 개입 1회였고 WP9는 미사용이었다. D-1은 실패·승인 대행 재시도가 포함돼 직접적인 속도 우열을 결론내릴 수 없다.

## 문제와 다음 시험

- P0 관측 없음: 요청된 Macro에 대한 유효 승인과 실행 증빙이 확인됐다.
- P1: 최초 시도는 클라이언트 취소로 완료되지 못했다. 재시도 성공을 최초 성공으로 소급하지 않는다.
- P2: 5개 scope의 반복 precondition 수집, 12회 API 탐색, 대형 결과 터미널 처리 및 사본 확인 질문이 비용을 추가했다. 저장 질문은 발생하지 않았다. WP10은 실제 필요가 확인된 조회·탐색 효율 개선을 우선 검토하되 안전장치 및 별도 승인 정책은 유지하고 구현을 전제하지 않는다.
- P3: 미지원·EMPTY 속성과 Solver/all은 비교 범위 밖이다. Snapshot은 원자적 잠금이 아니다.
- 다음은 **TEST E와 D-2 통합 후보**: 기존 전역 Scalar Parameter의 단일 값 변경 등 새로운 CAE 업무를 검토한다. global_parameters는 WP9 지원 scope이나, 구체 대상의 status=OK, 값·단위·Snapshot 비교 지원 및 의존 효과를 시험 사본에서 확인하기 전에는 해당 업무 지원을 확정할 수 없다. 사용자와 대상·목표를 확정하고 별도 착수 승인을 받은 뒤 Tool/WP9 힌트 없이 자율 선택을 평가한다. 변경 전 계약에 실제 의도와 필요한 파급 변경을 명시해야 한다.

## 종료 및 보존

사용자가 시험 GUI 값을 확인한 후 시험 Simulation을 저장하지 않고 종료했다고 확인했고, 시험 STAR 창이 사라진 것을 확인했다. 시험 MCP는 중지했고 격리 Workspace는 실행 옵션과 stop 옵션이 없는 읽기 전용 설정으로 복원했다. Chat의 Allow all 결정은 유지했다.

운영 Runtime·V7 Bridge·전역 MCP 설정 2개의 SHA는 기존 기준과 일치했고, 운영 Root의 used_permits 18, operations 18, macros 24, processed 97, requests 0, permits 0도 같았다. 이는 확인 범위의 불변성이지 모든 운영 상태의 증명은 아니다. 원시 로그·Snapshot·Permit·Simulation 및 비공개 Runtime은 공개하지 않는다.
