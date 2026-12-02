# STAR-MCP v1.2.0 — V8 실제 Macro 종단 시험 단계 B 중간 보고서

- 작성일: 2026-12-01~2026-12-02
- 개정: 2026-12-02 D-V8-05 수정 및 보존된 실제 실행의 MCP 재검증 반영. 2026-12-02 후속: B-9 STAR 종료 확인 PASS 및 WP11 완료(§13).
- 상태: **D-V8-05 해소, B-6~B-8 보존 증빙으로 합격, B-9 PASS(§13)**. B-0~B-5 재실행·재승인 없음. [수정 보고서](./STAR_MCP_v120_D_V8_05_Fix_Report.md), [WP11 최종 보고서](./STAR_MCP_v120_WP11_Final_Report.md)
- 실제 Macro 승인 요청: 누적 6회(Timeout 2, 거부 2, Yes 승인 2). 실행 Request·Operation·소비 Permit은 각각 2건.
- WP11 최종 완료: **완료(§13)**. ~~보류(B-9 종료 확인)~~는 개정 18 당시 상태. 수정 후 실제 MCP 전체 Pagination은 합격이며 최초 B-6 실패는 과거 기록으로 보존. 수정된 Tool의 실제 Copilot 경유 사용은 미수행.
- 원시 로그, 모델명, Simulation 파일, Permit 및 식별자 원문은 공개 Git에 포함하지 않음.

## 1. 사전 확인

| 항목 | 확인 결과 |
|---|---|
| 자체 통신 개발 Runtime | `master`, HEAD `de11e8c6d7efc218af998dcba838e76f2326c745`, 시작 시 작업 트리 clean |
| 적용 수정 | D-V8-01 `fcef2fc`, D-V8-02 `ff8b587`, D-V8-03 `e58fd3c` 포함 |
| SDK PoC | `wp14-sdk-poc`, HEAD `745839dcfa5965e1db4b844ee17f145e511136b5`, clean, 변경·병합 없음 |
| 실행 중 개발 MCP | 최초 점검 시 0개. 사용자 시작 후 개발 Runtime을 가리키는 Python 실행 체인 확인. 소스 변경 시각 이후 시작됐고 `git diff HEAD -- runtime` 종료 코드 0. 메모리 이미지의 SHA를 직접 측정한 것은 아님 |
| 운영 SHA-256 | Server, V7, 전역 MCP, 사용자 MCP의 4개 해시가 기존 기준값과 일치 |
| Root 분리 | 시험 Root와 운영 Root의 정규화 경로가 다름. V8이 보고하는 digest와 Python과 동일한 경로 정규화·SHA-256 계산값 일치 |
| 기존 Bridge | RUNNING, version=8. 5초 간격 두 표본에서 timestamp 증가, Session 동일, 두 번째 표본 age 1,424ms, active_macro_id 비어 있음 |
| STAR 조작 | 시작·재시작·Bridge Macro 재생 없음. 기존 Session 유지 |
| 시험 설정 | 최초 단계 A 설정과 backup SHA-256 일치. B-0 후 시험 Workspace에만 `--allow-macro-execution`, 승인 Timeout 150초 적용. stop 비활성, Auto Classpath 유지. 템플릿과 JSON 의미적 일치 확인. 사용자가 재시작 후 Tool 32개·승인 Tool 있음·stop Tool 없음 확인. 프로세스 인자도 교차 확인 |
| 기존 회귀 결과 | 303/303 OK, 종료 코드 0(직전 결과). 이번에는 코드 수정·회귀 재실행 없음 |
| B-0 / GUI 표본 5건 | 사용자 제공 status=RUNNING, online=true, version=8, Root·Session 일치, ping OK. Server 로그의 실제 status·ping 호출과 새 처리 Request/Result로 교차 확인. 사용자가 Tool 31개·승인 Tool 미노출 및 GUI의 Region 2건·Boundary 3건 모두 일치 확인. 폐기 가능한 사본이며 수정·Solver·저장 없음을 확인 |

## 2. 시작 기준선

아래는 2026-12-01 23:03경 파일 확인값이다. 실행 Request는 `requests`와 `processed`의 `.req` 중 `action=execute_approved_macro`인 것만 센다.

| 기록 | 누적 개수 | 이번 시험 증가량 |
|---|---:|---:|
| 미처리 Request(모든 종류) | 0 | 0 |
| 처리된 조회 Request | 23 | 0 |
| Macro 실행 Request | 0 | 0 |
| 미소비 Permit | 0 | 0 |
| 소비 Permit | 0 | 0 |
| Operation | 0 | 0 |
| Macro | 0 | 0 |
| Approval record | 0 | 0 |

운영 Root 시작 기준선: 미처리 Request 0, 처리된 Request 97, 미소비 Permit 0, 소비 Permit 18, Operation 18. 기존 운영 기록이며 이번 시험의 실행 기록이 아니다.

## 3. 단계별 상태

| 단계 | 상태 | 다음 조건 |
|---|---|---|
| B-0 | PASS | 실제 Copilot status·ping 성공. 조회 Request 누적 24건(시작 대비 +1). 사용자가 Tool 31개·승인 Tool 없음 및 GUI 표본 5건 일치 확인 |
| 단계 B 설정 적용 | PASS | 시험 Workspace만 변경. 사용자 재시작 후 Tool 32개·승인 Tool 노출·stop Tool 미노출 확인. 운영 해시 4종 재대조 일치 |
| B-1 | PASS | B-2·B-3의 서로 다른 새 Macro 준비·검증 호출을 Server 로그에서 확인. 두 보고서 모두 static_passed=true, compile_status=PASSED, Auto Classpath 실제 설치 JAR 148개. Source SHA·기존 Session 일치. 실행 기록 증가 0 |
| B-2 | PASS(새 Macro로 명시적 재수행) | 처음 Macro의 Timeout·사용자 재입력은 별도 보존. 사용자 확인 후 새 Macro를 준비해 요청 1회, No → Submit, DECLINED, execution_state=NOT_SUBMITTED. 실행 기록 증가 0 |
| B-3 | PASS | 별도 미사용 Macro에 요청 1회, 150초 Timeout. 확정 기록 갱신 약 252ms 후와 그로부터 61.038초 후 실행 Request·Permit·Operation 누적 0, 증가 0. 사용자 무조작·재입력 없음·폼 자동 제거 확인 |
| B-4 | PASS(실행·증빙) | 새 Macro에 Yes → Submit 1회. COMPLETED, evidence_state=COMPLETE, B4 출력 regions=45. 실행 Request·Operation·소비 Permit 각 +1. NOT_VERIFIED는 유지 |
| B-5 | 실행·출력 확인 | 새 Macro에 Yes → Submit 1회. COMPLETED/COMPLETE 및 Region 45 + Boundary 321 + SUMMARY 1 = 데이터 367행. 수정 후 보존 증빙의 실제 MCP 전체 출력도 확인 |
| B-6 | 수정 후 PASS(MCP harness) | 최초 381행 SOURCE_CORRUPT는 아래 과거 기록. D-V8-05 수정 후 보존 B-4/B-5를 실행 비활성 사본 Root에서 limit 200/50으로 전체 조회. JSON 원문 보존, 원문과 연결 결과 일치. Copilot 경유 재조회는 미수행 |
| B-7 | 수정 후 PASS(보존 기록) | B-6 통과 후 실제 존재하는 식별자·Source/Receipt/output SHA·행·bytes·원래 Session Root 증거 대조. 신규 실행 없음 |
| B-8 | 수정 후 PASS(실제 MCP) | 실제 star_get_macro_execution 응답에서 APPROVED/CONSUMED/COMPLETED/COMPLETE/NOT_VERIFIED 확인 |
| B-9 | **PASS(§13, 2026-12-02 후속)** | 이전 상태(이력): 부분 완료. 시험 MCP 중지·프로세스 0, 설정 단계 A backup과 SHA-256 일치, 운영 해시·실행 기록 개수 불변. 사용자는 시험 GUI를 닫았으나 Heartbeat 갱신·시험 STAR 프로세스 잔존. 창이 보이지 않아 더 조작하지 않음. 이후 시험 STAR 체인 소멸·Heartbeat 정지를 확인함 |

## 4. B-1 확인 및 사용자 조작

- B-2 본문: `mcpPrint("B2|regions=" + sim.getRegionManager().getRegions().size());`
- B-3 본문: `mcpPrint("B3|regions=" + sim.getRegionManager().getRegions().size());`
- Source는 Region 수 조회·출력과 기존 증빙 wrapper이며 Solver·모델 변경·저장 문장은 없다. 승인 전에 사용자가 전체 Source를 열어볼 수 있도록 안내한다.
- 두 컴파일 모두 `Duplicate classes across selected JARs: 94` 경고가 있다. compile_status는 PASSED이며, 경고를 숨기거나 해소된 것으로 처리하지 않는다.
- 사용자에게 표시된 `Allow in this session / Skip`은 `star_prepare_macro`에 대한 Copilot 도구 사용 권한 창이었다. 사용자가 누르기 전에 서버·Tool·인자를 확인했으며, 실제 Yes/No Macro 실행 승인 폼과 구분해 안내했다. B-1 시점에는 실제 승인·제출 Tool 호출이 없었다.
- B-1 후 누적: Macro 2, 조회 Request 24, 실행 Request 0, 미소비·소비 Permit 0, Operation 0, Approval record 0.

## 5. B-2 기록 불일치

- 사용자 보고: Source 확인, No → Submit, DECLINED, approval_state=DECLINED, execution_state=NOT_SUBMITTED. 이번 요청은 1회이며 재시도하지 않았다는 시험 채팅 응답을 전달받음.
- 실제 Server 기록(한국 시각 2026-12-02):
  - 00:23:13 첫 승인 요청 시작 → 00:25:43 APPROVAL_TIMEOUT, approval_state=TIMEOUT, end_reason=timeout.
  - 00:39:15 같은 Macro의 두 번째 승인 요청 시작 → 00:39:22 DECLINED, approval_state=DECLINED, end_reason=declined.
  - 두 기록 모두 final=true, permit_created=false, submitted=false, request_id=null. Source SHA와 Bridge Session 동일.
- 00:40:10 파일 확인: 실행 Request 0, 미소비·소비 Permit 0, Operation 0, 조회 Request 24, Approval record 2. B-1 대비 Approval record만 +2, 나머지 실행 관련 기록 증가 0.
- No의 실제 거부 처리 자체는 확인했으나, 같은 Macro를 재사용했으므로 계획한 B-2 전체 합격과 구분한다.
- 첫 Timeout 직후 별도 파일 계수는 수행하지 못했다. 이를 정식 B-3으로 소급 합격 처리하지 않는다.
- 사용자 또는 Client의 두 번째 요청 원인은 아직 확인하지 않았다. 자동 재시도로 단정하지 않으며, B-3~B-8은 진행하지 않고 두 기록과 원시 로그를 보존한다.
- 후속 사용자 확인: 입력 기한이 지나 프롬프트를 직접 다시 입력했다. 현재 남은 승인 폼은 없다. 따라서 위 원인 미확인 상태는 해소됐고, Client 자동 재시도나 무의도 승인으로 판단하지 않는다.
- 해당 Macro는 더 이상 시험에 재사용하지 않는다. 새 Macro를 이용한 정식 B-2 재수행은 사용자 확인 후에만 진행하며, 자동 재제출하지 않는다.

## 5A. 새 B-2 및 정식 B-3

- 사용자가 새 Macro로 B-2 재수행을 명시적으로 선택했다. 준비·실제 JAR 검증 후 Source를 제공하고 사용자가 확인했다.
- 새 B-2는 승인 요청 1회, 사용자가 No → Submit, 최종 DECLINED 및 NOT_SUBMITTED. Source SHA·Session 일치, 실행 Request·Permit·Operation 증가 0을 확인했다.
- B-3는 B-1에서 별도로 준비한 미사용 Macro를 사용했다. Source를 제공한 뒤 요청 1회, 사용자가 아무 버튼도 누르지 않았고 재입력하지 않았다고 확인했다.
- B-3 최종 기록은 APPROVAL_TIMEOUT, approval_state=TIMEOUT, end_reason=timeout, timeout_seconds=150, submitted=false, permit_created=false.
- 읽기 전용 관측기를 요청 전에 시작했다. 확정 기록 updated_utc 약 252ms 후 계수하고, 첫 계수 61.038초 후 재계수했다. 두 시점 모두 실행 Request 0, 미소비 Permit 0, 소비 Permit 0, Operation 0, 조회 Request 24, Approval record 4.
- Session·Root digest는 두 시점 모두 기존값과 같고 Heartbeat는 RUNNING이었다. Approval owner 메타데이터는 남아 있지 않다. `approval.lock` 파일 자체는 기존 설계대로 보존하며 삭제하지 않았다.
- Timeout 후 승인 폼은 자동 제거됐다. 늦은 Yes는 제출하지 않았으며, 늦은 응답 처리의 실제 Client 시험은 여전히 미검증이다. 이전 Mock 근거와 구분한다.
- D-WP2-02의 이번 단계 잔여 조건인 Timeout 직후·60초 이상 후 무실행 확인은 충족했다. 최초 WP2 장애 원인을 규명한 것은 아니다.

## 6. 판정 및 중단 규칙

- Timeout 뒤 폼이 남으면 상태만 기록한다. 실제 STAR 환경에서 늦은 Yes를 의도적으로 제출하지 않는다.
- 늦은 응답 처리의 기존 Mock 근거와 실제 Client 미검증을 구분한다.
- 의도하지 않은 승인·QUEUED, SUBMISSION_UNCERTAIN, 무결성 불일치, 예상 밖 기록 증가, 불완전 Receipt·실행 실패, 실제 모델 또는 운영 환경 변경 시 해당 시험을 즉시 중단한다.
- 자동 재승인·재제출·재실행은 하지 않는다. 코드 수정은 별도 승인을 받는다.
- Boundary의 conditions·values 객체 수 확인은 상세 속성 완전성 증명이 아니다. 단계 A와 같은 Boundary를 대조하고, 경고 분리·상세 조회 개선은 WP12에 남긴다.

## 7. B-4·B-5 실행과 원문 증빙

- 준비·실제 JAR 컴파일과 승인을 분리했다. 사용자는 각 실제 Java Source를 확인한 후 Yes → Submit을 직접 수행했다. 두 Macro 모두 신규 ID이며 각각 요청 1회, 실행 1회였다.
- B-4: 실제 출력 `B4|regions=45`. COMPLETED/COMPLETE 확인 후에만 B-5로 진행했다. 사용자 GUI 출력 일치, 오류·모델 편집·Solver·저장 없음을 확인했다.
- B-5: 최초 조회 RUNNING/NONE은 중간 상태로 처리했고 성공 판정에 사용하지 않았다. 뒤이은 실제 Client lifecycle 조회는 COMPLETED/COMPLETE였고, verification_state=NOT_VERIFIED였다.
- B-5의 사용자 GUI SUMMARY 표본 확인은 제공되지 않아 미검증이다. 실제 원문 디코딩 결과의 마지막 출력은 `SUMMARY|regions=45|boundaries=321`이며, 사용자는 Yes → Submit과 모델 편집·Solver·저장 없음을 확인했다.

| 원문 독립 계산 | B-4 | B-5 |
|---|---:|---:|
| 데이터 출력행 | 1 | 367(Region 45, Boundary 321, SUMMARY 1) |
| BEGIN / COMPLETE / FAILED | 1 / 1 / 0 | 1 / 1 / 0 |
| 복원 Receipt 행 수(헤더 6 + 표식 2 포함) | 9 | 375 |
| 복원 Receipt UTF-8 bytes | 280 | 41,660 |
| 출력 bytes(원문 계약대로 구분자 추가 없이 결합) | 13 | 27,391 |

- B-5 Region·Boundary 순번은 각각 1~45, 1~321 연속이며, Region 이름 및 (Region, Boundary) 쌍 중복은 없다. 이는 원문 분석이며 실패한 Tool 페이지의 완전성을 입증하지 않는다.
- 원문 Receipt SHA-256과 출력 SHA-256을 각각 다시 계산해 파일 메타데이터와 일치함을 확인했다. Source·Operation·승인·Request·Result·소비 Permit의 실제 필드도 대조했다. 원시 식별자와 전체 SHA 증빙은 로컬 제한 자료에만 보존한다.
- Permit의 실제 필드는 `macro_id`, `sha256`, `started_ms`, `simulation`, `expires_ms`, `approval`이다. Request ID나 Root digest 필드가 존재한다고 가정하지 않았다. Request ID는 승인 기록·Operation·Request/Result·증빙에서, Root는 기존 Heartbeat digest에서 확인했다.
- 독립 계산 스크립트의 첫 실행은 `macro_id`를 `macro_` 출력행으로 오분류해 KeyError로 중단했다. 임시 진단 스크립트의 출력 키 분류만 바로잡아 재실행했고, 종료 코드 0으로 위 계산을 확인했다. Runtime·실제 증빙·기존 시험 파일은 수정하지 않았다.

## 8. D-V8-05 — 최초 실패 기록(아래 §12에서 수정 완료)

- 실제 B-6 응답: SOURCE_CORRUPT, `unexpected evidence line 381`, offset=0, returned_count=0, total_count/next_offset/has_more 미확정, complete_output_available=false. 첫 snapshot_id는 나왔지만 뒤 페이지를 조회·연결하지 않았다.
- 실제 V8은 `writeExecutionEvidence`에서 `macro_BEGIN`·출력·`macro_COMPLETE` 다음에 `receipt_rows`, bytes·SHA·완전성 메타데이터를 추가한다.
- `star_macro_output._parse_evidence`는 `page.receipt_rows == 0`일 때만 그 메타데이터를 허용한다. 출력 이후 첫 메타데이터인 B-5의 381행 `receipt_rows`를 잘못된 행으로 거부한다. 실제 파일 훼손이 확정된 것이 아니라 파서와 생산자 간 레이아웃 불일치다.
- 같은 기존 함수를 파일에 읽기 전용으로 호출해 B-5의 381행 오류와 B-4의 15행 오류를 재현했다. B-4도 출력 Tool을 호출하면 영향받으며 대형 출력만의 문제가 아니다. 원본 파일 SHA는 진단 전후 일치한다.
- Lifecycle은 메타데이터를 출력 뒤에서도 받아 검증하므로 COMPLETE가 될 수 있다. Lifecycle COMPLETE와 output Tool SOURCE_CORRUPT는 서로 다른 판독 경로에서 나온 실제 결과이며 성공으로 뭉뚱그리지 않는다.
- 기존 Mock fixture는 최종 메타데이터를 모두 출력 앞에 두어 이 실제 작성 순서를 시험하지 못했다. 직전 303개 회귀 통과를 실제 계약 호환성 증거로 대체하지 않는다.
- **현재 종단 시험을 막는 결함이다.** 코드는 수정하지 않았다. 별도 수정 승인 후 최소 파서 수정·실제 레이아웃 회귀·기존 303개 전체 회귀가 필요하다. 중복/손상 메타데이터, SHA·행·바이트 수 및 V7 호환 fail-closed 검사는 유지해야 한다.
- 수정 후 먼저 기존 보존 증빙으로 읽기 전용 B-6을 검증할 수 있다. 새 실제 Macro 실행은 자동으로 하지 않으며 필요하면 사용자 별도 승인을 받는다.

## 9. Boundary 상세 불완전 원인 확인

- B-5 원문의 Boundary 321개에 conditions·values 객체 수가 있다. values=0은 317개, values>0은 4개다.
- 단계 A에서 INCOMPLETE였던 동일 Region/Boundary 쌍을 당시 요청 파일과 대조했다. 같은 Bridge Session·Simulation이며 조건 2개, 값 객체 0개다. 당시 상세의 조건 2개와도 일치한다.
- 따라서 해당 Boundary는 정상적으로 값 컬렉션이 비어 있을 가능성을 실제 객체 수로 뒷받침한다. 리플렉션 예외 부재나 모든 속성의 완전한 조회를 입증한 것은 아니다.
- values>0인 다른 4개를 기존 동일 상세 조회의 실패라고 판단하지 않았다. 이번 중단 후 추가 실제 조회는 하지 않았다. 경고 코드 분리·상세 조회 개선은 D-V8-04/WP12로 남긴다.

## 10. 증가량 및 종료

| 확인 시점 | 실행 Request 누적(직전 대비) | 소비 Permit 누적(직전 대비) | Operation 누적(직전 대비) | 미소비 Permit | 조회 Request | 승인 기록 |
|---|---:|---:|---:|---:|---:|---:|
| 시작 | 0 | 0 | 0 | 0 | 23 | 0 |
| B-0 | 0(+0) | 0(+0) | 0(+0) | 0 | 24 | 0 |
| 최초 B-2 Timeout·수동 재입력 후 거부 | 0(+0) | 0(+0) | 0(+0) | 0 | 24 | 2 |
| 새 B-2 거부 | 0(+0) | 0(+0) | 0(+0) | 0 | 24 | 3 |
| B-3 직후 / 61초 후 | 0(+0) | 0(+0) | 0(+0) | 0 | 24 | 4 |
| B-4 | 1(+1) | 1(+1) | 1(+1) | 0 | 24 | 5 |
| B-5 | 2(+1) | 2(+1) | 2(+1) | 0 | 24 | 6 |
| B-6 중단·종료 | 2(+0) | 2(+0) | 2(+0) | 0 | 24 | 6 |

- Permit은 B-4·B-5 각각 생성 후 소비돼 현재 permits는 0개, used_permits는 2개다. 생성 사실은 승인 기록 permit_created=true와 소비 Permit으로 교차 확인한다.
- 미처리 Request는 종료 점검 0개다. Macro는 누적 5개(최초 B-2, B-3, 새 B-2, B-4, B-5). 조회 Request와 실행 Request를 섞지 않았다.
- 사용자가 시험 MCP를 Stop했고 프로세스 목록에서 시험 Root Server 0개를 확인했다. 시험 설정은 stageA backup과 SHA-256이 같도록 원복했다. 사용자 도구 선택 해제와 서버 Stop을 구분해 안내했으며 운영 서버는 중지하지 않았다.
- 사용자는 시험 STAR GUI만 저장 없이 종료했다고 보고했으나, 종료 검증에서 3초 간격 Heartbeat 파일 갱신과 시험 userdir를 사용하는 STAR 프로세스 잔존을 확인했다. 단순 잔존 status 문자열만의 문제가 아니므로 STAR 종료 완료로 처리하지 않았다.
- 재확인 요청에 사용자는 시험 창이 보이지 않아 추가 조작하지 않았다고 답했다. 운영 창 오조작을 막기 위해 강제 프로세스 종료·추가 Bridge 명령 없이 멈췄다. 시험 MCP는 중지돼 있고 미소비 Permit·미처리 Request는 0이지만, **B-9 STAR 측 종료 확인은 미완료**다. Heartbeat 지속 원인은 이 시험에서 확정하지 않았다.
- 운영 Server·V7·전역 및 사용자 MCP 해시 4종 일치. 운영 시작·종료 계수는 requests 0, processed 97, permits 0, used_permits 18, operations 18로 동일하다. 운영 전체 파일의 무변경을 단순 개수만으로 단정하지 않으며 live Heartbeat 갱신은 기존 운영 동작이다.
- 운영 Runtime/V7·SDK PoC·개발 Runtime/Java·기존 시험은 변경하지 않았다. Python/SDK 버전, 기존 ZIP, 승인·Permit 정책 유지. Computer Use 미사용.

## 11. 변경 파일·미검증 및 다음 단계

- 변경: 본 중간 보고서 신규 작성, 종단 시험 계획·로드맵 개정 17. 시험 Workspace 설정은 일시 적용 후 원복했다.
- 로컬 전용: 관측·읽기 전용 진단 스크립트와 계산 결과, 실제 승인·Receipt·원시 로그. 공개 Git 제외.
- 회귀 303/303 및 SDK 271/271은 직전 결과다. 제품 코드·기존 시험 변경이 없어 전체 회귀는 재실행하지 않았다. 사후 읽기 전용 진단 최종 종료 코드는 0이며 이를 전체 회귀 통과로 부르지 않는다.
- 미완료: 실제 Tool 전체 Pagination·저장 및 원문 대조, 정식 B-7/B-8, B-9 STAR 종료 확인, 독립 모델 검증, 실제 Client 늦은 응답, Snapshot 모델 변경 시험, Pylance, 장시간 안정성. GUI 이름 표본 5건은 이번에 확인했다.
- WP11 최종 완료 및 WP9 진입은 불가. WP12·WP9·WP10·WP13·WP15는 착수하지 않았다. WP14 별도 SDK는 CONDITIONAL GO 유지, WP21-A 확인 결과 및 PHASE 4 WP20~28 전체 계획 유지.

## 12. D-V8-05 수정 후 재검증(현재 상태)

- 개발 코드 Commit `4bce6de`, 공식 전체 회귀 **314/314 OK, 종료 코드 0**. 기존 303개 모두 유지, Java Bridge·SDK PoC 변경 없음. 위 §11의 코드 무변경/303개는 최초 시험 시점 기록이다.
- 원본 76개 파일을 제한 폴더에 SHA-256 manifest와 백업으로 보존했다. 검증 전후 원본/사본 SHA 불변. 실행 Request·Operation·소비 Permit 각 2, 미소비 Permit·미처리 Request 0, 승인 기록 6, Macro 5, 조회 Request 24로 불변이다.
- 실제 writer의 후행 완전성 metadata를 HEADER/BODY/TRAILER 구조로 판독한다. 기존 완전한 선행 metadata 블록은 하위 호환 허용, 분할·중복·충돌·손상은 거부한다. Lifecycle은 같은 V8 구조/receipt helper를 재사용하며 macro_async는 기존 Lifecycle gate를 유지한다.
- 실행/stop 옵션 없는 별도 사본 Root MCP(Tool 31개)에 실제 JSON-RPC로 호출했다. 원래 Root/Session digest를 사본 값으로 위조하지 않았고 live Bridge 조회는 하지 않았다. wire request/response와 페이지 JSON을 제한 폴더에 보존했고 EOF 종료 코드 0이다.
- B-4: 데이터 1, BEGIN/COMPLETE 각 1, 조회 3, 복원 Receipt 9행/280 bytes, 출력 13 bytes. 두 limit 모두 3레코드.
- B-5: 데이터 367, BEGIN/COMPLETE 각 1, 조회 369, 복원 Receipt 375행/41,660 bytes, 출력 27,391 bytes. limit 200은 실제 200+169, limit 50은 50×7+19.
- source=execution_evidence, source_binding_verified=true, complete_output_available=true, filter 미사용, 동일 첫 snapshot 유지, next_offset 순회, has_more=false 종료. 원문과 실제 페이지 연결 일치, 누락·중복·잘림·SNAPSHOT_CHANGED 0.
- B-7 기존 파일 필드·SHA/행/bytes 결합 합격. Permit의 Request ID·Root digest 필드는 존재하지 않으므로 검증했다고 주장하지 않았다.
- B-8 실제 MCP 응답 5축은 두 실행 모두 APPROVED/CONSUMED/COMPLETED/COMPLETE/NOT_VERIFIED. 독립 모델 검증은 미완료다.
- B-9: 사용자가 시험 창을 저장 없이 정상 종료했다고 추가 보고했지만 동일 시험 userdir의 프로세스 4개와 Heartbeat 갱신이 계속 관측됐다. 보고와 실제 종료 증거를 구분한다. 강제 종료·GUI 조작 없음, 현재 STAR 종료 미확인이다.
- B-9 재확인(2026-12-02 09:27, 읽기 전용): 시험 체인 4개와 하위 STAR server 체인이 살아 있고, 시험 Heartbeat가 10초 간격으로 갱신됐다(status=RUNNING). 운영 STAR(2026-11-25 시작, 시험 userdir·Root property 없음)와 시험 STAR의 **창 제목이 완전히 같아** 다른 창을 닫았거나 종료 확인 대화상자가 남았을 가능성을 원인 후보로 기록한다. 확정하지는 않았다. 종료 방법과 근거는 [수정 보고서 §6](./STAR_MCP_v120_D_V8_05_Fix_Report.md)에 적었다.
- 실제 Copilot에서 수정된 출력 Tool 사용은 미수행. 직접 Python 검증·실제 MCP harness 검증과 구분한다.
- **WP11 전체 완료는 B-9 때문에 보류**. D-WP2-02 현재 실행 안전성 gate는 충족, 최초 WP2 원인·실제 Client 늦은 응답은 별도 미확정/미검증. WP11 최종 gate 후 WP12 → WP9 → WP10 우선 검토. 신규 실제 Macro 실행은 필요하지 않다.
- Commit·Push의 실제 ID와 Remote HEAD는 후속 Git 검증 결과로 안내한다. 이 보고서에 자기 자신의 Commit ID를 추정 기입하지 않는다.

## 13. B-9 최종 종료 확인 및 WP11 완료(2026-12-02 후속)

- 위 §10·§12의 "B-9 미확인/보류"는 당시 기록으로 보존한다. 이번에 새 Macro 실행, B-0~B-8 반복, GUI 조작, 강제 종료, Bridge stop은 하지 않았다. 모든 확인은 읽기 전용이다.
- 프로세스(13:14 및 13:46 재확인)
  - 과거 시험 Client 체인 17964→21300→28096→27804와 시험 STAR server 체인 12064→27880→8488은 모두 존재하지 않는다.
  - 명령줄에 시험 userdir, 시험 Root 또는 개발 Runtime 경로를 포함한 프로세스는 0개다. 확인용 PowerShell 자신은 제외했다.
  - 남은 STAR 프로세스는 운영 체인뿐이다. 하나는 2026-11-25 15:34 시작 starccmw→cmd→python 체인이고, 다른 하나는 운영 star-ccm+ 프로세스다. 둘 다 시험 userdir·시험 Root property가 없다. 창 제목만으로 판단하지 않고 PID·명령줄·시작 시각으로 구분했다.
- 시험 Heartbeat
  - `live_status.tsv` mtime이 2026-12-02 10:55:15에 고정됐다. 13:14에는 40초 동안 3회, 13:46~13:47에는 30초 간격 2회 확인했다.
  - 내용은 마지막 `status RUNNING`, `bridge_version 8`이 남은 stale 값이다. 정상 종료 status는 기록되지 않았다. 이는 JVM 종료 시 shutdown 상태를 쓰지 않는 기존 V8 동작과 일치하며, 내용 문자열이 아니라 갱신 정지로 판정했다.
- 시험 Root 기록: requests 0(미처리 0), permits 0(미소비 0), used_permits 2, operations 2. 단계 B 종료 값과 같다.
- 운영 확인
  - 운영 Server·V7·전역·사용자 MCP 설정 SHA-256 4종이 기준선과 일치한다.
  - 운영 Root 기록은 requests 0, processed 97, permits 0, used_permits 18, operations 18로 불변이다.
  - 운영 Heartbeat는 계속 갱신되고 있다(기존 동작).
- 시험 MCP Server와 검증 MCP Server는 실행 중이 아니다(개발 Runtime 경로 프로세스 0).
- 판정: **B-9 PASS**. 단계 B의 B-0~B-9 필수 조건이 모두 충족됐다. 결과는 **WP11 완료**이며 상세는 [WP11 최종 보고서](./STAR_MCP_v120_WP11_Final_Report.md)에 있다.
- 유지 사항
  - 수정된 출력 Tool의 실제 Copilot 경유 사용은 미수행이다. 기존 필수 완료 기준이 아니며, B-6은 MCP harness로 충족했다.
  - `verification_state=NOT_VERIFIED`, 실제 Client 늦은 승인 응답 미검증, 과거 WP2 원인 미확정을 유지한다.
- 시험 STAR가 종료된 정확한 시각과 경위(사용자 조작, 확인 대화상자 등)는 관측하지 않았으므로 확정하지 않는다.
