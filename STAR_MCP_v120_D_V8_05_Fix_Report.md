# STAR-MCP v1.2.0 — D-V8-05 수정 및 보존 증빙 검증 보고서

- 작성일: 2026-12-02
- 판정: **D-V8-05 해소, 보존된 실제 실행의 B-6~B-8 조회 계약 합격. WP11 전체 완료는 B-9 종료 확인 때문에 보류.**
- 변경 전 Runtime HEAD: `bb8582946223ce1aa361e1c7fe15dc3bd793c48a`, `master`, clean.
- 수정 코드·전체 시험 개발 Commit: `4bce6debe5ac0a29261fb25deb4093399f59776b`.
- SDK PoC: `745839dcfa5965e1db4b844ee17f145e511136b5`, 별도 `wp14-sdk-poc`, clean, 변경·병합 없음.
- 운영 Server·Bridge V7·전역 및 사용자 MCP 설정의 SHA-256 4종은 시작과 종료에서 기존 기준과 일치.
- B-0~B-5 재실행, 재승인, 신규 Permit·실행 Request·Operation 생성 없음. Solver·설정 변경·저장·Computer Use 없음.

## 1. 원본 보존과 기준선

- 시험 Root: `C:\STARMCP\development\STAR_MCP_v120_bridge_v8_test`
- 제한 백업: `C:\STARMCP\development\private_validation\dv805_20261202`
- Windows ACL 상속을 제거하고 현재 작업 사용자와 SYSTEM에만 접근을 부여했다. 같은 사용자 권한 프로세스까지 격리하는 보안 경계라는 뜻은 아니다.
- 실행 증빙·Operation·승인 기록·소비 Permit·Request/Result·실행 이벤트·Macro Source·준비 보고서 등 **76개 파일**을 복사했다. 각 상대경로·바이트 수·SHA-256을 manifest에 기록하고 원본/사본 해시 일치를 확인했다.
- 변동 가능한 Heartbeat는 원래 Session/Root의 시점 증거로 별도 복사했다. 지속 갱신 파일을 불변 원본 manifest에 섞지 않았다.
- 검증 종료 시 원본 76개 및 백업 76개의 SHA-256은 모두 불변이었다. 실제 Receipt staging 파일은 Java가 실행 증빙 생성 후 삭제하는 설계이며, 보존된 것은 request-bound execution evidence다. Receipt 복원은 검증 계산일 뿐 원본 파일 재작성이나 Tool 응답 대체가 아니다.

| 기록 | 시작 | 검증 후 | 증가량 |
|---|---:|---:|---:|
| 실행 Request | 2 | 2 | 0 |
| Operation | 2 | 2 | 0 |
| 소비 Permit | 2 | 2 | 0 |
| 미소비 Permit | 0 | 0 | 0 |
| 미처리 Request | 0 | 0 | 0 |
| Approval record | 6 | 6 | 0 |
| Macro Source | 5 | 5 | 0 |
| 조회 Request | 24 | 24 | 0 |

계수가 기대 기준선과 달라지지 않았다. 임의 삭제·기록 정리·기준선 보정은 하지 않았다.

## 2. 원인 및 최소 변경

실제 `BridgeLiveProbeV8.writeExecutionEvidence`는 다음 순서로 기록한다.

1. Request/Macro/Session/Simulation 등 기본 헤더와 V8 Source SHA·실행 시각 prefix.
2. `macro_BEGIN`, `macro_OUTPUT_B64`, `macro_COMPLETE` 또는 `macro_FAILED`.
3. receipt/output 행·bytes·SHA와 완전성 trailer.

기존 `_parse_evidence`는 `page.receipt_rows == 0`인 동안에만 모든 메타데이터를 받아 B-4의 15행, B-5의 381행 trailer를 SOURCE_CORRUPT로 거부했다.

| 변경 파일 | 내용 |
|---|---|
| `runtime/star_macro_output.py` | HEADER/BODY/TRAILER 상태 구분. 후행 V8 완전성 메타데이터는 terminal 뒤에서만 허용. 본문 중간 metadata, trailer 뒤 본문, 뒤늦은 identity header, 중복·충돌·알 수 없는 행 거부. V8 필수 prefix/trailer, schema, BEGIN/terminal 순서 및 기존 receipt/output hashes·counts 검증 |
| `runtime/star_lifecycle.py` | V8 판정에 기존 output parser·receipt validator를 재사용해 구조·UTF-8·필수 필드와 완전성 판정 불일치 방지. output이 lifecycle 상수를 import하므로 함수 실행 시점의 지연 import로 초기화 순환을 피함. V7 분기는 기존 유지 |
| `tests/test_d_v8_05_output.py` | 신규 9개 시험, producer-order fixture·손상/결합/형식 거부·실제 Java writer 교차 언어 시험 |
| `tests/javastub/V8WriterHarness.java` | 격리 stub Simulation에서 reflection으로 실제 private Java writer만 호출. Bridge 시작·timer·Macro 실행·실제 STAR 연결 없음 |
| `tests/test_wp07_output_core.py` | 공개 가능한 독립 시험 2개 추가: 소규모/367행 두 limit 전체 조회 및 corrupt evidence의 raw receipt 자동 fallback 금지 |

Java Bridge 소스, 실행/승인 정책, Tool 이름·Schema·노출 수, 파일 8 MiB 한도, 행당 2,000자 및 응답 크기 한도는 변경하지 않았다.

### 선행 메타데이터 형식 호환

기존 WP11 합성 fixture는 완전성 필드를 전부 prefix에 배치했다. 실제 V8의 현재 writer 형식은 아니지만 기존 Python 판독 계약과 회귀 fixture의 하위 호환을 위해 **완전한 메타데이터 선행 블록**만 유지한다. 일부를 앞에 두고 나머지를 뒤에 두는 혼합 형식은 거부한다. 위치 제한을 무조건 제거하지 않았다.

V7 판독은 기존 한도와 불완전 판정을 유지한다. V8 validation 실패를 V7 또는 UNBOUND raw receipt로 자동 fallback하지 않는다. FAILED는 완전한 실패 증빙일 수 있지만 실행 성공으로 승격하지 않는다. 누락·잘림·부정합은 성공 판정하지 않는다.

### 관련 판독부 검토

- Lifecycle은 원래 trailer를 받아 위치 차단은 없었으나 구조·decoded UTF-8·필수 필드 판정이 출력 판독과 달랐다. 이번 결함에 직접 연결된 V8 판정만 기존 helper로 일치시켰다.
- `macro_async._evidence`도 trailer를 받아 같은 위치 결함은 없다. 요약 출력은 기존 25행 제한을 유지하며 전체 Pagination을 대신하지 않는다. V8 독립 검증은 lifecycle evidence COMPLETE를 요구하는 기존 gate를 유지한다. 이 모듈은 수정하지 않았다.

## 3. 수정 전후 재현 및 회귀

| 검증 | 실제 결과 |
|---|---|
| 최종 신규 producer 시험을 변경 전 Git snapshot에 적용 | 9개 실행, 실패 subtest 12건, 종료 코드 1. 실제 Java writer 출력도 `unexpected evidence line 15` 재현 |
| 공개 독립 시험을 변경 전 snapshot에 적용 | 9개 실행(기존 7+신규 2), 소규모/367행 subtest 2건 실패, 종료 코드 1 |
| 수정 후 producer 시험 | 9/9 OK, 종료 코드 0 |
| 첫 전체 회귀 | 기존 303+신규 9 = 312/312 OK, 종료 코드 0 |
| 최종 전체 회귀 | 기존 303+신규 11 = **314/314 OK**, 종료 코드 **0**, 공식 `tests/run_tests.ps1`, 162.506초 |
| Pylance | 파일 미등록 오류로 미검증. Python 실행/시험 결과로 Pylance 검증을 대체하지 않음 |
| SDK PoC | 271/271은 직전 결과. 코드 미변경, 재실행·병합 없음 |
| 공개 독립 core 시험 | 15/15 OK, 종료 코드 0. 공개 브랜치가 기존 V7 판독본이므로 직접 필요한 일반화 V8 판독 계약·fixture를 함께 반영 |

시험은 실제 STAR가 아닌 임시 Root/Mock/stub Java로만 수행했다. 실제 writer source를 컴파일하여 private writer를 호출했고 생성 파일을 Python output/Lifecycle로 검증했다. 이는 writer 교차 언어 계약 시험이며 실제 STAR API/GUI 재실행은 아니다.

정상 후행 형식, 1행/367행/369레코드, 동일 snapshot 페이지 연결, 중복/충돌·본문 중간 metadata, 필수 필드 누락, SHA·행·bytes 부정합, Base64/UTF-8 오류, COMPLETE 누락·FAILED·잘림, Request/Macro/Session/Simulation/Source 결합, V7 및 Tool 계약, Lifecycle 일관성을 검증했다.

회귀의 원인 미확인 간헐 실패는 재발하지 않았다. verbose 실패 이름·traceback과 종료 코드는 제한 폴더에 보존했다. 초기 harness 구성에서는 V7 stub 의존 누락, Simulation 표본 불일치, `macro_id`를 payload로 분류한 fixture 오류가 있었으며 시험/harness만 수정했다. archived baseline runner의 requirements 파일 누락은 원래 환경 preflight를 통과한 같은 Python/JDK로 unittest를 직접 실행해 해결했다. 이 준비 오류를 제품 오류나 전체 회귀 실패로 혼동하지 않는다.

## 4. 보존된 실제 실행의 B-6 MCP 검증

- 원본 Root에는 접근하는 실행기를 추가하지 않았다. 제한 복사 Root에서 자체 통신 Runtime을 `--bridge-dir`만 지정해 시작했다. `--allow-macro-execution`·`--allow-stop` 없음, Tool **31개**, 승인·stop Tool 미노출.
- archived Session·Source·Request ID는 그대로 복사했고 Root digest를 사본 경로에 맞게 바꾸거나 위조하지 않았다. 출력/실행 조회 계약은 과거 Operation에 결합하며 live Root 일치를 요구하지 않아 별도 사본 조회가 가능했다.
- 사본 Heartbeat는 원래 Root의 Session 증거일 뿐 현재 온라인 Bridge라고 주장하지 않는다. `star_bridge_status`/ping 등 실제 Bridge 접근 Tool은 호출하지 않았다.
- 실제 `initialize`, `tools/list`, `tools/call` JSON-RPC를 subprocess stdin/stdout으로 전송·수신했다. 전체 request/response wire와 페이지별 반환 JSON 및 Lifecycle JSON을 제한 폴더에 보존했다. 직접 계산 결과를 Tool 응답으로 재구성하지 않았다.
- MCP는 stdin EOF로 종료했으며 종료 코드 0이다. 생성되는 진단/audit 로그는 사본에만 기록된다.

| 항목 | B-4 | B-5 |
|---|---:|---:|
| 데이터 출력행 | 1 | 367 (Region 45, Boundary 321, SUMMARY 1) |
| BEGIN / COMPLETE / FAILED | 1 / 1 / 0 | 1 / 1 / 0 |
| 조회 레코드 | 3 | 369 |
| 복원 Receipt 행(헤더 6 포함) | 9 | 375 |
| 복원 Receipt bytes | 280 | 41,660 |
| 출력 bytes(구분자 추가 없음) | 13 | 27,391 |
| limit=200 반환 개수 | 3 | 200, 169 |
| limit=50 반환 개수 | 3 | 50×7, 19 |

B-4 데이터는 `B4|regions=45`, B-5 마지막 데이터는 `SUMMARY|regions=45|boundaries=321`다.

모든 페이지에서 source=execution_evidence, source_binding_verified=true, complete_output_available=true, filter=null, 첫 snapshot_id 유지, next_offset 순회, 마지막 has_more=false를 확인했다. SNAPSHOT_CHANGED·행 잘림·페이지 간 누락·중복은 0건이다. limit 200과 50의 전체 연결 레코드가 동일하고 실제 원문을 Base64/UTF-8로 복원한 행과 정확히 일치한다. 페이지 수는 기대 상수가 아니라 실제 반환값이다.

검증 구분: 직접 Python 함수 PASS / 실제 MCP protocol Tool 호출 PASS / 수정된 출력 Tool의 실제 Copilot 경유 사용 **미수행**.

## 5. B-7 및 B-8

- Request ID는 승인 기록·Operation·Request/Result·증빙의 실제 필드를 대조했다.
- Macro ID·Session·Simulation·Source SHA는 각 파일에 존재하는 필드와 Macro Source 실제 SHA를 대조했다.
- Receipt/output SHA와 행·bytes는 원문 복원 및 실제 페이지 연결 결과와 일치했다.
- 소비 Permit의 실제 필드는 macro_id, sha256, started_ms, simulation, expires_ms, approval이다. 존재하지 않는 Request ID·Root digest를 검증했다고 주장하지 않았다.
- 원래 Session의 Root digest는 보존 Heartbeat와 원래 Root 정규화/SHA 계산으로 확인했다.
- 실제 `star_get_macro_execution`의 **최상위 응답 필드**를 기록했다. nested lifecycle 객체에는 이 상태 축이 없으므로 거기서 읽어 실패했던 로컬 harness를 수정해 재검증했다.

| 상태 축 | B-4 | B-5 |
|---|---|---|
| approval_state | APPROVED | APPROVED |
| permit_state | CONSUMED | CONSUMED |
| execution_state | COMPLETED | COMPLETED |
| evidence_state | COMPLETE | COMPLETE |
| verification_state | NOT_VERIFIED | NOT_VERIFIED |

새 Macro 실행 없이 과거 실제 실행 기록의 조회·결합 계약을 충족했다. 독립 모델 검증은 하지 않았으며 NOT_VERIFIED를 VERIFIED로 승격하지 않았다.

## 6. B-9 및 최종 gate

읽기 전용 프로세스 조사에서 시험 userdir를 사용하는 실행 체인 PID 17964(cmd) → 21300(starccm+) → 28096(cmd) → 27804(python)를 확인했다. 시작 시각은 모두 2026-12-01 14:53:16(로컬 관측)이며 전체 명령줄·Parent PID는 제한 폴더에만 보존한다. 시험 Root property와 전용 userdir로 운영 Root/V7과 구분했다.

python 프로세스에는 Main Window handle이 있었다. 사용자가 시험 창을 확인하여 저장 없이 정상 종료했다고 보고했지만, 이후에도 동일 시험 프로세스 4개와 Heartbeat 내용·수정시각 증가를 확인했다. 사용자 보고를 프로세스 종료 증거로 대체하지 않았다.

숨은/남은 Client 창, 닫기 절차 미완료, embedded session 수명 등은 원인 후보일 뿐 확정하지 않았다. 시험 창이 확실히 식별되는 경우에만 사용자가 STAR의 정상 Exit 및 저장 안 함 절차를 수행하고 프로세스·Heartbeat 소멸을 재확인하는 것이 안전하다. 식별 불확실 시 추가 조작하지 않는다. 프로세스 강제 종료·GUI 조작·Bridge stop 명령은 수행하지 않았다.

**재확인(2026-12-02 09:27, 사용자 정상 종료 응답 이후, 읽기 전용):**

- 동일 체인 PID 17964 → 21300 → 28096 → 27804가 모두 살아 있었다. 27804에는 Main Window가 있고 응답 중이며, 그 아래에 STAR server 체인(cmd → python → star-ccm+)도 남아 있다.
- 시험 Root Heartbeat는 10초 간격 두 표본에서 갱신됐고(age 1초) status=RUNNING이다.
- 시험 userdir·시험 Root property를 쓰는 `starccm+.exe`는 PID 21300 하나다. 운영 STAR는 2026-11-25에 시작된 별도 체인(`starccmw.exe` → python → server)이며, `-nbuserdir`와 시험 Root property가 없고 운영 Bridge Heartbeat를 갱신한다.
- **새 원인 후보:** 운영 STAR 창과 시험 STAR 창의 창 제목이 완전히 같다(같은 Simulation 사본 이름 + 제품명). 사용자가 닫은 창이 시험 창이 아니었거나, 종료 확인 대화상자가 남아 있을 가능성이 있다. 둘 다 확정하지 않았다. 운영 체인도 여전히 살아 있어 운영 창이 닫히지는 않은 것으로 보인다.
- 안전한 종료 방법: 작업 표시줄의 같은 제목 창 두 개 중 시험 창을 PID 27804(작업 관리자 "세부 정보"의 python.exe, 명령줄에 시험 userdir 포함)로 확인한 뒤 그 창에서만 File > Exit와 저장 안 함을 선택한다. 이후 PID 21300 체인과 시험 Heartbeat 갱신이 멈췄는지 다시 확인한다. 식별이 불확실하면 조작하지 않는다.
- 결과: **B-9 STAR 종료 미확인 유지.**

시험 Workspace는 단계 A 설정으로 원복돼 실행/stop/승인 Timeout override가 없으며 실제 시험 MCP는 중지 상태다. 격리 검증 MCP도 EOF 종료했다. 미소비 Permit·미처리 Request는 0이다. **STAR 측 종료 확인은 여전히 미완료**다.

- WP11 연결/Inspection Pagination, Copilot 승인 안전성, 실제 실행/Permit 소비, 대형 Receipt, 수정 후 MCP 전체 Pagination, 결합 및 Lifecycle: 확인.
- WP11 전체 완료: **보류**, 필수 B-9 STAR 종료 미완료. 수정된 출력 Tool의 실제 Copilot 사용은 별도 미수행으로 남기며 MCP harness 결과와 혼동하지 않는다.
- D-WP2-02 현재 자체 통신 실행 안전성 gate: **충족**. 과거 WP2 원인 미확정·실제 Client 늦은 승인 미검증은 별도 유지.
- WP12/WP9 구현 착수: **보류**. WP11 최종 gate 이후 WP12 → WP9 → WP10 우선 검토. 이번에는 어느 것도 선행 구현하지 않았다.
- D-V8-04 Boundary 상세 경고 개선은 WP12, SDK CONDITIONAL GO/별도 브랜치, WP21-A 실제 GUI Root/digest 완료, WP21 설치 연계 미착수 및 PHASE 4 WP20~28 전체 계획 유지.
- B-0~B-5를 반복하거나 새 실제 Macro를 실행할 필요는 현재 확인되지 않았다.
