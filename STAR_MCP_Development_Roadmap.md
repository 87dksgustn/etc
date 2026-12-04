# STAR-MCP 개발 로드맵 — v1.2 핵심 개선 / v1.3 범용 배포

- 작성일: 2026-11-27
- 현재 개정: **27 (2026-12-04)**. TEST D-1의 직접 WP9 경로는 승인 취소 후 별도 승인된 1회 재시도에서 실제 STAR 검증에 성공했다. 최초 성공과 D-2 자율 선택 성공은 아니다. TEST E/D-2는 안전한 목표 미확정으로 본 시험 미착수다. Solver/all 제외, D-WP12-01 보류, WP10 미착수 및 PHASE 4 계획을 유지한다.
- 근거 문서: [STAR_MCP_v120_Technical_Review.md](./STAR_MCP_v120_Technical_Review.md) (아래 문제 ID I-xx는 이 문서 §9 기준)
- 고정 전제: Python 3.14.3, MCP SDK 1.30.0, 전역 MCP Server 방식, Custom Agent 기본 미사용, 기존 승인·Permit 정책 유지(정책 변경 항목은 별도 사용자 결정 후 진행)
- 개발 원칙:
  - 최우선 목표는 자연어로 실제 CAE 설정 업무를 정확하고 빠르게 수행하고 사용자 개입을 줄이는 것이다. 첫 시도 성공률·정확도·전체 시간·Tool 호출·승인과 추가 개입을 측정한다.
  - 실제 업무를 막거나 오설정을 유발하는 문제를 우선하고, 위험도에 비례해 검증하며 이미 완료된 실제 시험은 불필요하게 반복하지 않는다.
  - 기존 인간 승인·Permit·Source SHA·Session 보호를 유지한다. 기능 자체의 종단 시험과 LLM의 자율 선택 시험을 분리한다. WP10은 실제 시험에서 여전히 필요한 산출물이 확인돼야 범위를 확정한다.
  - STAR 내부 조회·변경·검증은 MCP/Bridge/Java API와 필요한 승인된 동적 Macro로 수행한다. Computer Use는 시험 준비·정리, Chat, 허용된 승인 폼 및 사후 GUI 교차 검증으로 제한한다. GUI 결과를 MCP 성공으로 대체하지 않는다.
  - 사용자가 명시적으로 위임한 격리 폐기용 시험에서만 목적·대상·전체 코드·범위를 확인해 정상 승인·거절 경로를 이용한다. 위임과 사용자 직접 조작을 구별하고 Client의 승인 정책과 사용자의 취소를 존중한다. 운영·범위 밖 작업 및 전역 정책 변경은 별도 승인한다. 불확실한 실행 재시도와 비활성 stop의 Macro 우회는 금지한다.
  - 모든 개발은 사용자가 지정한 격리 개발 복사본에서 진행합니다.
  - 운영 반영은 v1.1.2 때와 같은 절차를 따릅니다: 차이 확인 → 미해결 요청 0 확인 → 백업 → 반영 → SHA 확인 → 사용자가 VS Code 재시작 → 사후 검증.
  - Stable과 v1.1.2 DEV ZIP은 보존합니다.
- 개정 이력:
  - 2026-12-04 개정 27: [Benchmark 04](./STAR_MCP_v120_CAE_Usability_Benchmark_04.md). MCP 사전 조사에서 무차원 후보 세 개와 직접 참조를 확인했으나 안전한 목표와 파생 효과를 입증하지 못해 TEST E/D-2 본 시험은 시작하지 않았다. 설정 변경·WP9 자율 선택 성공으로 판정하지 않는다. 사용자 지침에 따라 STAR 내부 업무는 MCP로 수행하고 GUI는 별도 교차 검증에 한정한다. 기존 전체 회귀 369/369 인용, 코드 변경·재실행 없음.
  - 2026-12-04 개정 26: [Benchmark 03](./STAR_MCP_v120_CAE_Usability_Benchmark_03.md). 최초 승인 요청은 클라이언트 취소로 미실행; 사용자 승인으로 동일 Macro를 1회 재시도하고 명시적으로 위임받아 승인했다. 실행 전 계약·baseline, 실행 증빙 결합, 독립 Snapshot 및 7개 선언 속성 비교가 성공했고 사용자 GUI 확인도 일치했다. D-2 자율 선택은 미시험이다. 반복 precondition 및 API 탐색의 비용과 지원 범위 제외를 기록한다. TEST E 통합 후보는 실제 속성·의존성 확인과 별도 착수 승인이 필요하다.
  - 2026-12-04 개정 25: [WP9 업무 경로 연결 보고서](./STAR_MCP_v120_WP9_Workflow_Integration_Report.md). TEST D에서 서버가 Instructions와 도구 목록을 송신했으나 모델에 최종 전달된 목록과 지침은 미확인이다. 컴파일·baseline·제출 응답에 다음 입력을 연결하고, 대상 속성과 검증 요약을 서버에서 처리한다. 집중 36/36·전체 369/369 OK, 모두 종료 코드 0. TEST D-1은 직접 경로 명시 기능 시험, D-2는 이를 언급하지 않는 자연어 업무 시험이다. 둘 다 별도 착수 승인 전 실제 변경 금지.
  - 2026-12-04 개정 24: [Benchmark 02](./STAR_MCP_v120_CAE_Usability_Benchmark_02.md). 복합 Boundary 설정은 독립 Snapshot 및 사용자 GUI 값 일치. WP9 자율 선택과 자동 비교는 미수행이며 별도 harness 비교는 Copilot 성과가 아니다. 41 MCP 호출, API 탐색 14회, 저장 질문 1회, 승인 1회. WP10은 WP9 선택·완전 비교·불필요한 저장 질문 등의 실제 문제를 근거로 최소 범위를 검토하고 별도 승인 전 구현하지 않는다. 운영 확인 범위의 파일 SHA·Root 계수는 불변.
  - 2026-12-03 개정 23: [WP9 실사용 개선 보고서](./STAR_MCP_v120_WP9_Usability_Improvement_Report.md). 기존 Tool에 컴파일된 변경 Macro 직접 결합을 추가해 지원 속성은 별도 Readback Macro 없이 새 내장 Snapshot으로 독립 검증한다. 기존 두-Macro/V7 경로·승인/Permit/Source SHA/Session 보호는 유지한다. 명시적 속성 추가·삭제는 reader의 조건부 존재 규칙과 전후 method/mode guard로 확인한다. 집중 30/30, 전체 364/364 OK/0. 재검토에서 WP9 준비 Tool의 최상위 `oneOf`(일부 LLM Tool API 거부 위험)를 제거하고 dispatch 강제로 대체(`9d28c21`), 재검증 집중 72/72·전체 364/364 OK/0. 보존 TEST C의 5개 속성 변화 비교 재생은 실제 신규 종단 시험이 아니다. TEST D는 별도 승인 전 실제 변경 금지. WP10·WP13·WP15·SDK 병합 미진행, 기존 WP 번호와 PHASE 4 WP20~28 유지.
  - 2026-12-03 개정 22: CAE 업무 중심 원칙과 Benchmark 01 A/B/C 결과를 반영했다. A 조건부 합격, B·C 설정 합격, WP9 실제 종단 검증 미수행. C 방식 전환의 속성 추가·삭제는 현재 WP9 비교 한계이다. 개발본 Instructions만 개선하고 관련 74개 회귀 통과; 기존 347개 전체 회귀는 이전 결과다. TEST D 실제 변경은 별도 승인 전 미실행. PHASE 4 WP20~28 및 기존 WP 번호는 유지한다.
  - 2026-11-27 초판
  - 2026-11-27 개정 1: 아래 항목을 반영했습니다. 기존 WP 번호와 문제 ID는 그대로 유지합니다.
    - WP1을 1-A/1-B로 분리
    - WP3 탐색 구조, WP4 판정 구분, WP6 상태 분리
    - WP16(프로세스 간 동시 승인·중복 실행 보호, 신규 문제 ID I-20) 추가
    - WP8·WP9 한계 명시, WP11 배포 전 필수화, WP13 권장, WP14 PoC 위치
    - PHASE 구분, TEST 범위·상태(§9)
  - 2026-11-27 개정 2: §10 진행 상태 갱신(WP1-A 구현 완료, WP3 개발 완료)
  - 2026-11-27 개정 3: Tool 노출 수의 실행 옵션별 차이, WP3 explicit 22/auto 23 성공, TEST 7·8-1·8-2 대응 관계 정정. 이번 개정에서 CAE 시험은 재실행하지 않음.
  - 2026-11-27 개정 4: WP5 개발 완료(107개 OK), EOF 종료·비차단 stderr·프로세스별 로그·캐시 경쟁 수정, 개발 버전 단일 원천 반영.
  - 2026-11-27 개정 5: WP16 개발 완료(단계 gate 120개), WP5 개인정보 후속 포함 최종 누적 121개 OK/종료 코드 0. 운영 미반영.
  - 2026-11-27 개정 6: WP1-B 격리 Copilot 시험에서 약 180초 Client `-32001`과 Server Cancel을 확인. 과거 운영 장애의 당시 원인은 미확정으로 유지. `D-WP1B-01` 진단 시간 필드 수정 및 결과보고서 반영.
  - 2026-11-27 개정 7: WP2 개발·실제 Client 핵심 검증, 기본 300초 유지/명시적 150초 후보, 불확실 제출 기록 보존. 최초 실제 시험의 조건 위반과 보완 시험을 분리. 사용자가 별도로 허용한 WP5 cache 교체 경쟁 후속 포함 최종 161/161 OK/0.
    - 2026-11-27 개정 8: WP6 개발 완료(Mock Bridge 기준). 누적 209/209 OK/0. `approval_state`에 `NOT_APPROVED`를 추가했고, 기존 필드는 불변입니다. D-WP2-02 승인 UI 검증을 v1.2 실제 STAR 종단 시험의 필수 선행 항목으로 지정했습니다. WP2 최초 accepted/QUEUED 경위는 미확정으로 유지합니다. 신규 문제 D-WP6-01~04를 기록했습니다.
  - 2026-11-27 개정 9: 이번 개정에서는 실제 STAR 시험과 승인 UI 시험을 실행하지 않았습니다.
    - WP6 후속 보완(`69eae13`): 기록 부재를 `NOT_REQUESTED`/`NOT_SUBMITTED`의 증거로 쓰지 않습니다.
    - WP7 개발 완료(`442b5f8`, Mock Bridge 기준): 신규 Tool 1개. 노출 Tool 수는 31/32/33개입니다.
    - 누적 시험 250/250 OK, 종료 코드 0 (WP7 통합 22개 + 독립 core 7개).
    - D-WP6-01 잔여 범위를 WP11 필수 항목으로 지정했습니다.
    - D-WP6-05, D-WP7-01을 추가했습니다.
    - TEST 8-4/8-5는 미수행으로 표시했습니다.
    - WP11과 WP9의 순서는 검토 항목으로 기록했습니다.
  - 2026-12-01 개정 10: WP8·WP4 개발 및 별도 WP14 SDK PoC.
    - WP11 Bridge V8은 WP9의 **필수 선행 작업**이다. WP21 Root 외부화도 함께 설계하되 이번에는 구현하지 않는다.
    - WP11에서 Request Binding, Receipt Completeness, Row Completeness, Pagination Completeness를 분리한다. legacy splitlines(D-WP6-05), 판독 상한(D-WP7-01), wrapper 행당 2000자 및 원본 잘림 표식 부재를 함께 개선한다.
    - WP10은 `NO_SUBMISSION_TRACE_COMPLETE_SCAN`을 과거 미실행의 절대 증거로 사용하지 않는다.
    - WP14는 250개 기준 Commit의 별도 `wp14-sdk-poc` 브랜치에서 시작했다. 실제 Copilot UI 미검증으로 CONDITIONAL GO이며 기존 개발/운영에는 병합하지 않는다.
    - D-WP2-02 승인 UI 검증은 실제 STAR 종단 시험 전 필수, 150초는 현재 Client의 운영 후보일 뿐 운영 설정은 불변이다.
    - WP7 약 235 KiB 예시는 V7의 원본 크기 gate를 생략한 합성 fixture였다. 정상 V7 작성 결과라는 설명을 정정한다. 64 KiB 이하 원본도 헤더/접두사 추가로 사본이 판독 한도를 조금 넘을 수 있는 별도 경계 시험을 추가했다.
    - PHASE 4 WP20~28, 기존 TEST 상태/문제 ID 모두 유지.
  - 2026-12-01 개정 11: WP11·WP21-A의 개발 구현과 별도 WP14 SDK PoC 후속 검증을 반영했습니다.
    - WP11 V8 Bridge 및 request-bound evidence/pagination은 Mock Java/Bridge 기준 개발 검증 완료. 실제 STAR GUI 종단 검증은 미완료이며 WP9는 D-WP2-02 확인 전 착수하지 않습니다.
    - WP21-A Root externalization은 CLI/env resolver, V8 Java property 필수화 및 root digest 비교까지 구현했습니다. STAR GUI에서 JVM property가 전달되는지는 미검증입니다.
    - Runtime 전체 275/275, SDK PoC 전체 269/269 통과, 실제 종료 코드 0. 운영 파일/Bridge/전역 설정 불변.
    - V7 64 KiB legacy 불확실성과 V8 2,000자 단일 행 API 반환 한계를 분리해 기록했습니다. V7 대형 synthetic evidence를 V8 완전성으로 소급 판정하지 않습니다.
    - WP14 strict UTF-8 frame rejection 회귀를 추가했지만 실제 Copilot UI/Workspace 시험은 사용자 별도 승인 전까지 수행하지 않습니다. CONDITIONAL GO 및 별도 브랜치 유지.
  - 2026-12-01 개정 12: 별도 승인된 임시 Workspace에서 WP14 진단 전용 Copilot Boolean Yes 1건을 확인했습니다.
    - 초기 서버 오류는 fixture 표식 끝의 CRLF 때문에 발생했으며 임시 표식의 개행만 제거했습니다. `accept`/`true`가 관찰됐지만 진단 결과는 실행 승인·제출·Permit 생성 모두 false입니다.
    - 거부·취소·Timeout·progress와 실제 실행 Tool 경로는 미검증입니다. D-WP2-02 및 실제 STAR 종단 gate는 유지하며 최초 WP2의 경위는 미확정입니다. 기존 테스트 수치는 직전 회귀 결과입니다.
  - 2026-12-01 개정 13: V8 실제 연결을 위한 설치 기반 사전 검증을 완료했습니다.
    - 실제 설치 API JAR manifest `21.04.009`, `javac 25.0.1`로 V8 전체 소스를 컴파일했고 종료 코드 0, 경고·오류 없음입니다. 실행 파일 제품 표기는 `2606.0002 (Build 21.04.009)`로 확인했습니다.
    - 설치 런처의 `-jvmargs`/`-D` 처리 및 별도 Client userdir/ini 비사용 옵션을 확인했습니다. STAR 실행 파일·GUI·Bridge Macro는 실행하지 않았습니다.
    - 별도 시험 Root와 실행 비활성 Workspace MCP 연결 절차를 [사전 검증 보고서](./STAR_MCP_v120_V8_Connection_Preflight_Report.md)에 기록했습니다. 등록이나 운영 설정은 변경하지 않았습니다.
    - 기존 Root 5/5 및 격리 미연결 MCP subprocess 종료 코드 0. 전체 Runtime 275/275·SDK 269/269는 이전 회귀 결과입니다. 실제 GUI Root digest/heartbeat 및 D-WP2-02 gate는 남아 있습니다.
  - 2026-12-01 개정 14: WP11 실제 JAR 컴파일과 WP14 잔여 승인 UI 시험을 수행했습니다. 신규 기능 범위는 확대하지 않았습니다.
    - WP3 Auto Classpath(설치 JDK 25.0.1, 엔트리 148개, stub 0개)로 V8 전체와 대표 조회 wrapper 5종을 외부 컴파일했습니다. 모두 종료 코드 0/PASSED이며 Runtime은 변경하지 않았습니다. 외부 컴파일 성공은 STAR 내부 실행 성공이 아닙니다. [보고서](./STAR_MCP_v120_WP11_Actual_Compile_Report.md)
    - Root 전달: 런처 `-jvmargs`는 `value.split()`으로 공백을 분할하므로 **공백 경로를 전달할 수 없습니다**. JVM은 GUI Client 프로세스에만 적재되어 있으며 Server(`-s`)는 native입니다. Java/Python Root digest는 5개 경로 형식에서 일치했습니다. 실제 GUI 수신은 미검증입니다.
    - WP14 UI-2~UI-6을 사용자가 직접 조작했습니다(Computer Use 미사용).
      - accept/false, Esc→cancel, Chat Stop→`TOOL_CALL_CANCELLED`, 150초 `APPROVAL_TIMEOUT`이 모두 일치했고, 실행 기록은 0건이었습니다.
      - VS Code 폼에는 decline 버튼이 없습니다. Timeout 시 폼이 자동 제거되어 늦은 응답은 0건이었습니다.
      - SDK PoC 진단 기록을 보완(`90f878e`)했고 SDK 회귀는 271/271 OK/0입니다. [보고서](./STAR_MCP_v120_WP14_UI_Validation_Report.md)
    - D-WP2-02는 **부분 해결**입니다. SDK 진단 경로만 확인했고, 자체 통신 경로는 미확인입니다. [V8 종단 시험 계획](./STAR_MCP_v120_V8_EndToEnd_Test_Plan.md)을 작성했으며 실행하지 않았습니다.
    - 정정: 진단 전용 승인 Tool은 SDK PoC에 이미 구현되어 있습니다(§8-1). WP11→WP9 선행은 개정 10에서 확정되었습니다(§8-7). WP21-A 개발 완료와 WP21 설치 시스템 연계 미완료를 구분했습니다(§3·§10).
  - 2026-12-01 개정 15: 자체 통신 승인 진단과 V8 실제 연결 단계 A를 수행했습니다. 신규 기능 범위는 확대하지 않았습니다.
    - 자체 통신 진단 전용 launcher(`runtime/star_native_diagnostic.py`, 시험 전용)를 추가했습니다. 실제 `request_user_choice` 경로를 재사용하고 실행 함수는 거부 spy로 막습니다. 신규 12개 시험 포함 **287/287 OK, 종료 코드 0**(`9893f8d`)
    - 실제 Copilot UI 시험: Yes/No Submit, Esc, Chat Stop, 150초 Timeout에서 조작과 응답이 일치했고 Timeout 후 폼 제거를 확인했습니다. 의도하지 않은 true와 실행 기록은 모두 0건입니다. Chat Stop 직후 늦은 응답은 무시됐습니다. **Timeout 이후 늦은 응답 처리는 실제 Client에서 재현 불가로 미검증**이며 모의 시험만 있습니다. [자체 통신 승인 검증](./STAR_MCP_v120_Native_Approval_Validation_Report.md)
    - **D-WP2-02: 현재 승인 안전성 gate 조건부 통과(자체 통신·SDK).** 잔여 조건은 Timeout 후 늦은 응답의 실제 미검증입니다. 최초 WP2 경위는 미확정입니다.
    - V8 종단 계획을 **단계 A(연결·읽기 전용 조회)**와 **단계 B(Macro 실행)**로 나누었습니다. 단계 A는 실행 옵션 비활성 등 조건을 확인해 D-WP2-02와 독립적으로 수행했습니다.
    - **단계 A 합격**: 실제 GUI의 `-jvmargs -Dstar.bridge.base` 수신, Root digest 일치, bridge_version 8, heartbeat, Session 일치, Region 45/Boundary 321 전체 Pagination(중복·누락 0, limit 200/50 결과 동일). [V8 실제 연결](./STAR_MCP_v120_V8_Live_Connection_Report.md)
    - 신규 D-V8-01: 자체 통신 `source_integrity`가 bridge_version 7만 허용하므로, 단계 B 전에 V8 통합 수정이 필요합니다(fail-closed, 미구현).
  - 2026-12-01 개정 16: D-V8-01을 수정하고 단계 B 실행을 준비했습니다. 신규 기능 범위는 확대하지 않았고, 단계 B 실제 실행은 하지 않았습니다.
    - **D-V8-01 해소**(`fcef2fc`)
      - 공통 `_execution_session`: V7/V8만 정확 일치로 허용하고, 그 외는 fail-closed입니다. V8은 Root digest가 필수입니다.
      - `session_identity`(버전·Session·Simulation·Root)를 승인 전후와 최종 제출(Queue Lock 안)에서 비교합니다.
      - Java 변경은 없습니다. 실행 중인 단계 A V8 Bridge를 계속 사용할 수 있습니다.
      - 신규 시험 13개, 300/300 OK, 종료 코드 0
    - **신규 D-V8-02 발견 및 해소**(`ff8b587`, 사용자 승인)
      - 문제: 조회 Request(macro_id 없음)가 있는 Root에서는 거부·Timeout·취소가 `SUBMISSION_UNCERTAIN`으로 바뀌었습니다.
      - 수정: `action=execute_approved_macro`인 요청만 제출 근거로 검사하고, 형식이 잘못된 실행 요청은 계속 fail-closed로 처리합니다.
      - 신규 시험 3개, **303/303 OK, 종료 코드 0**
    - **D-V8-03 해소**(`e58fd3c`, V7 전용 안내 문구 정리)
      - Instructions 2곳의 버전 토큰을 "V7/V8"로 바꾸고, `star_get_macro_output` 설명에 V8 Receipt 완전성 조건을 추가했습니다.
      - 계약 시험은 그 토큰 1개만 되돌린 뒤 기존 고정 SHA-256과 비교합니다. Tool 이름·노출 수·Schema는 바뀌지 않았습니다.
      - 시험 개수는 그대로 303개이고, 공식 runner 기준 **303/303 OK, 종료 코드 0**입니다. 수정 중 runner 없이 실행한 1회에서 원인 미확인 간헐 실패 1건이 있었고, 이후 7회는 연속 통과했습니다.
    - 단계 B 준비
      - B-0~B-9 절차와 프롬프트를 작성했습니다.
      - Stage B Macro 본문 4종을 실제 JAR(Auto, stub 0)로 외부 컴파일했고 모두 PASSED입니다.
      - 비활성 Stage B MCP 템플릿을 준비했습니다(`--allow-macro-execution`, 150초, stop 없음). 아직 적용하지 않았습니다.
      - [D-V8-01 수정 보고서](./STAR_MCP_v120_D_V8_01_Fix_Report.md), [종단 시험 계획 §2B](./STAR_MCP_v120_V8_EndToEnd_Test_Plan.md)
    - Boundary 상세 INCOMPLETE 원인 분석
      - API는 일치합니다(`getConditions`/`getValues` 모두 `getObjects` 상속).
      - V8은 리플렉션 예외를 삼키기 때문에 "정상적으로 비어 있음"과 "호출 실패"를 구분하지 못합니다.
      - B-5 출력으로 판정하고, 경고 코드 분리는 WP12로 이관합니다(D-V8-04).
    - **WP21-A**: 실제 GUI Root 전달과 digest 검증을 완료로 갱신합니다. WP21 설치 시스템 연계는 미착수로 유지합니다.
    - 단계 A 상태
      - 단계 A는 합격입니다.
      - GUI 표본 5건 대조와 실제 Copilot 채팅 경유 조회는 미수행으로 구분합니다(B-0에서 Copilot 조회 확인 예정).
    - **D-WP2-02**: 현재 승인 안전성 gate는 조건부 통과 그대로입니다. 잔여 조건(Timeout 후 실행 0건)은 단계 B의 B-3에서 재확인합니다.
    - 단계 B 실제 실행은 **사용자의 별도 승인 대기**입니다.
  - 2026-12-02 개정 17: 사용자 승인으로 실제 V8 단계 B를 수행했으나 **B-6 SOURCE_CORRUPT로 중단**했습니다. [단계 B 중간 보고서](./STAR_MCP_v120_V8_StageB_EndToEnd_Report.md)
    - B-0 실제 Copilot 연결·ping, Tool 31개, GUI 이름 표본 5건을 확인했습니다. 시험 Workspace에만 실행 허용·Timeout 150초를 적용해 재시작 후 Tool 32개, stop 미노출을 확인했습니다.
    - 최초 B-2가 Timeout된 뒤 사용자가 같은 프롬프트를 재입력한 기록을 발견해 일시 중단했습니다. 사용자가 경위를 확인하고 새 Macro 재시험을 승인했으며, 새 B-2의 1회 No → Submit은 DECLINED, 실행 기록 증가 0입니다. 기존 두 요청은 보존했습니다.
    - 정식 B-3는 1회 무응답 150초 Timeout, 폼 자동 제거, 확정 약 252ms 후·그로부터 61.038초 후 실행 Request·Permit·Operation 0입니다. **D-WP2-02의 이번 실제 실행 안전성 gate 잔여 조건은 충족**했습니다. 늦은 Yes는 제출하지 않았으며 그 실제 Client 처리는 미검증, 최초 WP2 원인은 미확정으로 유지합니다.
    - B-4는 실제 Yes → Submit 1회 후 COMPLETED/COMPLETE, regions=45. 이 확인 후 B-5를 1회 승인·실행했고 실제 원문에서 Region 45 + Boundary 321 + SUMMARY 1 = **데이터 367행**을 확인했습니다. 실행 Request·Operation·소비 Permit은 각각 누적 2개, 미소비 Permit 0개입니다.
    - **신규 D-V8-05:** 실제 V8은 완전성 메타데이터를 출력 뒤에 쓰는데 `star_macro_output`은 출력 앞에서만 허용합니다. B-6 첫 페이지에서 381행 receipt_rows를 SOURCE_CORRUPT로 거부했습니다. 기존 Mock fixture는 메타데이터를 앞에 배치해 누락된 실제 레이아웃 시험입니다. 별도 승인 전 수정하지 않습니다.
    - 원문 Receipt SHA·행·bytes 및 기존 필드 결합은 사후 읽기 전용 계산으로 일치했지만 실제 Tool 전체 Pagination·페이지 연결 대조는 실패했습니다. 정식 B-7/B-8은 수행하지 않았고 NOT_VERIFIED를 독립 검증 완료로 승격하지 않습니다. **WP11 최종 완료 및 WP9 진입은 불가**입니다.
    - 동일 Boundary의 conditions=2, values=0을 같은 Session에서 확인했습니다. 정상적으로 비어 있을 가능성을 뒷받침할 뿐 모든 상세 속성 완전성을 뜻하지 않습니다. 경고 분리·상세 개선은 D-V8-04/WP12로 유지합니다.
    - B-9 부분 완료: 시험 MCP 중지·설정 단계 A 원복, 운영 해시 4종·실행 기록 개수 불변을 확인했습니다. 사용자는 GUI를 닫았다고 보고했으나 시험 Heartbeat·프로세스가 남아 STAR 종료는 미확인입니다. 시험 창이 보이지 않아 추가 조작·강제 종료하지 않았습니다. Runtime·Java·기존 시험·SDK PoC는 무변경입니다. **303/303 및 SDK 271/271은 직전 회귀 결과**이며 이번 전체 회귀 재실행은 없습니다.
    - WP9·WP10·WP12·WP13·WP15 미착수, SDK CONDITIONAL GO 및 PHASE 4 WP20~28 전체 계획 유지.

  - 2026-12-02 개정 18: D-V8-05 최소 수정 및 보존된 실제 실행의 종단 조회 계약을 검증했습니다. [수정 보고서](./STAR_MCP_v120_D_V8_05_Fix_Report.md)
    - Python output 판독에 HEADER/BODY/TRAILER 구조를 적용하고 Lifecycle은 같은 V8 구조·receipt 검증을 재사용합니다. Java Bridge·macro_async·승인/Permit 정책 및 SDK PoC는 변경하지 않았습니다.
    - 실제 Java writer reflection harness를 포함한 신규 11개 시험, 기존 303개 모두 유지, 공식 전체 회귀 **314/314 OK, 종료 코드 0**.
    - 원본 기록 76개를 접근 제한 백업·manifest로 보존하고 전후 SHA 불변을 확인했습니다. 실행 Request·Operation·소비 Permit 각 2, 승인 6, Macro 5, 미소비 Permit·미처리 Request 0 유지.
    - 실행 옵션 없는 사본 Root MCP(Tool 31개)로 실제 star_get_macro_output JSON 요청/응답을 저장했습니다. B-4 3레코드, B-5 369레코드를 limit 200/50 모두 동일 snapshot으로 순회해 원문과 일치시켰습니다. B-7 결합 및 B-8 APPROVED/CONSUMED/COMPLETED/COMPLETE/NOT_VERIFIED도 실제 MCP로 확인했습니다.
    - **D-WP2-02 현재 자체 통신 실행 안전성 gate 충족**. 과거 WP2 원인과 실제 Client 늦은 Yes 처리는 별도 미확정/미검증으로 남깁니다.
    - **WP11 전체 완료는 보류**. 사용자가 시험 STAR 정상 종료를 보고했지만 동일 시험 프로세스 4개와 Heartbeat 지속이 남아 필수 B-9가 미완료입니다. 09:27 재확인 결과도 같았습니다. 운영 창과 시험 창의 제목이 같다는 점을 원인 후보로 기록했습니다. 수정된 출력 Tool의 실제 Copilot 사용도 별도 미수행입니다. 새 Macro 실행은 하지 않았습니다.
    - 다음 순서는 **WP11 최종 gate → WP12 → WP9 → WP10**을 우선 고려합니다. D-V8-04는 WP12, SDK CONDITIONAL GO/별도 브랜치, WP21-A 실제 GUI Root/digest 완료·WP21 설치 연계 미착수 및 PHASE 4 WP20~28 전체 계획을 유지합니다.

  - 2026-12-02 개정 19: WP11 최종 종료 확인 및 WP12 개발. [WP11 최종 보고서](./STAR_MCP_v120_WP11_Final_Report.md), [WP12 보고서](./STAR_MCP_v120_WP12_Snapshot_Report.md), [WP12 실제 검증 계획](./STAR_MCP_v120_WP12_Live_Test_Plan.md)
    - **B-9 PASS (읽기 전용 재확인)**. 과거 시험 Client 체인(17964→21300→28096→27804)과 시험 Server 체인이 모두 사라졌습니다. 시험 Root Heartbeat mtime은 10:55:15에 고정되었습니다(13:14 40초 간격 3회, 13:46 30초 간격 2회). 내용은 마지막 `status RUNNING`이 남은 stale 상태입니다. 운영 STAR 체인과 운영 Heartbeat는 별도 PID로 정상 갱신되었습니다. 시험 Root Request·Permit 0, 소비 Permit·Operation 각 2. 운영 SHA-256 4종과 운영 기록 수 불변.
    - **WP11 완료**. 수정된 출력 Tool의 실제 Copilot 사용은 미수행으로 유지합니다. 기존 필수 완료 기준이 아니며, 실제 MCP harness 검증으로 충족했고 Copilot 경유 검증으로 표시하지 않습니다. `verification_state=NOT_VERIFIED`, 실제 Client 늦은 응답 미검증, 과거 WP2 원인 미확정은 그대로 유지합니다.
    - **WP12 개발 완료(Mock API·실제 JAR 외부 컴파일 기준)**. 신규 Tool `star_get_settings_snapshot`(readOnly)을 추가해 Tool 수가 31/32/33 → 32/33/34로 늘었습니다. Instructions는 불변입니다. V8 capability `snapshot_v1`으로 관리하며 구버전 V8은 Python에서 Request 생성 전에 거부합니다. Java 단독으로도 `scope` 키를 거부합니다. D-V8-04는 OK/EMPTY/METHOD_MISSING/CALL_FAILED/INCOMPLETE로 분리해 해소했습니다. 신규 19개 시험, 전체 **333/333 OK, 종료 코드 0**. 개발 Commit `491a5d4`. 실제 STAR GUI Snapshot 시험은 미수행입니다(계획만 작성).
    - 아래 §2·§3·§5·§8·§10의 오래된 현재 상태 문구를 정리했습니다. 이전 문구는 개정 이력으로 보존합니다.
  - 2026-12-02 개정 20: WP12 실제 STAR Snapshot 읽기 전용 검증. [실제 검증 보고서](./STAR_MCP_v120_WP12_Live_Validation_Report.md)
    - 신규 격리 환경(WP12 시험 Root·Client userdir·Workspace `starccm-wp12-dev`)을 사용했습니다. 실행·stop 옵션은 쓰지 않았고 Tool 32개입니다. V8 소스 SHA `8a2f07eb…`. WP11 시험 Root manifest(107개)는 전후 동일합니다.
    - L-0~L-9 수행(모든 Tool 호출은 MCP harness 경유, 실제 Copilot 경유 아님)
      - L-0: `snapshot_v1`·Root digest 확인.
      - L-1·L-2: scope=all INCOMPLETE(OK 1,756 / EMPTY 323 / UNSUPPORTED 9 / CALL_FAILED 1, 13.1 s). regions·boundaries·physics·global_parameters·field_functions COMPLETE, solver INCOMPLETE.
      - L-3: boundaries limit 200/50 및 all 전체 Pagination 일치, 누락·중복·잘림 0.
      - L-4: 재수집 digest 일치. Snapshot은 매 요청 재수집하며 저장·원자성 없음.
      - L-5·L-6: D-V8-04 실제 EMPTY/OK 분리, 기존 Tool과 일치. 실패 표본 없음.
      - L-7: GUI 6군 일치. Solver 계산값은 GUI 0.2 s, API CALL_FAILED.
      - L-8: 실행 기록 증가 0, 조회 Request 132건.
      - L-9: 시험 프로세스 8개 소멸, 시험 Heartbeat 정지 확인(시험 환경 종료 합격). **운영 Heartbeat 유지 조건은 미충족**(아래 참고).
    - 발견: Solver Time Step `getValue()` CALL_FAILED. `probe()`가 예외 정보를 기록하지 않아 원인 미확정. 최소 수정안은 보고서 §6에 있으며 **승인 전 미구현**입니다.
    - 운영 V7 Bridge가 14:55:05에 24시간 한도로 자체 정지했습니다(시험 시작 전, 시험이 원인 아님). 16:12 재확인에도 운영 Heartbeat는 STOPPED입니다. 운영 STAR 프로세스와 해시 4종·기록 계수는 불변이지만, **L-9의 "운영 Heartbeat 유지" 조건은 미충족**으로 기록합니다(L-9 부분 합격). 사용자가 V7 Macro를 다시 재생한 뒤 재확인이 필요합니다.
    - 코드 변경이 없으므로 회귀는 재실행하지 않았습니다(직전 333/333 OK/0 인용).
    - 아래 §2.1·§4·§5·§8·§10 현재 상태 문구를 정리했습니다(이전 문구는 취소선 또는 이력으로 보존).
  - 2026-12-02 개정 21: 사용자 승인으로 D-WP12-01 개발 수정 및 WP9 Snapshot 기반 변경 검증을 구현했습니다.
    - D-WP12-01 Commit `c0095bd`: Solver Quantity의 deprecated `getValue()`를 allowlist된 `getRawValue()`로 바꾸고, 예외 메시지 없이 bounded 진단을 남깁니다. Mock 교차 언어 시험과 실제 STAR 설치 JAR 외부 컴파일은 통과했으나 **수정 후 실제 STAR 검증은 미수행**입니다.
    - WP9: `star_prepare_change_verification` 및 `star_evaluate_change_verification` 두 Tool을 추가했습니다. Workflow·Macro SHA·Bridge Session/Simulation/Root에 묶인 Snapshot plan, 속성별 fail-closed 비교, 승인 전·후 및 Request 공개 직전 precondition recheck를 구현했습니다. 승인/Permit 정책을 바꾸지 않았고 실제 STAR에서 실행하지 않았습니다.
    - stale precondition이면 해당 미소비·미제출 Permit만 엄격히 식별해 격리하고 별도 revoke 기록을 씁니다. 이미 사용되었거나 Request/Operation이 있으면 revoke를 거부합니다.
    - 전체 Runtime 회귀 **347/347 OK, 종료 코드 0**. 실제 STAR 설치 API JAR Auto Classpath 148개로 Bridge 외부 컴파일 **rc 0**(Classpath duplicate class 경고 94건, javac 오류 없음).
    - WP9는 WP12 COMPLETE scope 및 요청 속성 `status=OK`에만 적용됩니다. solver/all은 D-WP12-01 수정 후 live 재확인 전까지 제외합니다. 이름 변경은 remove+add, 계산값 변화는 인과성을 주장하지 않습니다.
    - 운영 V7 Heartbeat는 기존 기록상 STOPPED이며, 이번에도 재기동·MCP 호출·STAR 실행을 하지 않았습니다. `starccm-local`을 포함한 운영 설정/프로세스는 건드리지 않았습니다.
    - 개발 변경은 로컬 Commit `c0095bd`(D-WP12-01)와 `335e48e`(WP9 및 보고서)로 보존했습니다. Repository Remote 미설정으로 push는 불가능하며, Remote를 추정하거나 새로 설정하지 않습니다.

## 1. 버전 범위

| 버전 | PHASE | 목표 | 포함 문제 ID |
|---|---|---|---|
| **v1.2.0** | PHASE 1 (기반), PHASE 2 (상태·검증) | 핵심 안정성: Timeout 진단, Classpath, 코드 구조 정리, 동시 실행 보호, 상태 통합, 출력 조회, 정적 검증 | I-01, 02, 03, 04, 05, 07, 08, 09, 10, 12, 13, 14, **20** |
| **v1.2.x** | PHASE 3 (Bridge·통신) | Bridge 조회 확장(**WP11은 사내 정식 배포 전 필수**), Permit 만료(정책 결정 시), SDK PoC·전환 | I-06, 11, 18 |
| **v1.3.0** | PHASE 4 (범용 배포) | 사내 범용 배포: 경로 범용화, 자동 탐색, 설치·등록·롤백, 폐쇄망 패키지, Client 호환성 (WP20~28 전부 유지) | I-15, 16, 17, 19 |

**문제 ID 추가:** I-20은 개정 1에서 정의했습니다. 아래는 WP16 착수 전 분석이며, 현재 구현 결과는 §10 및 WP16 보고서로 구분합니다. 기술 검토 보고서 §9에는 없습니다.

- 내용: 같은 Bridge 폴더를 쓰는 서버 프로세스가 둘 이상일 때(예: VS Code 창 2개) **승인 단계**를 조정하는 장치가 없습니다.
- 이미 보호되는 부분 [소스]:
  - 최종 제출 `macro_async.submit_approved_macro`는 프로세스 간 파일 lock(`queue_lock`, Windows `msvcrt.locking`) 안에서 다음을 검사하므로 중복 큐 등록은 막혀 있습니다.
    - Permit 내용
    - 소비된 Permit
    - 미해결 요청
    - 같은 Macro의 기존 operation
  - Permit 생성은 `open("x")`로 배타적입니다. 파일 전체 내용의 atomic publish와는 다르며, 작성 완료 전에는 제출 요청을 만들지 않습니다.
- 비어 있는 부분 [소스]: `source_integrity`의 사전 검사와 승인 창 표시는 lock 밖에서 실행됩니다. 그래서 두 프로세스가 같은 Macro나 서로 다른 Macro의 승인 창을 동시에 띄울 수 있습니다. 이때 사용자가 둘 다 승인하면 결과는 다음과 같습니다.
  - 같은 Macro: 늦게 승인한 쪽은 `create_permit`에서 실패합니다.
  - 다른 Macro: 늦게 승인한 쪽은 제출 단계의 미해결 요청 검사에서 거부됩니다.
  - 따라서 중복 실행으로 이어지지는 않을 것으로 보입니다 [추정]. 다만 사용자가 승인한 요청이 거부되어 혼란을 줍니다.
  - 이 경쟁 상황을 재현한 시험은 없습니다 [미검증].
- 실제 발생 기록은 없습니다.

## 2. v1.2 작업 목록

| WP | 작업 | 문제 ID | 수정 파일 | 의존 | 산출물 |
|---|---|---|---|---|---|
| **WP1-A** | 진단 로그 영속화 + `end_reason` 기록 (**진단 기능 구현**) | I-14, I-03 | `star_mcp_server.py` (`protocol_diagnostic`, `jsonrpc_send`, `request_user_choice`, `integrated_process`, `integrated_run`), 신규 `star_diagnostics.py` | — | WP5 이후 `logs/process_<RunID>/protocol_diag.jsonl`(본문 제외, 10 MiB 회전, 백업5) |
| **WP1-B** | 실제 Timeout 원인 규명 (**원인 확정**) | I-03 | 코드 변경 없음 (시험 절차·Client 로그 확인) | WP1-A 진단, WP5/WP16 권장, **사용자 별도 승인** | 격리 개발 Server에서 1회 약 180초 Client `-32001` 및 Server Cancel 수신을 확인. 과거 운영 장애의 당시 원인은 별도 미확정으로 유지. [WP1-B 보고서](./STAR_MCP_v120_WP01B_Timeout_Diagnosis_Report.md) |
| **WP2** | 승인 대기시간 설정화 + Timeout/취소 구조화 (미설정 기본 300초 유지, 150초는 명시적 시험 후보) | I-03 | `star_approval.py`, `star_mcp_server.py`, `star_transport.py`, `macro_async.py` | WP1-B의 현재 Client 경로 확인 (착수 조건 충족) | 증빙 부재가 확인될 때만 `submitted=false`. Permit/intent/Request 존재·증빙 실패 시 `SUBMISSION_UNCERTAIN`. [결과보고서](./STAR_MCP_v120_WP02_Timeout_Report.md) |
| **WP3** | Classpath 자동 생성 + javac @argfile + 클래스→JAR 인덱스 + **설치 환경 탐색 구조** | I-01, I-02 | 신규 `star_classpath.py`, `macro_workflow.py` (`validate`, `suggest_compiler_configuration`). 재컴파일 경로(`star_universal_workflows.py`, `star_setting_trials.py`)는 모두 `macro_workflow.validate`를 호출하므로 공통 구현 1곳만 수정 | — | FQCN→JAR 인덱스 캐시, `star_compiler_status`에 Classpath 구성·선택 근거 표시 |
| **WP4** | JavaDoc 검색 결과에 `jar`, `class_in_jar`, `compile_verified` 필드 추가 | I-01 | `star_mcp_server.py` (`star_find_java_api`, `star_search_java_methods`) | WP3 | 검색 결과에서 "JAR에 클래스 존재"와 "실제 컴파일 성공"을 구분해 확인 |
| **WP5** | dispatch 단일화, `source_integrity` 중복 제거, 버전 단일 원천, EOF/로그 안정성 | I-12, I-13, I-21, I-22 | `star_mcp_server.py`, `star_version.py`, `star_transport.py`, `star_diagnostics.py`, `star_classpath.py` | — | 정의 각 1회, `serverInfo.version=1.2.0.dev0`(정식 릴리스 아님), EOF 종료·비차단 stderr·Run ID별 로그 |
| **WP16** | 프로세스 간 동시 승인 조정 + 중복 실행 보호 회귀 시험 (**v1.2 범위**) | I-20 | `star_mcp_server.py` (`review_and_submit`), 신규 `star_approval_lock.py`; `macro_async.py`는 수정 없이 기존 queue_lock 사용 | WP5 | Bridge별 비차단 OS 승인 Lock(PID·Run ID·owner token 기록). 살아 있는 owner는 시각으로 빼앗지 않음. 다른 프로세스는 승인 폼 없이 APPROVAL_BUSY. approval→queue 순서. 기존 Permit 정책 불변 |
| **WP6** | 통합 lifecycle 상태 (읽기 전용 계산) | I-04 | 신규 `star_lifecycle.py`, `star_approval_records.py`; `star_mcp_server.py` (상태 Tool 3개, 승인 시도 기록), `macro_workflow.prepare` (표식 1행). `macro_async.py` 불변 | WP5 | 5개 상태 축과 종합 `lifecycle`, `sources`, `warnings`, `status_complete`, `observed_at_utc`. 기존 `approved`, `execution`, `execution_verification`, `permit_consumed`는 의미와 값을 그대로 유지(하위 호환). [결과보고서](./STAR_MCP_v120_WP06_Lifecycle_Report.md) |
| **WP7** | `star_get_macro_output(request_id, offset, limit, filter, snapshot_id, source)` | I-05 | 신규 `star_macro_output.py`, `star_mcp_server.py` (도구 1개 추가 → 기본 31개, 실행 허용 32개, 실행+stop 33개). `macro_async.py` 불변 | WP5, WP6 | Agent가 로컬 파일을 직접 읽지 않고 Request 결합 사본(V7 100행 한도)을 Pagination. 원본 Receipt는 UNBOUND 참고용. 100행 초과 결합 완전성은 WP11. [결과보고서](./STAR_MCP_v120_WP07_Pagination_Report.md) |
| **WP8** | 부작용 Getter denylist + `new` 차단 메시지 개선 | I-07, I-08 | `star_setting_trials.py`, `macro_workflow._source_check`, 신규 `side_effect_getters.json` | — | Readback에서 `getMethod(Class)`, `getFunction(String)` 차단. **개정 19 정정(실제 구현 파일):** 초기 계획의 `side_effect_getters.json`은 만들지 않았습니다. 신규 `star_readback_rules.py`(공통 RULES·마스킹·진단), `star_setting_trials.py`, `macro_workflow.py`(경고), `tests/test_wp08_readback.py`로 구현했습니다(`1d50c85`, `617bc36`) |
| **WP9** | Snapshot 기반 Workflow 변경 전후 검증 | I-10, I-09 | `star_change_verification.py`, `star_profile_presence.py`, `star_settings_snapshot.py`, `star_mcp_server.py`; 기존 실행 gate 재사용 | WP6, WP7, WP11, WP12 | 기존 두 Tool을 호환 확장. 변경 Macro 직접 결합 + 새 내장 Snapshot 독립 Readback, 속성 ADD/REMOVE/MODIFY 및 method/mode guard. 기존 paired-Macro/V7·승인 보호 유지 |
| **WP10** | Workflow step lifecycle과 `next_allowed_action` | I-10 | `star_universal_workflows.py` (`authorization_gate`, status) | WP6, WP9 | 중단 Workflow 상태 확인과 폐기(기록만). `NO_SUBMISSION_TRACE_COMPLETE_SCAN`은 현재 조회 범위의 기록 부재일 뿐 과거 미실행의 절대 증거가 아님 |

#### WP3 설계: 설치 환경 탐색 구조 (WP20, WP22 재사용)

`star_classpath.py`는 다음 순수 함수로 나눕니다. 입력은 인자와 env mapping으로 주입하고, 현재 PC의 절대경로를 코드에 넣지 않습니다.

| 함수 | 역할 | 재사용처 |
|---|---|---|
| `candidate_install_parents(env)` | env의 `ProgramFiles`, `ProgramW6432`와 STAR 벤더 폴더명으로 탐색 후보 생성 | WP22 |
| `discover_star_installs(parents)` | `STAR-CCM+<버전>` 폴더 목록과 버전 반환(복수 버전 허용) | WP22 (버전 선택) |
| `resolve_star_install(path)` | 사용자가 입력한 상위 폴더 또는 STAR-CCM+ 폴더를 정확히 1개의 설치로 해석. 복수 버전이면 오류 | WP20 (경로 해석 계층의 자동 탐색 단계) |
| `find_jdk(install)`, `find_javadoc(install)` | 설치 안에 동봉된 JDK와 JavaDoc 위치 탐색 | WP22 |
| `resolve_compile_classpath(env, cache_dir)` | 명시/자동 Classpath 선택과 그 근거 반환 | WP3, WP4 |

WP20의 우선순위 CLI → env → `star_mcp.toml` → 자동 탐색 중, 자동 탐색 단계는 위 함수를 그대로 호출합니다.

#### WP6 상태 분리

| 상태 축 | 값 예 | 원천 |
|---|---|---|
| 승인 (`approval_state`) | `NOT_REQUESTED`, `DECLINED`, `APPROVED`, `UNKNOWN` | 감사 로그, operation 기록 |
| Permit (`permit_state`) | `NONE`, `PENDING`, `CONSUMED` | `permits\`, `used_permits\` |
| 실행 (`execution_state`) | `NOT_SUBMITTED`, `QUEUED`, `RUNNING`, `COMPLETED`, `FAILED`, `UNCERTAIN` | `operations\`, Receipt |
| 증빙 (`evidence_state`) | `NONE`, `BEGIN_ONLY`, `COMPLETE`, `FAILED` | Receipt BEGIN/COMPLETE/FAILED |
| 독립 검증 (`verification_state`) | `NOT_VERIFIED`, `READBACK_MATCHED`, `DECLARED_CONTRACTS_VERIFIED`, `MISMATCH` | 평가 기록 |

기존 `approved`(Permit 파일 존재 여부)는 이름과 다르게 "Permit 대기"를 뜻합니다. 하지만 하위 호환을 위해 값 계산 방식을 바꾸지 않고 그대로 둡니다. 새 필드로 의미를 보완합니다.

WP2의 `approval_status`, `end_reason`, `human_approval_recorded`, Permit/Used Permit 및 operation intent/Request/Receipt를 WP6의 독립 증빙 원천으로 재사용합니다. 승인 완료와 실행 제출/완료를 혼동하지 않습니다. WP2에서 WP6 통합 lifecycle은 구현하지 않았습니다.

**WP6 구현 결과 (개정 8):**

- 위 표는 착수 전 후보입니다. 실제 값은 다음과 같습니다.
  - `approval_state`: 위 값 + `WAITING_APPROVAL`, `CANCELLED`, `TIMEOUT`, `NOT_APPROVED`(Client 오류·연결 종료 등 사용자 의사가 아닌 미승인)
  - `permit_state`: 위 값 + `UNKNOWN`
  - `evidence_state`: 위 값 + `CONFLICT`, `UNKNOWN`
  - `verification_state`: 위 값 + `INCONCLUSIVE`, `UNKNOWN`
- 승인 원천은 감사 로그가 아니라 신규 `approval_records/`(승인 시도별, best-effort)입니다. 감사 로그는 프로세스별이고 회전되므로 판정에 쓰지 않습니다.
- 파일·로그 부재를 미승인·미실행의 증거로 쓰지 않습니다. 근거가 부족하거나 충돌하면 UNKNOWN, UNCERTAIN 또는 INCONCLUSIVE와 `manual_review_required`로 표시합니다.
- 상세 규칙: [WP6 보고서](./STAR_MCP_v120_WP06_Lifecycle_Report.md) §4~§6.

#### WP8·WP9의 한계 (명시)

- WP8의 정적 검증은 정규식과 denylist로 **알려진 패턴만** 찾습니다. 다음 경우는 찾지 못합니다.
  - 변수 별칭, 간접 호출, 아직 알려지지 않은 부작용 Getter
  - STAR 내부에서 지연 생성되는 객체
  - 따라서 "검증 통과 = 안전"이 아닙니다. 사람의 소스 검토와 승인은 계속 필수입니다.
- WP9는 **요청한 COMPLETE Snapshot scope의 지원 속성만** 비교합니다. 개정 23의 직접 Macro 결합은 V8 내장 Snapshot을 독립 Readback으로 사용하며 기존 Workflow 결합은 별도 승인된 Readback Macro를 유지합니다.
  - 조회하지 않은 속성, 다른 객체, Solver 상태, Mesh 변경은 비교 범위 밖입니다.
  - "선언 외 차이 0"은 "조회 범위 안에서 의도하지 않은 변경 없음"을 뜻하며, 모델 전체가 변하지 않았다는 증명이 아닙니다.
- 스냅샷 규칙:
  - 준비 baseline과 승인 전·후·최종 제출 직전 precondition 재수집을 같은 Session/Simulation/Root에 결합합니다. 실행 완료 증빙 이후에는 새 Snapshot을 수집하고 Request/Source SHA/생성 시각/무결성을 확인합니다. 원자적인 GUI 잠금은 보장하지 않습니다.
  - 대상 속성의 실패·미지원·설명되지 않는 누락이나 불완전·오래된 Snapshot은 검증 통과가 아닙니다(`INCONCLUSIVE`, `SNAPSHOT_INCOMPLETE` 또는 구체적 증빙 거부 사유). 조건부 속성 ADD/REMOVE는 명시 선언, 전후 method/mode guard 및 reader 필수 속성 조회가 모두 맞을 때만 비교합니다. 불완전한 경우는 다음과 같습니다.
    - FAILED 또는 COMPLETE 누락
    - 출력 잘림(`truncated`)
    - Bridge 한도 도달(`partial`)
    - 줄 수 불일치
- **이전 V7/설계 이력:** Bridge 조회 한도(Region 100, Boundary 300)를 넘는 모델에서는 WP11 전까지 완전성을 보장하지 못했습니다. 현재 V8 내장 Snapshot은 안정된 token으로 모든 페이지를 수집합니다. solver/all 지원 제한은 유지합니다.
- **이전 Macro 기반 WP7 연계 (개정 9):** 스냅샷 Macro 출력은 `star_get_macro_output`(`source=execution_evidence`)으로 하나의 `snapshot_id`를 유지하며 끝까지 조회합니다. 아래 조건을 모두 만족할 때만 비교에 씁니다. 하나라도 어기면 `INCONCLUSIVE`입니다.
  - `complete_output_available=true`
  - `source_binding_verified=true`
  - 순회 중 `SNAPSHOT_CHANGED` 없음

  `source=macro_receipt`(UNBOUND)는 스냅샷 증빙으로 사용하지 않습니다. V7에서는 94행을 넘는 스냅샷 출력이 항상 불완전합니다.
- **WP12·WP9 Snapshot 레코드 설계 (개정 14, 설계 반영만):** V8 wrapper의 행당 2,000자 제한을 피하도록 Snapshot 출력을 짧은 레코드 단위로 구조화합니다.
  - 한 행에 객체 1개, 속성 1개를 담습니다(예: `object_path<TAB>property<TAB>value`).
  - 긴 값(목록·표현식)은 `part_index/part_count`와 값 전체의 SHA-256을 붙여 여러 행으로 나눕니다.
  - 재조합한 길이나 해시가 맞지 않거나, OUTPUT_TRUNCATED·OUTPUT_LIMIT_REACHED·행 잘림이 하나라도 있으면 `INCONCLUSIVE`로 처리합니다.
  - 2,000자 초과 단일행 API 조회 기능은 추가하지 않습니다.
  - 이번 개정에서 WP12·WP9는 구현하지 않습니다.

### 2.1 v1.2.x 작업 (PHASE 3)

| WP | 작업 | 문제 ID | 수정 파일 | 의존 | 비고 |
|---|---|---|---|---|---|
| WP11 | Bridge V8 inspection Pagination, Request Binding/Receipt Completeness/Row Completeness/Pagination Completeness, request-bound receipt·SHA·잘림 표식, V7 compatibility 분리 | I-06 | `BridgeLiveProbeV8.java`, `macro_workflow.py`, `macro_async.py`, `star_lifecycle.py`, `star_macro_output.py`, `star_mcp_server.py`; WP21-A 공동 설계 | WP5, WP7 | **Mock 기반 개발 구현 완료**, Runtime 275/275. **개정 14:** 실제 API JAR(Auto)로 V8과 wrapper 5종 외부 컴파일 통과. ~~**WP9 필수 선행 및 실제 STAR 종단 gate 미완료**~~(개정 14~18 당시 상태). **개정 19 현재: 완료**(단계 B·B-9 PASS, WP9 선행 조건 충족). V8 2,000자 API 표시 상한은 잔여 제한 |
| WP12 | Bridge 내장 읽기 전용 스냅샷(승인 횟수 감소 방안 A) | — | Bridge V8 | WP11 | 승인 정책은 변경하지 않음(조회는 원래 승인 불필요). **개정 19:** `BridgeLiveProbeV8.java`(capability `snapshot_v1`), 신규 `star_settings_snapshot.py`, `star_mcp_server.py`(Tool `star_get_settings_snapshot`) 개발 완료. ~~Mock API·실제 JAR 외부 컴파일 기준이며 실제 STAR 미검증~~ **개정 20:** 실제 STAR 읽기 전용 검증 조건부 합격(solver·all INCOMPLETE, [실제 검증 보고서](./STAR_MCP_v120_WP12_Live_Validation_Report.md)) |
| WP13 | Permit `expires_ms` = 승인 시각 + 120초 | I-11 | `create_permit` | **사용자 정책 결정** | **도입 권장.** 현재 `expires_ms=0`(무기한)이라 승인 후 오래 남은 Permit의 위험이 남습니다. 하지만 운영 정책 변경이므로 사용자 결정 전에는 구현·적용하지 않습니다. Java는 이미 만료 검사를 지원합니다 |
| WP14 | 공식 SDK lowlevel Server로 통신 계층 교체 | I-18 | 별도 PoC `runtime/star_sdk_adapter.py`, diagnostic-only 경로 및 회귀 시험 | WP5 (필수), WP1-A, WP2, WP7, WP16 | 별도 `wp14-sdk-poc` 브랜치에서 PoC 구현. **개정 14:** 271/271 OK. 실제 Copilot 진단 전용 UI-1~UI-6 수행(decline 버튼 없음, 늦은 응답 재현 불가). 실행 Tool 비교·progress 미검증. CONDITIONAL GO, 기존 개발/운영 Runtime과 병합 금지 |
| WP15 | Workflow 묶음 승인(방안 B) | — | `request_user_choice`, Permit 발급 | **사용자 정책 결정**, WP10 | 설계 문서를 먼저 작성 |

## 3. v1.3 작업 목록 (범용 배포)

| WP | 작업 | 문제 ID | 수정·신규 파일 | 의존 |
|---|---|---|---|---|
| WP20 | 경로 해석 계층(CLI → env → `star_mcp.toml` → 자동 탐색). 자동 탐색 단계는 WP3의 `star_classpath` 탐색 함수를 재사용 | I-15 | 신규 `star_paths.py`, `star_mcp_server.py:24–26`, `macro_workflow.py:252–253` | v1.2 완료, WP3 |
| WP21 / WP21-A | Java Bridge Root 외부화 | I-15 | 신규 `star_bridge_root.py`, `bridge_admin.py`, `star_mcp_server.py`, `BridgeLiveProbeV8.java` | WP11과 함께 | **WP21-A(개발):** CLI/env 충돌 거부, V8 `-Dstar.bridge.base` 필수, status root SHA 비교. Mock·digest 일치 검증 완료. ~~실제 GUI property 수신은 미검증입니다.~~ **정정(개정 15·16 결과 반영):** 실제 GUI JVM의 `-Dstar.bridge.base` 수신과 Python/Java Root digest 일치를 확인했습니다(무공백 ASCII Root; 한글 Root 미검증). 런처 `-jvmargs`는 공백을 분할하므로 Root는 무공백이어야 합니다. **WP21(설치 시스템 연계):** 미착수. WP20·WP22 설치 탐색 및 설치 스크립트 연계, Root 경로 정책은 v1.3 범위 |
| WP22 | STAR·JDK·JavaDoc 자동 탐색(복수 버전 선택). WP3의 `discover_star_installs`, `find_jdk`, `find_javadoc`를 확장 | I-15 | `star_paths.py`, `star_classpath.py` | WP3, WP20 |
| WP23 | venv 자동 구성(3.14.3 정확 일치, wheelhouse, `--require-hashes`) | I-16 | `install\install.ps1`, `tools\star_env_check.py`, `requirements_py314.txt`(hash 포함) | — |
| WP24 | 전역 `mcp-config.json` 안전 병합(`starccm-local`만 변경, 다른 서버 바이트 보존 검증, 원자적 쓰기, 실패 시 복원) | I-16 | 신규 `install\register_mcp.py` | WP20 |
| WP25 | 설치 트랜잭션과 롤백(`releases\<ver>` + 활성 포인터) | I-16 | `install.ps1`, 신규 `uninstall.ps1` | WP23, WP24 |
| WP26 | 폐쇄망 패키지(wheelhouse, manifest, 문서) | I-16 | 패키징 스크립트 | WP23 |
| WP27 | Client 호환성 매트릭스(VS Code Copilot, 오프라인 LLM용 MCP Client): elicitation form/boolean, Timeout, progress, Instructions 전달 | I-03, I-19 | 신규 `tests\client_matrix\` | WP2, WP14(선택) |
| WP28 | 운영 문서: 설치, 업그레이드, 롤백, 로그 위치, 장애 대응 | — | `docs\` | 전체 |

WP20/24/27의 범용 설치에서는 **실측한 Client별** 승인 시간 후보를 명시적으로 관리합니다. 150초를 미검증 Client에 자동 보편 적용하지 않습니다. SDK `timeout` 타입 선언만으로 설정 지원을 판정하지 않으며 Server별 적용, progress 연장, 호출 허용 UI 대기와 실제 MCP 실행 시간을 구분해 시험합니다. WP14 SDK 전환만으로 Client 제한시간이나 서버 도착 전 대기가 해결된다고 보지 않습니다.

## 4. 의존 관계

```
WP1-A ─▶ (운영 반영 또는 격리 DEV 연결) ─▶ WP1-B(별도 승인) ─▶ WP2 ─▶ WP14(SDK PoC) ─▶ WP27
WP3 ─▶ WP4                                                      ▲
WP3 ─▶ WP20 / WP22 (탐색 함수 재사용)                              │
WP5 ─▶ WP16(동시 승인 보호)  ─────────────────────────────────────┤
WP5 ─▶ WP6 ─▶ WP9 ─▶ WP10 ─▶ (WP15: 정책 결정)                     │
  │      ▲      ▲                                               │
  ├─▶ WP7 ┘      └─ (WP11 필수: 스냅샷 완전성)                      │
  ├──────────────────────────────────────────────────────────────┘ (WP5 필수 선행)
  └─▶ WP11(Bridge V8, 사내 배포 전 필수) ─▶ WP12
WP8 (독립)
(개정 20 현재 실행 순서) WP11(완료) ─▶ WP12(개발 완료, 실제 검증 조건부 합격) ─▶ WP9(Snapshot 계약 사용) ─▶ WP10
WP13 (권장, 정책 결정 후 독립)
v1.2 완료 + WP11 ─▶ WP20 ─▶ WP21(WP11과 같은 Bridge 버전), WP22, WP24
WP23 ─▶ WP25, WP26 ;  WP24 ─▶ WP25
```

## 5. 구현 권장 순서

| 순서 | 작업 | 이유 |
|---|---|---|
| 1 | **WP1-A** 진단 영속화 | Timeout 원인을 확정할 수단이 먼저 필요함. 코드 변경이 작고 동작 영향이 없음 |
| 2 | **WP3** Classpath·@argfile·탐색 구조 | 가장 자주 부딪히는 개발 장애. 해결 방법이 이미 실험으로 확인됨 |
| 3 | **WP5** 구조 정리 | 이후 모든 서버 수정의 회귀 위험을 낮춤 |
| 4 | **WP16** 동시 승인 보호 | WP5 이후 Bridge별 OS Lock 추가. 시간 만료로 살아 있는 owner를 빼앗는 lease는 사용하지 않음 |
| 5 | **WP1-B** 원인 확정 | WP5/WP16 이후 운영과 분리된 개발 서버를 연결하는 중간 검증 또는 별도 운영 반영 후 수행. 어느 경우든 사용자 별도 승인 필요 |
| 6 | **WP2** 승인 대기시간 | WP1-B에서 Client 제한을 확인한 뒤 값을 정함 |
| 7 | **WP6** lifecycle | 상태 불일치 보고를 없앰 |
| 8 | **WP7** 출력 조회 | Agent의 로컬 파일 의존을 없앰 (**개정 9: 개발 완료**) |
| 8-1 | **WP11 → WP9 필수 선행 확정** (개정 10) | V8에서 완전성/바인딩·Root 외부화를 함께 설계. V7의 부분 출력을 Snapshot 완전 증빙으로 사용하지 않음 |
| 9 | **WP8** denylist | 독립 작업이며 안전성을 높임(완전한 보장은 아님) |
| 10 | **WP4** JavaDoc–JAR 연계 | WP3 산출물 활용 |
| 11 | **WP11 → WP12 → WP9 → WP10** (개정 25 현재) | WP11 완료, Solver 계산값 조회 문제와 solver/all 제외 유지. WP9 직접 경로에 응답 연결과 서버 측 완료 조회·비교를 추가했다. 실제 기능 시험 D-1, 자연어 자율 선택 시험 D-2 순으로 분리한다. WP10은 관찰된 업무 문제에 근거해 별도 승인 후 결정한다. |
| 12 | v1.2.0 패키징·운영 반영 | 아래 §6 판정 통과 후 |
| 13 | ~~WP12 (Bridge V8)~~ → 11번으로 이동(개정 19) | 이전 문구(이력): "WP11은 이미 WP9 전 완료해야 하며, WP12는 별도 후속" |
| 14 | WP14 SDK PoC (별도 개발 복사본, **개정 10 착수**) | 250개 기준 Commit에서 분기. Mock 시험 후 CONDITIONAL GO, 실제 Client 검증과 별도 전환 결정 전 병합 금지 |
| 15 | v1.3: WP20 → WP22 → WP21 → WP23 → WP24 → WP25 → WP26 → WP27 → WP28 | 경로 범용화가 설치 자동화의 전제 |

## 6. 회귀 테스트와 완료 판정

### 6.1 공통 회귀 범위

| 구분 | 내용 | 대상 WP |
|---|---|---|
| 단위 테스트 | 기존 57개 전부 통과 + 신규 테스트 | 전체 |
| 정적 검사 | Python 3.14.3 `py_compile` 전체, javac Bridge 컴파일 | 전체 |
| 프로토콜 계약 | initialize(Instructions 동일), tools/list(노출 이름·schema 비교), tools/call, elicitation accept/decline/cancel/timeout/error, notifications/cancelled, ping, UTF-8 한글 왕복 | WP1, 2, 5, 7, 14 |
| 승인·Permit 정책 불변 | 미승인 시 Permit 미생성, 같은 Macro 재제출 거부, 소스 변경 거부, 세션 변경 거부, Java 1회 소비 | 전체 (특히 WP5, 6, 14) |
| 실제 STAR 종단 시험(테스트 복사본) | 조회 1회, 승인 거부 1회, 승인 후 읽기 전용 Macro 실행 1회, Timeout 1회(Permit 미생성), Workflow 1건(변경 + Readback + 평가) | 운영 반영 전 |
| 기존 예제 재검증 | `examples\TEST8-3` 본문을 Readback 전용으로 다시 컴파일(실행하지 않음) | WP3, WP8 |

### 6.2 WP별 완료 판정

| WP | 완료 판정 |
|---|---|
| WP1-A | 승인·거부·취소·Timeout·지연 응답·연결 종료를 모의했을 때 `protocol_diag.jsonl`에 요청 id, Elicitation id, Server Run ID, PID, 종료 사유(cancel 수신 여부 포함), 경과 ms가 기록됨. Macro 소스·폼 내용·사용자 입력 원문·Simulation 이름은 없음. 10 MB 회전과 보관 개수 제한 동작. 로그 쓰기 실패를 주입해도 승인 결과 동일 |
| WP1-B | 사용자가 별도 승인한 실제 재현에서 서버 진단 로그와 Client 로그(사용자가 켠 VS Code wire log 등)를 함께 확인해 **180초 종료 주체(Client/서버/중간 계층)와 제한값을 확정**함. 확정하지 못하면 "미확정"으로 기록하고 완료로 판정하지 않음 |
| WP2 | **개발 완료:** 기존 126개 유지 및 추가 시험 통과, 기본 300초 호환/명시적 150초 적용, monotonic 경계·취소·EOF·중복 응답 안전성, 증빙 부재일 때만 미제출. **실제 Client 검증:** 별도 승인한 격리 시험에서 300초 설정 Client Cancel, 150초 Server APPROVAL_TIMEOUT, 거부 및 후속 조회 확인. 조건 위반 회차는 통과로 숨기지 않고 보존. 운영 기본값 변경은 별도 결정 |
| WP3 | `star.flow`·`star.energy` 및 대표 패키지 import 소스 외부 javac PASSED, 기존 검증 성공 소스 전부 PASSED 유지, Aspect 경고 0, @argfile 경로에 공백·한글이 있어도 통과, 잘못된 설치 경로·누락 JAR·버전 혼합·캐시 무효화 시험 통과. **외부 javac 성공은 STAR 내부 실행 성공이 아님** |
| WP4 | 표본 클래스 20개에서 `jar`·`class_in_jar`가 실제 JAR 스캔 결과와 일치하고, `compile_verified`는 실제 javac 결과가 있을 때만 true |
| WP5 | 기존 87개 유지 및 추가 시험 통과, 동일 옵션의 Tool 이름·Schema·Description 동일, initialize Instructions 동일(version만 변경), dispatch와 `source_integrity` 정의 각 1회. EOF/출력 실패 후 reader 및 서버 종료, stderr 미수신 상태에서도 응답, 로그 실패에도 승인 결과 불변 |
| WP16 | 두 실제 Python 프로세스의 같은/다른 Macro 동시 요청에서 승인 폼 1개, 나머지 APPROVAL_BUSY. 프로세스 종료 후 복구·PID 재사용/stale record·늦은 owner 차단·거부/취소/Timeout/EOF 해제·Lock 실패 시 서버 중단·Permit 직후 crash 보존. 승인 시 operation 정확히 1개. 시간 기반 소유권 탈취 없음 |
| WP6 | 5개 상태 축의 모든 상태 전이를 단위 테스트로 확인, 기존 필드 값이 v1.1.2와 동일(하위 호환 테스트), 실제 실행 1회 후 `evidence_state=COMPLETE`. **개정 8:** 앞의 두 항목은 Mock Bridge로 완료했습니다. 실제 실행 항목은 v1.2 종합 회귀로 이관했으며, D-WP2-02 승인 UI 검증을 먼저 수행해야 합니다. **개정 19:** 실제 V8 단계 B에서 Macro 2회 실행 후 `execution_state=COMPLETED`·`evidence_state=COMPLETE`를 실제 MCP `star_get_macro_execution`으로 확인했습니다(`verification_state=NOT_VERIFIED` 유지) |
| WP7 | 253줄 이상 출력을 도구만으로 끝까지 조회하고, offset 경계 테스트 통과. **개정 9:** Mock 기준으로 다음을 확인했습니다. Request 결합 사본(최대 94행)의 Pagination, 253행 원본의 참고용 전체 조회, 경계·필터·snapshot·동시성·보안 시험. **Request 결합 253행 이상 완전 조회는 V7 구조상 불가하여 WP11로 이관했습니다.** 실제 STAR 대형 출력 종단 검증은 미완료입니다. **개정 19:** V8에서 실제 생성된 B-5 출력(데이터 367행, 조회 레코드 369행)을 D-V8-05 수정 후 실제 MCP Tool로 limit 200/50 전체 조회했습니다. 같은 snapshot으로 원문과 일치했습니다(MCP harness 경유, 실제 Copilot 경유 아님) |
| WP11 | 45개 Region과 300개를 넘는 Boundary를 페이지로 전부 조회, partial 의미 분리. **개정 9 추가:** Request 결합 Macro Receipt를 100행/64 KiB 상한 없이(또는 행 수·SHA를 기록해) 조회할 수 있어야 함(D-WP6-01 잔여) |
| WP8 | 두 부작용 Getter가 Readback에서 차단되고 대체 API가 안내되며, 기존 정상 Readback은 통과 |
| WP9 | 지원 범위의 선언 외 차이는 `UNDECLARED_CHANGE_DETECTED`, 증명 불가 속성은 INCONCLUSIVE 또는 구체적 거부로 통과하지 않음. 개정 23 합성 시험과 보존 TEST C 비교 재생은 실제 STAR 종단 시험이 아니다. 개정 24 TEST D에서는 WP9 미사용이었으나, 이후 D-1 직접 경로 기능 검증에 합격했다. D-2 자율 선택은 미시험이다. |
| WP10 | 중단 Workflow에서 `next_allowed_action`이 정확하고, 폐기 시 모델을 변경하지 않음 |
| WP13 | (정책 결정 후) 만료된 Permit을 Python·Java 모두 거부 |
| WP14 | 별도 개발 복사본에서 계약 테스트 전부, 실제 종단 시험 전부, 동시 조회 중 승인 요청 경쟁 조건 테스트 통과 |
| WP20–22 | 다른 드라이브와 경로(공백·한글 포함)에 설치해도 조회 성공. STAR가 2개 버전 설치된 환경에서 선택 동작 |
| WP23 | 오프라인 PC에서 wheelhouse만으로 venv 구성, hash 검증 실패 시 중단 |
| WP24 | 등록 전후 `ansys-fluent` 항목이 바이트 단위로 동일하고, 쓰기 실패를 주입하면 원본 복원 |
| WP25 | 설치 실패를 주입하면 이전 버전으로 자동 복원, 롤백 명령 1회로 이전 버전 활성화 |
| WP27 | Client별 elicitation·Timeout·progress·Instructions 결과표 작성, 미지원 Client에서 실행 거부 확인 |

## 7. 위험과 대응

| 위험 | 영향 | 대응 |
|---|---|---|
| 전체 Classpath로 비공개 내부 API가 컴파일됨 | 버전 이식성 저하 | JavaDoc 존재 여부를 `class_in_jar`·`compile_verified`와 함께 표시(WP4) |
| 정적 검증·스냅샷 비교를 "안전 보장"으로 오해 | 검토 없이 승인 | WP8·WP9 결과 문구에 "알려진 패턴/조회 범위 한정"을 명시, 사람 검토·승인 유지 |
| 승인 대기를 짧게 하면 사용자가 검토할 시간 부족 | 승인 실패 증가 | 사전에 `star_read_macro`로 검토하는 흐름 유지, 대기시간은 설정값으로 |
| SDK 동시성으로 중복 제출 경쟁 | 정책 위반 가능 | 전역 실행 lock과 경쟁 테스트(WP14) |
| Bridge V8 교체 | STAR 세션 재시작 필요 | v1.2.x로 분리하고 V7과 요청 형식 하위 호환 유지 |
| 전역 설정 병합 실패 | Fluent MCP 중단 | 백업, 바이트 비교, 원자적 쓰기, 자동 복원(WP24) |
| 정책 변경 항목(WP13, WP15) | 승인 체계 변경 | 이번 로드맵에서는 설계만 하고, 사용자 결정 전에는 구현하지 않음 |

## 8. 미결 사항 (사용자 결정 또는 추가 확인 필요)

1. **[사실]** WP1-B 및 WP2 보완 시험에서 약 180초의 Client `-32001`/Server Cancel 경로를 확인했습니다. WP2 150초 설정은 그 전에 구조화된 APPROVAL_TIMEOUT을 반환했고 거부도 확인했습니다. 기본/운영 300초는 유지했습니다. **[미검증]** Client별 timeout 설정 실제 적용, progress 연장, 최초 WP2 승인 경위 및 Timeout UI 혼란은 WP14·WP27 후속입니다. AHP 시작 전후의 UI/gate 시간을 Server 처리시간과 혼동하지 않습니다. 2026-11-25 운영 장애의 원인은 소급 확정하지 않습니다. WP2 최초 무응답 시험의 accepted/QUEUED 경위도 미확정으로 유지합니다(개정 8).
   - **v1.2 실제 STAR Macro 종단 시험 전 필수 (개정 8):** D-WP2-02 승인 UI 검증. 사용자가 누른 버튼, 표시된 폼, Server가 받은 action이 일치하는지 확인합니다.
   - 격리 승인 진단 방식: Java Bridge가 연결되지 않은 격리 Bridge 폴더와 mock heartbeat를 사용합니다. 이 구성에서는 Permit이 생겨도 소비·실행될 수 없습니다. 생성된 기록은 보존하고, WP6 lifecycle로 상태를 확인합니다.
   - 150초는 현재 Copilot 환경의 운영 후보로만 유지합니다. 운영 설정은 변경하지 않았습니다.
   - **진단 전용 승인 방식 검토 (개정 9, 계획만):** 실제 승인 응답을 받아도 Permit·Request·Operation을 만들지 않는 진단 전용 모드를 검토합니다. 예: 별도 Tool 또는 시작 옵션, 폼에 "진단 전용" 명시, 결과는 approval_records에만 기록. 승인 우회 경로가 되지 않도록 다음을 함께 설계해야 합니다.
     - 실행 Tool과 코드 경로 분리
     - Permit 생성 함수 호출이 0회임을 시험으로 고정

     이번에는 구현하지 않았고, 실제 UI 시험도 하지 않았습니다.

     **현재 정정(개정 18):** SDK PoC의 `poc_diagnose_boolean_approval`(`--diagnostic-only`) 및 자체 통신의 진단 전용 launcher/Tool은 **이미 구현·실제 UI 검증 완료**입니다. 일반 실행 Tool 목록과 분리하고 어떤 응답에도 실행 기록을 만들지 않습니다. 자체 통신 구현이 없다는 개정 14 당시 문구는 현재 상태가 아닙니다. B-3의 실제 Timeout 무실행 gate도 충족됐으며 늦은 응답 실제 Client 미검증만 별도로 유지합니다.
2. Permit 시간 만료 도입 여부(WP13, 도입 권장). WP6에서 추가로 결정할 항목:
   - 미소비 orphan Permit의 폐기 기준
   - crash 후 남은 Permit과 Used Permit만 남은 경우의 수동 조사 절차
   - 승인 시도 기록과 만료의 연결
   - `approval_records` 보관 정책
   - **개정 9:** Macro당 최근 200건 조회 한도를 넘는 승인 이력을 어떻게 다룰지. WP6 후속에서는 `APPROVAL_HISTORY_INCOMPLETE` → `UNKNOWN`으로 처리합니다. 시간순 색인 도입 여부도 함께 결정합니다
   - 미소비 Permit과 불확실한 실행 요청(`manual_investigation_required`)의 수동 조사 절차
3. Workflow 묶음 승인 도입 여부(WP15).
4. Bridge V8 전환 시기(STAR 세션 재시작이 필요함).
5. v1.3 대상 PC 범위, 대상 STAR 버전 목록, 오프라인 LLM Client 종류.
6. TEST 9~12의 구체적인 시험 내용(아래 §9).
7. ~~WP11을 WP9보다 앞당길지 여부 (개정 9).~~ **결정 완료(개정 10):** WP11은 WP9의 필수 선행 작업입니다. ~~남은 사항은 WP11의 실제 STAR 종단 gate(D-WP11-01)뿐입니다.~~ **개정 19:** WP11 실제 종단 gate를 충족했습니다(B-9 PASS).
8. **D-WP2-02 완료 방법 (개정 14).** 자체 통신 경로에 진단 전용 비교를 추가해 UI 일치를 확인해야 합니다. 구현과 실제 UI 시험 착수 시점은 사용자의 별도 승인 사항입니다.
   - **개정 15:** 위 비교를 구현하고 실제 UI 시험을 수행했습니다. 현재 승인 안전성 gate는 조건부 통과입니다(Timeout 후 늦은 응답은 실제 미검증, 모의 시험만). 단계 B(실제 Macro 실행)는 D-V8-01 해소와 사용자의 별도 승인이 있어야 착수합니다. 단계 A는 실행 옵션 비활성 조건에서 수행해 합격했습니다.
   - SDK 진단 근거나 기존 승인·Permit 보호로 D-WP2-02를 대체하지 않습니다.
   - **개정 16:** D-V8-01·D-V8-02·D-V8-03을 해소했고 단계 B 절차(B-0~B-9)를 준비했습니다. 단계 B 착수 조건 가운데 남은 것은 사용자의 별도 실행 승인뿐입니다.
   - **개정 17:** 별도 착수 승인 후 B-3에서 Timeout 직후·61초 후 무실행을 확인해 현재 실행 안전성 gate의 잔여 조건을 충족했습니다. 늦은 Yes 실제 Client 처리와 과거 WP2 원인은 계속 미검증·미확정입니다. 단계 B는 D-V8-05로 중단했으며 이 gate 충족이 WP11 전체 완료를 뜻하지 않습니다.
   - ~~**현재 재개 전제:** D-V8-05 최소 수정의 별도 승인, 실제 작성 순서 회귀 및 전체 기존 시험 통과. 보존 증빙으로 읽기 전용 재검증 후 실제 추가 실행 필요성과 별도 승인을 결정합니다.~~ (개정 17 당시 문구)
   - **개정 18:** D-V8-05 수정 승인을 받아 해소했습니다(`4bce6de`). 보존 증빙으로 B-6~B-8 PASS, 추가 실제 실행은 불필요했습니다.
   - **개정 19 현재:** B-9 PASS로 WP11 완료. D-WP2-02는 현재 자체 통신 실행 안전성 gate 충족 상태입니다. 과거 WP2 원인과 실제 Client 늦은 승인 응답은 별도 미확정·미검증으로 유지합니다.

## 9. CAE 기능 검증 범위와 TEST 상태

- **기본 대표 CAE 기능 검증:** TEST 1~12. v1.3.0 사내 배포 전까지 완료하는 것을 목표로 합니다.
- **고급 CAE 자동화 단계:** TEST 13~15. 기본 검증과 분리하며, v1.2/v1.3 완료 판정에 포함하지 않습니다.
- 이번 개정에서 TEST를 새로 실행하지 않았습니다. 상태는 기존 결과보고서와 Commit 기록으로만 판정했습니다.

| TEST | 내용 | 상태 | 근거 |
|---|---|---|---|
| 1~4 | MCP 연결, Elicitation, UTF-8 stdio | 완료로 기록됨 | 별도 보고서 없음. v1.1.1 Stable 백업 보고서에 "근거는 UTF-8 진단 문서와 검증 로그"로 기록되어 있음. 이번에 원본 로그는 다시 확인하지 않음 |
| 5-1 | 승인 거부 경로 | 완료 | 승인거부 테스트 결과 보고서(Stable 백업에 TEST5-1로 보관) |
| 5-2 | 승인 후 실행 | 완료 | `TEST5-2.md` |
| 6, 6-2 | Global Parameter Workflow, 독립 조회 | 완료 | `TEST6.md`, `TEST6-2.md` |
| 7 | MCP_Test_HeatSource Scalar User Field Function 생성 | 완료 | [기존 결과보고서](./Field_Function_MCP_Test_HeatSource_Report.md). TEST 번호 대응은 사용자 확인(2026-11-27); 새 실행 없음 |
| 8-1 | 유체 Region 및 Boundary 조회 | 완료 | [기존 결과보고서](./Fluid_Region_Boundary_Inspection_Report.md). TEST 번호 대응은 사용자 확인(2026-11-27); 새 실행 없음 |
| 8-2 | Coolant_Outlet 압력 0 → 100 Pa | 완료 | [기존 결과보고서](./Coolant_Outlet_Pressure_100Pa_Report.md), Commit `ac0cd3b`·`d397241`. TEST 번호 대응은 사용자 확인(2026-11-27) |
| 8-3 | Coolant_Inlet Mass Flow Rate FF → Constant 0.01 kg/s | **완료** | `TEST8-3_Report.md`, Commit `be44016`·`2f0fc9e`. Workflow 평가 `DECLARED_CONTRACTS_VERIFIED`, 실행 Receipt 4건 모두 BEGIN 1·COMPLETE 1·FAILED 0. 이번 작업에서 다시 실행하지 않음 |
| 8-4 | (로드맵 개정 9에서 별도 항목으로 분리) | **미수행** | 실행 기록 없음. 이번 작업에서 실행하지 않음 |
| 8-5 | (로드맵 개정 9에서 별도 항목으로 분리) | **미수행** | 실행 기록 없음. 이번 작업에서 실행하지 않음 |
| 9~12 | 기본 대표 CAE 기능(내용 정의 필요) | 미수행 | 핵심 시스템 개선(WP) 동안 보류 |
| 13~15 | 고급 CAE 자동화 | 미수행 | 별도 단계 |

## 10. WP 진행 상태

| WP | 상태 (2026-12-04 개정 27 기준, 모두 개발 복사본) |
|---|---|
| WP1-A | **구현 완료** (개발 복사본, 운영 미반영). 73/73 시험 통과. 결과: `STAR_MCP_v120_WP01_Diagnostics_Report.md` |
| WP1-B | **부분 완료** — 실제 Copilot 격리 시험에서 Client `-32001` 및 Server Cancel 수신을 확인. 테스트 후 Permit·Request·Operation 0건, Lock 해제, 개발 Server 종료, 운영 Server·전역 및 사용자 MCP 설정 해시 일치. Client timeout 설정과 progress 연장은 미검증이며, **2026-11-25 운영 장애의 당시 원인은 미확정**. [결과보고서](./STAR_MCP_v120_WP01B_Timeout_Diagnosis_Report.md) |
| WP3 | **개발 완료** (개발 복사본, 운영 미반영). 87/87 시험 통과. 기존 Macro 24개 중 explicit 22개, auto 23개 PASSED. 원래 실패한 소스 1개는 양쪽 모두 FAILED, star.flow import 소스 1개는 auto에서만 PASSED. Aspect 경고 6→0. 운영은 explicit 유지; auto 적용은 별도 승인 필요. 결과: `STAR_MCP_v120_WP03_Classpath_Report.md` |
| WP5 | **개발 완료**, 운영 미반영. 독립 gate 107/107 OK/0. Commit `85bbb20` 및 개인정보 후속 `bc73095`. 기존 누적 121/121 OK/0. WP2 최종 회귀에서 cache 교체 WinError 5 재현 후 사용자 별도 허용으로 `4fddb53` 수정. 후속 포함 161/161 OK/0. [WP5 보고서](./STAR_MCP_v120_WP05_Runtime_Report.md), [후속 근거](./STAR_MCP_v120_WP02_Timeout_Report.md) |
| WP16 | **개발 완료**, 운영 미반영. Commit `c87e57a`, 단계 gate 120/120 OK/0. 실제 다중 프로세스 시험 13개. 구·신버전 혼용 시 승인 단계 보호 보장 안 됨. [결과보고서](./STAR_MCP_v120_WP16_Concurrency_Report.md) |
| WP2 | **개발 완료·실제 Client 핵심 A/B/C 경로 확인**, 운영 미반영. 기본 300초 유지, 150초 후보는 명시적 시험만. 최초 A의 격리 Permit·Request·Operation 각 1건은 보존, 실행 성공으로 판정하지 않음. 별도 승인 보완 A/C 및 B는 0건·Lock 해제·후속 조회 확인. 최종 누적 161/161 OK/0. [결과보고서](./STAR_MCP_v120_WP02_Timeout_Report.md) |
| WP6 | **개발 완료(Mock Bridge 기준)**, 운영 미반영. 코드 Commit `3d4f9c8`. WP6 신규 48개(서버 통합 42, 독립 core 6) 포함 누적 209/209 OK/0. 기존 필드, Tool Schema, Instructions 해시 불변. ~~**실제 STAR 종단 검증은 미완료**(v1.2 종합 회귀, D-WP2-02 선행).~~ **개정 19:** 실제 V8 단계 B의 Macro 2회 실행에서 APPROVED/CONSUMED/COMPLETED/COMPLETE/NOT_VERIFIED를 실제 MCP Lifecycle로 확인했습니다(운영 미반영, NOT_VERIFIED 유지). [결과보고서](./STAR_MCP_v120_WP06_Lifecycle_Report.md). **후속 보완 완료(개정 9):** `69eae13`. 승인·실행 기록이 없을 때 `UNKNOWN`/`UNCERTAIN`으로 판정하고 `execution_basis`를 추가했습니다. 신규 12개, 누적 221/221 OK/0. [후속 보고서](./STAR_MCP_v120_WP06_Followup_Report.md) |
| WP7 | **개발 완료(Mock Bridge 기준)**, 운영 미반영. Commit `442b5f8`. 신규 29개(통합 22, 독립 core 7), 누적 250/250 OK/0. Tool은 31/32/33개이며 기존 Tool은 불변입니다(**개정 19:** WP12 추가로 현재 32/33/34). ~~**Request 결합 대형 출력(94행 초과) 완전 조회는 미해결로 WP11 필수**입니다. 실제 STAR 대형 출력 종단 검증은 미완료입니다.~~ **개정 19:** WP11 V8로 해결했습니다. 실제 생성 B-5 출력 369레코드를 실제 MCP Tool(harness)로 limit 200/50 전체 Pagination하여 원문과 일치했습니다. 실제 Copilot 경유 조회는 미수행입니다. [결과보고서](./STAR_MCP_v120_WP07_Pagination_Report.md) |
| WP8 | 개발 완료(Mock·외부 컴파일 기준). 알려진 두 Getter 차단과 기존 Readback 정책 유지. 실제 구현 파일은 `star_readback_rules.py`(신규)·`star_setting_trials.py`·`macro_workflow.py`이며 초기 계획의 `side_effect_getters.json`은 사용하지 않음(§2 정정). WP12 Snapshot도 두 Getter를 사용하지 않음(정적 시험). [보고서](./STAR_MCP_v120_WP08_Readback_Safety_Report.md) |
| WP4 | 개발 완료. JavaDoc/설치 JAR/적용 Classpath/실제 import 증빙 분리. 20개 실제 클래스 비교, 200건 legacy 응답 보존. WP8·경계 회귀 포함 누적 264/264 OK/0. [보고서](./STAR_MCP_v120_WP04_JavaAPI_Classpath_Report.md) |
| WP9 | **직접 경로 개발·회귀 완료, D-1 실제 STAR 기능 검증 합격**. 최초 승인 취소 후 별도 승인된 재시도에서 성공했다. TEST D에서 WP9는 미사용이며 D-2 자율 선택은 미시험이다. D-1 성공을 D-2 성과에 포함하지 않는다. [연결 보고서](./STAR_MCP_v120_WP9_Workflow_Integration_Report.md), [Benchmark 03](./STAR_MCP_v120_CAE_Usability_Benchmark_03.md), [Benchmark 04](./STAR_MCP_v120_CAE_Usability_Benchmark_04.md) |
| WP10 | **미착수**. D-1과 D-2에서 승인 후 대기·중단 처리나 반복 호출이 실제 병목으로 확인되면, 기존 증빙을 사용하는 다음 단계·중단 상태의 최소 표준화만 우선 검토한다. 별도 승인 전 구현하지 않는다. |
| WP11 | **완료(개정 19)**. B-0~B-8(개정 17·18) 및 B-9 시험 STAR 종료 확인 PASS. 실제 JAR 컴파일·단계 A·실제 Copilot/GUI 대조·승인/거부/Timeout 안전성·Macro 2회 실행·Permit 소비·대형 Receipt·실제 MCP 전체 Pagination(harness)·결합·Lifecycle 합격. NOT_VERIFIED 유지. 수정된 출력 Tool의 실제 Copilot 사용은 미수행(필수 기준 아님). 2,000자 초과 단일행 미지원 유지. [최종 보고서](./STAR_MCP_v120_WP11_Final_Report.md), [D-V8-05 수정](./STAR_MCP_v120_D_V8_05_Fix_Report.md), [단계 B](./STAR_MCP_v120_V8_StageB_EndToEnd_Report.md), [종단 계획](./STAR_MCP_v120_V8_EndToEnd_Test_Plan.md) |
| WP21 / WP21-A | **WP21-A 개발 완료 및 실제 GUI Root 전달·digest 검증 완료**(개정 15 단계 A: 실제 GUI JVM이 `-jvmargs -Dstar.bridge.base` 수신, Python/Java digest 일치; 개정 16에서 완료로 갱신). 공백 경로 전달 불가(D-WP21-03), 한글 Root 미검증. **WP21 설치 시스템 연계는 미착수**(v1.3). [보고서](./STAR_MCP_v120_WP21A_BridgeRoot_Report.md), [연결 절차](./STAR_MCP_v120_V8_Connection_Preflight_Report.md) |
| WP12 | 개발 Commit `491a5d4`: `snapshot_v1`, `star_get_settings_snapshot`, D-V8-04. 기존 live 검증 조건부 합격(5 scope COMPLETE; solver/all INCOMPLETE). D-WP12-01 수정 후 Benchmark에서 Solver 재조회가 여전히 CALL_FAILED였고 solver/all은 INCOMPLETE; WP9 지원 범위를 확대하지 않았다. Copilot 경유 조회는 A·C에서 관측했다. [Snapshot 보고서](./STAR_MCP_v120_WP12_Snapshot_Report.md), [수정 보고서](./STAR_MCP_v120_D_WP12_01_Fix_Report.md), [Benchmark](./STAR_MCP_v120_CAE_Usability_Benchmark_01.md) |
| WP13, WP15 | 미착수 (정책 결정 대기) |
| WP14 | 별도 `wp14-sdk-poc` PoC. 진단 기록 보완 후 271/271 OK/0. 실제 Copilot 진단 전용 UI-1~UI-6 수행: Yes/No Submit, Esc cancel, Chat Stop, 150초 Timeout 모두 UI와 Server가 일치하고 실행 기록 0건. decline은 UI에 없고 늦은 응답은 재현 불가. 실행 Tool 실제 비교·progress·300초는 미검증. **CONDITIONAL GO**, 병합/운영 전환 보류. [UI 검증](./STAR_MCP_v120_WP14_UI_Validation_Report.md). [보고서](./STAR_MCP_v120_WP14_SDK_PoC_Report.md) |
| WP20, WP22~WP28 | 미착수 (PHASE 4 전체 계획 유지; WP21-A는 위에 별도 표시) |

> **Tool 개수(개정 21 현재): 기본 34개, 실행 허용 35개, 실행+stop 허용 36개.** WP7의 `star_get_macro_output`, WP12의 `star_get_settings_snapshot`, WP9의 두 change-verification Tool이 추가되었습니다.
>
> 이전(WP7~WP11 당시) 문구: Tool 개수: 기본 31개, 실행 허용 32개, 실행+stop 허용 33개. 신규 Tool은 `star_get_macro_output` 1개입니다. WP11은 기존 6개 live inspection Tool에만 선택적 V8 pagination 인자 3개를 추가했으며, Tool 이름·노출 수·Instructions 및 그 밖의 기존 Tool Schema는 유지합니다.

WP1-A와 WP3의 결과는 각 결과보고서(`STAR_MCP_v120_WP01_Diagnostics_Report.md`, `STAR_MCP_v120_WP03_Classpath_Report.md`)에 기록하고, 이 표를 갱신합니다.

### 기록 정정 근거 (개정 3)

- [사실] 동일 실행 옵션으로 운영/개발 서버의 `initialize`와 Tool 이름·순서·입력 Schema·Description 전체가 일치한다. 기본 옵션 30개, `--allow-macro-execution`만 추가하면 31개, 여기에 `--allow-stop`까지 추가하면 32개다. 31번째 차이는 `star_review_and_submit_macro`의 조건부 노출이며 새 Tool 추가가 아니다. 직접 실행 Tool은 모든 옵션에서 차단된다.
- [사실] 이전 운영 보고서의 30개는 기본 옵션 수와 일치한다. 당시 실제 실행 옵션/Client 캐시를 이 수만으로 확정할 수는 없다. WP1/WP3의 31개는 실행 허용 옵션을 사용한 비교였다. WP7의 “31개” 계획도 기본 옵션 기준이며 실행 허용 시에는 32개가 된다.
- [사실] WP3 원본 보고서 §5.4 표는 16+6=22개 explicit 성공, 16+6+1=23개 auto 성공을 기록한다. “원래 성공한 23개”라는 이전 요약은 explicit 성공 수로 읽으면 부정확하므로 정정했다.
- [사실] 변경 전 시험 러너를 별도 `powershell.exe -File`로 실행하면 87/87 OK, 실제 종료 코드 0이다. 이전 도구의 1/-1 표시는 unittest 실패의 증거가 아니다. Windows PowerShell에서 `ErrorActionPreference=Stop` 및 native stderr `2>&1` 조합은 정상 stderr 출력도 종료 코드 1로 만들 수 있음을 격리 시험으로 재현했다. 러너의 native 호출 구간만 Continue로 제한하고 `$LASTEXITCODE`를 반환한다. 성공 시험 0, 의도적 실패 시험 1, stderr 존재와 무관함을 별도 프로세스로 검증했다(`test_runner_exit.py`, 2개 시험). 원래 과거 호출의 모든 래퍼 상태까지 확정한 것은 아니다.

### 신규 문제 및 수정 시점

| 문제 ID | 근거 및 처리 |
|---|---|
| I-21 | stderr 정지·공용 로그 회전 경쟁. WP5 비차단 stderr/프로세스별 로그로 수정. 시작 횟수에 따른 총 보관량은 WP25 |
| I-22 | WP3 cache 공용 `.tmp`를 4프로세스가 교체할 때 3건 실패. WP5 writer별 temp로 수정·경쟁 시험 통과 |
| I-23 | unknown version/class directory/wildcard의 완전한 버전 검증은 여전히 미지원. WP4에서 로컬 엔트리/manifest 및 클래스 내용 검사·증빙 키를 보강했으나 버전 미확인 입력은 경고 유지. WP22·WP27 및 운영 auto 적용 전 재검토 |
| I-24 | 숫자 ID 및 잘못된 Client metadata도 민감정보가 될 수 있음. WP5 후속 `bc73095`에서 JSON 타입을 구분하는 ID hash 및 metadata 형식 제한. 누적 121개 OK/0 |
| D-WP1B-01 | `time_utc`가 `<redacted:str:29>`로 기록되어 진단 시각 상관분석이 불가능. 유효한 ISO-8601 UTC만 보존하도록 `star_diagnostics.py`를 수정하고 회귀 시험 추가. 기존 마스킹 로그는 복구 불가; WP1-B 보고서 §7 |
| D-WP1B-02 | 배포 점검에서 `wp1b_correlate.py`가 Server `elicitation_id` 원문을 출력하는 문제 발견. ID 해시 출력 및 원문 미노출 회귀 검증 추가; WP1-B 보고서 §7 |
| D-WP2-01 | 진단기의 legacy `timed_out` 문자열 표식이 Server Timeout도 true로 표시. WP2에서 별도 Client/Server Timeout 분류 및 3개 시험 추가 |
| D-WP2-02 | 최초 실제 A가 accepted/QUEUED, C는 거부 대신 Timeout. 격리 제출 기록 보존, 사용자 별도 승인·신규 ID로 보완. 승인 경위/UI는 WP27. **개정 8:** v1.2 실제 STAR Macro 종단 시험 전 필수 검증으로 추가했습니다. 경위는 미확정이며, 합성 fixture에서 lifecycle은 QUEUED + 수동 조사로 표시합니다(WP6). **개정 12:** SDK 진단 전용 Yes 1건만 일치 확인했으며 전체 gate는 미해결입니다. **개정 14:** SDK 진단 경로에서 accept true/false, cancel, 요청 취소, Timeout 일치를 확인해 **부분 해결**로 판정합니다. 자체 통신 경로의 UI 일치와 최초 경위는 미확정입니다(§8-8). **개정 15:** 자체 통신 진단 전용 실제 UI에서 도달 가능한 경로가 모두 일치하고 실행 기록이 0건이어서 **현재 승인 안전성 gate는 조건부 통과**입니다. Timeout 후 늦은 응답 처리는 실제 Client에서 재현 불가로 미검증이며(모의 시험만), 단계 B 승인 시 확인할 잔여 조건입니다. 최초 WP2 경위는 미확정 잔여로 둡니다. **개정 16:** 상태 변경 없음(조건부 통과). D-V8-01·D-V8-02 해소로 단계 B의 기술적 전제가 충족됐고, 잔여 조건은 B-3(150초 Timeout 후 Permit·실행 Request·Operation 증가 0, 지연 재확인)에서 확인합니다 |
| D-WP2-03 | AHP 시작과 Server 수신 사이 지연 및 사용자 A 화면 혼란. 전체 Agent gate 시간과 Server deadline을 구분. WP14·WP27 실제 설정/progress/UI 시험 |
| D-WP2-04 (I-22 후속) | 기존 4프로세스 cache 교체 시험 실패, os.replace WinError 5/errno 13 확인. 사용자 별도 허용 WP5 후속에서 cache 교체만 최대 1초 bounded 처리. 오류 보고·Classpath 선택 불변, 기존 시험 유지 |
| D-WP6-01 | Bridge V7 Receipt 사본은 최대 100행이며 COMPLETE/FAILED가 누락될 수 있어 UNKNOWN 처리합니다. WP11은 V8에 request-bound Receipt·행/byte 수·SHA 및 pagination completeness를 구현했으나 실제 STAR GUI 종단 검증은 남았습니다. V7 기록을 V8로 소급 승격하지 않습니다 |
| D-WP6-02 | WP6 이전 Macro와 v1.1.2 운영 기록에는 승인 시도 기록이 없어 과거 `approval_state`를 복원할 수 없습니다. 설계상 UNKNOWN으로 유지하며 복원하지 않습니다 |
| D-WP6-03 | `approval_records` 보관 상한·정리 정책이 없습니다(조회는 Macro당 최근 200건). WP25, 정책은 WP13과 함께 결정 |
| D-WP6-04 | Universal 평가의 step 상태가 change·readback Request에 함께 적용됩니다. step 내부 구분은 WP9·WP10에서 검토 |
| D-WP6-05 | Python `splitlines()`와 Java 행 경계 차이. Lifecycle은 `69eae13`에서 해결했고 `macro_async._evidence`는 동일한 `star_lifecycle.split_lines`를 재사용합니다. WP11 V8에서도 이 helper를 사용합니다. V7 64 KiB 증빙 파일 상한은 D-WP7-01로 분리 유지 |
| D-WP6-06 | 승인 기록 부재·불완전을 `NOT_REQUESTED`로, 제출 기록 소실을 `NOT_SUBMITTED`로 판정하던 문제입니다. WP6 후속(`69eae13`)에서 수정했습니다(`APPROVAL_RECORD_ABSENT`, `APPROVAL_HISTORY_INCOMPLETE`, `SUBMISSION_RECORDS_MISSING`, `RECEIPT_WITHOUT_OPERATION`, `REQUEST_HISTORY_INCOMPLETE`) |
| D-WP7-01 | 235 KiB 예시는 V7 원본 크기 gate를 생략한 **합성 fixture**. V7은 원본 >65536 bytes를 복사하지 않지만, 허용 크기 이하 Receipt도 Request header/`macro_` 접두사로 Python lifecycle 64 KiB 파일 상한을 넘을 수 있습니다. V7은 UNKNOWN 유지, V8은 별도 hash/row/byte 계약. Actual V7/V8 STAR 비교 미검증 |
| D-WP8-01 | denylist/정규식은 타입·상속·간접 helper의 전체 부작용을 검증하지 못함. 미확인 receiver는 보수 차단, 기존 승인 유지. WP27 한계 문서화; 검증 통과를 안전성 인증으로 사용하지 않음 |
| D-WP4-01 | unknown-version/wildcard/class directory/중첩 타입/manifest URL의 완전한 클래스·버전 해석 미지원. I-23 유지, WP22·WP27 후속. import 증빙은 메서드 시그니처 증빙이 아님 |
| D-WP14-01 | SDK 기본 stdio는 UTF-8 replace이나 PoC는 strict decoder로 malformed UTF-8 frame 전체를 거부하며 승인 우회 회귀 시험 통과. 모든 malformed framing/OS 조합 및 실제 Copilot의 나머지 UI/progress는 미검증. 추가 UI 시험은 별도 사용자 승인 필요 |
| D-WP11-01 | 실제 설치 JAR 컴파일·GUI property/Root digest·Inspection Pagination·Macro 실행/live evidence·수정 후 MCP 전체 출력/결합/Lifecycle은 확인 완료(개정 18). 미완료는 B-9 STAR 종료, 수정 Tool 실제 Copilot 사용 및 장시간 안정성 등이다. GUI 수신/live evidence를 미검증으로 쓰던 문구는 현재 상태가 아니다. WP11 전체 완료와 운영 배포는 아직 별도 gate. **개정 19:** B-9 PASS로 WP11 완료. 운영 배포는 별도 gate 유지. 수정 Tool 실제 Copilot 사용·장시간 안정성은 미검증으로 유지 |
| D-WP21-01 | 설치 런처의 `-jvmargs`/`-D` 및 별도 userdir 지원을 소스·순수 함수 시험으로 확인. **개정 15:** 실제 GUI JVM이 무공백 ASCII 절대 Root property를 수신하고 Python/Java digest가 일치함을 확인(해결). 한글 Root는 미검증; 운영 불변 |
| D-V8-01 | **해소(개정 16, `fcef2fc`)**. 수정 전에는 자체 통신 `source_integrity`가 `bridge_version != "7"`이면 거부했습니다(`macro_async`는 7/8 허용, V8 Root 검사 없음).<br>수정: 공통 `_execution_session`(V7/V8 정확 일치, 그 외 fail-closed, V8 Root digest 필수)과 `session_identity`를 승인 전후와 최종 제출(Queue Lock 안)에서 비교합니다.<br>Heartbeat·Session·Simulation·SHA·Permit·Lock 검사는 유지합니다. 신규 13개 시험. 실제 V8 실행 검증은 단계 B |
| D-V8-02 | **해소(개정 16, `ff8b587`, 사용자 승인)**. `submission_evidence`가 모든 `.req`에 macro_id를 요구해서, 조회 Request가 있는 Root에서는 거부·Timeout·취소가 `SUBMISSION_UNCERTAIN`/`submitted=null`로 바뀌었습니다(fail-safe이나 판정 왜곡).<br>수정: `action=execute_approved_macro`인 요청만 근거로 검사하고, 형식 오류·읽기 실패·크기 초과는 계속 fail-closed로 처리합니다. 신규 3개 시험 |
| D-V8-03 | **해소(개정 16, `e58fd3c`)**. Instructions 2곳이 "V7"만 표시하고 `star_get_macro_output` 설명에 V8 완전성 조건이 없었습니다.<br>수정: 버전 토큰만 "V7/V8"로 바꾸고, V8은 Receipt 행 수·바이트 수·SHA-256이 검증될 때만 완전하다는 안내를 추가했습니다. 계약 시험은 그 토큰 1개만 되돌린 뒤 기존 고정 SHA-256과 비교합니다(계약 강도 유지). Tool 이름·노출 수·Schema는 바뀌지 않았습니다. SDK PoC는 변경하지 않았습니다 |
| D-V8-04 | **해소(개정 19, `491a5d4`). 개정 20: 실제 STAR 확인**(values EMPTY 317/OK 4, conditions OK 315/EMPTY 6, `star_inspect_boundary`와 일치, 실제 실패 표본 없음 → METHOD_MISSING/CALL_FAILED 경로는 Mock 근거 유지). 개정 19 당시: Mock API·실제 JAR 컴파일 기준, 실제 STAR 미검증. `star_inspect_boundary` 상세와 Snapshot이 OK/EMPTY/METHOD_MISSING/CALL_FAILED/INCOMPLETE를 구분합니다. 수정 전 같은 harness에서 CALL_FAILED와 METHOD_MISSING이 모두 "getValues unavailable"로 구분 불가했던 것을 재현했습니다. B-5의 values=0 317개/values>0 4개는 참고 증빙일 뿐입니다. 빈 Value 컬렉션을 전체 상세 완전성으로 확대하지 않습니다.<br>이전(개정 18) 문구: WP12 후속 유지. 동일 Boundary의 conditions=2, values=0을 B-5 원문에서 확인해 정상 빈 컬렉션 가능성을 뒷받침했다. 상세 전체 완전성을 증명한 것은 아니다. 경고 코드 분리(METHOD_MISSING/CALL_FAILED/EMPTY)·조회 개선은 미구현. 전체 Boundary 목록 완전성과 개별 속성 완전성을 구분 |
| D-V8-05 | **해소(개정 18, `4bce6de`)**. HEADER/BODY/TRAILER 상태로 실제 writer 후행 완전성 metadata를 검증. 기존 완전한 선행 블록은 호환 유지하고 split/중복/충돌·손상·잘림은 거부. Lifecycle은 같은 V8 helper 재사용, Java/승인 정책 불변. 실제 Java writer harness 포함 전체 314/314 OK/0. 보존 B-4/B-5의 실제 MCP 전체 Pagination·결합·Lifecycle 합격. 최초 SOURCE_CORRUPT는 개정 17 이력으로 보존 |
| D-WP21-02 | 미연결 개발 MCP의 `MISSING` 안내 문자열이 V7 파일명을 표시함. V8 미지원 판정이 아닌 legacy 문구로 기록. **개정 16:** D-V8-01 수정 범위에서 "BridgeLiveProbeV7.java or BridgeLiveProbeV8.java"로 정리(해소). Instructions의 V7 표현도 D-V8-03(`e58fd3c`)에서 해소 |
| D-WP21-03 | 설치 런처가 `-jvmargs` 값을 공백으로 분할(`value.split()`)하므로 공백 포함 Root는 전달 불가. 한글 Root 전달은 미검증. 시험 Root는 무공백 ASCII로 유지하고, WP21 설치 연계 때 Root 경로 검증 정책으로 처리합니다. 대안 방식은 구현하지 않음 |
| D-WP14-02 | VS Code Copilot elicitation 폼에는 decline 버튼이 없습니다(Yes/No + Submit, Esc=cancel). Server Timeout 시 폼이 자동 제거되어 실제 Client에서 늦은 응답은 재현할 수 없습니다. decline·늦은 응답은 Mock 시험으로만 검증되며, Server는 모두 비승인으로 처리합니다 |
| D-WP14-03 | 기존 SDK 진단 initialize 기록이 adapter의 합성 요청에서 나왔고, 진단 시작·종료·늦은 응답 기록이 없었습니다. SDK PoC에서 diagnostic-only 경로에 한해 보완하고 시험 2개를 추가했습니다(271/271). 공개 일반화 adapter에는 미반영(비공개 Runtime 없이 검증 불가) |

### 개정 17의 기존 문제 상태 갱신

- D-WP2-02: B-2 거부와 B-3 150초 Timeout 직후·61초 후 무실행을 실제 환경에서 확인해 이번 현재 실행 안전성 gate 잔여 조건 충족. 최초 WP2 원인 미확정·늦은 응답 실제 Client 미검증은 남긴다.
- D-WP11-01: 실제 GUI Root·Heartbeat·Stage A 및 Macro 2회 실행 증빙은 확인했으나, 출력 Tool 전체 조회는 D-V8-05 때문에 실패했다. WP11 최종 완료가 아니다.
- D-V8-04: 같은 Session의 동일 Boundary가 conditions=2, values=0임을 실제 B-5 원문으로 확인했다. 정상적으로 비어 있을 가능성 근거일 뿐 상세 완전성 확정은 아니다. 전체 Boundary 중 values=0은 317개, values>0은 4개이며 다른 4개 상세 실패를 추정하지 않는다. 상세 경고 분리·개선은 WP12 유지.
- WP6·WP7: 실제 실행 COMPLETED와 증빙 COMPLETE는 관찰했지만 실제 출력 Tool Pagination은 실패했다. 기존 Mock 완료 상태를 전체 실제 종단 완료로 승격하지 않는다.

### 개정 18의 현재 문제 상태

- D-WP2-02: **현재 자체 통신 실행 안전성 gate 충족**. 위 개정 8~16의 미해결/조건부 문구는 당시 이력이다. 최초 WP2 원인과 실제 Client 늦은 승인 응답 미검증은 별도 유지.
- WP6·WP7/WP11 조회: 보존된 실제 실행을 수정된 MCP Tool로 전체 조회·결합·Lifecycle 확인했다. 직접 파일 계산과 실제 Tool 결과를 구분하며 NOT_VERIFIED를 독립 검증 완료로 승격하지 않는다.
- WP11 전체 완료: B-9 시험 STAR 종료 미확인으로 보류. 종료 완료 조건을 삭제하지 않는다. 수정된 출력 Tool의 실제 Copilot 사용은 별도 미수행.
- 다음 개발: WP11 최종 gate 후 WP12 → WP9 → WP10 우선 검토. WP12·WP9·WP10·WP13·WP15는 이번에 구현하지 않았다.

### 개정 19의 현재 문제 상태

- WP11: **완료**. 위 개정 18의 "B-9 종료 미확인으로 보류"는 당시 이력입니다. 종료 조건은 삭제하지 않고 B-9 PASS로 충족했습니다.
- D-V8-04: **해소(WP12, 실제 STAR 미검증)**. 실제 GUI에서 상태 분리 재확인은 [WP12 실제 검증 계획](./STAR_MCP_v120_WP12_Live_Test_Plan.md)에 포함했습니다.
- WP12 Snapshot 제약: Java `SNAPSHOT_MAX_OBJECTS` 잘림은 Python 계약 시험으로만 확인했습니다. 실제 STAR API 동작(Mock과의 차이)과 실제 모델 대규모 Snapshot 성능은 미검증입니다.
- 다음 개발: WP12 실제 STAR 검증(사용자 승인 후) → WP9 → WP10. WP9·WP10·WP13·WP15는 이번에 구현하지 않았습니다.

### 개정 20의 현재 문제 상태

| 문제 ID | 상태 |
|---|---|
| D-WP12-01 (신규) | 실제 STAR에서 Implicit Unsteady Solver `time_step_value`의 `getValue()`가 CALL_FAILED입니다(Definition·단위는 OK, GUI 표시값 0.2 s). Bridge `probe()`가 예외 클래스·메시지를 기록하지 않아 원인을 확정할 수 없습니다. 같은 경로의 식 기반 Global Parameter 값은 정상이므로 "식 정의"만으로 설명되지 않습니다. Report 의존 Field Function 평가 거부는 **가설**입니다. 결과적으로 solver·all scope가 INCOMPLETE입니다(계약대로 동작). 최소 수정: CALL_FAILED 진단 필드(예외·root cause 클래스) 추가와 파생 계산값 분류 검토. **사용자 승인 전 미구현** |
| D-WP12-02 (신규, 지원 범위) | 실제 모델에서 UNSUPPORTED는 9건입니다(Stopping criterion 6, BackflowSpecification 1, BlendedWallFunction 계열 value 2). Physics Model 속성, Vector·Table Profile, UFF Dimension, GP Dimension은 읽지 않습니다. 구현 결함이 아니라 1차 지원 범위 한계이며, WP9는 이들을 "비교 불가"로 처리해야 합니다 |
| D-WP12-03 (신규, 계약 명확화) | `snapshot_id`는 저장된 불변 Snapshot이 아니라 매 요청 재수집한 스트림의 SHA-256입니다. 원자적 Snapshot은 입증되지 않았습니다. 페이지당 비용은 전체 재수집 비용(약 0.75 s)입니다. WP9 신선도 판정 계약은 WP12 보고서 §11.4에 있습니다 |
| D-V8-04 | 실제 STAR에서 EMPTY/OK 분리 확인. 실패 경로는 Mock 근거 유지 |
| 운영 V7 Heartbeat | 운영 V7 Bridge가 24시간 한도로 자체 정지했습니다(14:55:05, WP12 시험 전). 결함이 아닌 설계상 동작이지만, WP12 L-9의 "운영 Heartbeat 유지" 조건은 **미충족**입니다(16:12 재확인도 STOPPED). 사용자가 V7 Macro를 다시 재생하고 Heartbeat 갱신·`star_bridge_status` online을 확인하면 해소됩니다 |

- 다음 개발 후보: (a) D-WP12-01 최소 수정(별도 승인) 또는 (b) WP9 착수(COMPLETE scope 한정, 별도 승인). WP10·WP13·WP14 병합·WP15·PHASE 4 WP20~28 계획은 유지합니다.
