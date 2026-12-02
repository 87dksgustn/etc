# STAR-MCP v1.2.0 — Bridge V8 실제 STAR 종단 시험 계획

- 작성일: 2026-12-01 (2026-12-02 개정: D-V8-05 해소, 보존 증빙 B-6~B-8 합격 및 B-9 잔여 조건 반영. 2026-12-02 후속: B-9 PASS, 단계 B 완료, WP11 완료)
- 상태
  - **단계 A(E2E-0~E2E-5) 합격**: [V8 실제 연결 보고서](./STAR_MCP_v120_V8_Live_Connection_Report.md)
    - GUI 트리 표본 5건 대조와 실제 Copilot 채팅 경유 연결·ping은 이번 B-0에서 확인했습니다.
  - **단계 B(B-0~B-9) 완료**: B-6~B-8은 보존 증빙으로 합격했습니다. B-9 시험 STAR 종료는 읽기 전용 재확인으로 PASS입니다([단계 B 보고서 §13](./STAR_MCP_v120_V8_StageB_EndToEnd_Report.md), [WP11 최종 보고서](./STAR_MCP_v120_WP11_Final_Report.md)). B-0~B-5 재실행은 없습니다. 수정된 출력 Tool의 실제 Copilot 사용은 미수행입니다(필수 기준 아님). [수정 보고서](./STAR_MCP_v120_D_V8_05_Fix_Report.md)
  - 이전 상태(이력): "단계 B의 B-6~B-8은 보존 증빙으로 합격, 전체 완료는 B-9 때문에 보류".
- 이 계획은 두 단계로 나눕니다.

| 단계 | 범위 | 착수 조건 |
|---|---|---|
| A. V8 연결 및 읽기 전용 조회 | E2E-0~E2E-5: GUI 시작, V8 초기화, Root property 수신, Heartbeat·Session, Simulation 조회, Region·Boundary Pagination | 실제 JAR 외부 컴파일 성공(충족). 실행·stop 옵션 비활성, 빈 시험 Root, 운영 Root와 분리, 다른 실행 허용 Server가 시험 Root를 쓰지 않음, 폐기 가능한 사본 사용·저장 금지, 사용자 승인(충족). **D-WP2-02와 독립** |
| B. Macro 실행 종단 | E2E-6~E2E-11: 승인, Permit 생성·소비, Macro 실행, Receipt, Lifecycle, Pagination | 현재 실행 안전성 gate 충족. D-V8-01~03 및 D-V8-05 해소, 최신 회귀 314/314 OK/0. 사용자 착수·최소 수정 승인 획득. 보존 기록으로 B-6~B-8 확인, 새 실행 승인 범위 없음. ~~B-9 STAR 종료 확인은 여전히 미완료~~ → **B-9 PASS(2026-12-02 후속), 단계 B 완료** |

- 단계 B 현재 조건(2026-12-02 후속): **완료**. 이전 문구(이력): "B-3의 현재 안전성 gate는 충족, 늦은 Yes 실제 Client와 최초 WP2 원인은 별도 미검증/미확정. D-V8-05 수정은 승인·완료했고 보존 증빙으로 조회 계약을 충족했습니다. 남은 필수 종료 조건은 B-9이며 B-0~B-5 반복은 필요하지 않습니다." 늦은 Yes 실제 Client와 최초 WP2 원인은 계속 미검증·미확정입니다.

- 단계 A가 D-WP2-02와 독립인 근거
  - 실행 옵션이 없으면 승인 Tool이 노출되지 않고, 호출해도 거부됩니다.
  - Permit은 승인 경로의 `create_permit`만 만들 수 있습니다.
  - V8은 APPROVED Permit과 Macro 파일이 모두 있어야만 Macro를 실행합니다.
  - 상세: 연결 보고서 §2

- (이전 착수 조건 기록) 처음 작성 당시에는 D-WP2-02가 미충족이었고, 전체 E2E를 한 단계로 묶어 다루었습니다.
- 대상 Runtime: 자체 통신 개발 복사본 `C:\STARMCP\development\STAR_MCP_v120` (SDK PoC는 사용하지 않음)
- 대상 STAR: 21.04.009-R8. 운영 STAR 세션과 운영 Bridge V7에는 붙지 않습니다.

## 1. 격리 원칙

| 구분 | 시험값 | 운영값(변경 금지) |
|---|---|---|
| Bridge Root | `C:\STARMCP\development\STAR_MCP_v120_bridge_v8_test` (무공백 ASCII) | `C:\STARMCP\star_bridge` |
| STAR Client userdir | `C:\STARMCP\development\STAR_MCP_v120_v8_client` | 기본 Client 디렉터리 |
| VS Code Workspace | `C:\STARMCP\development\STAR_MCP_v120_v8_workspace` (별도 창) | 기존 STAR Workspace |
| MCP 등록 | Workspace `.vscode\mcp.json`의 `starccm-v8-dev` | 전역 `starccm-local` |
| Bridge Macro | 개발 `runtime\BridgeLiveProbeV8.java` | `BridgeLiveProbeV7.java` |
| Simulation | 사용자가 준비한 **시험용 사본**(Region 45개 이상, Boundary 300개 이상) | 운영 모델 |

- 시험 Simulation은 운영 파일을 덮어쓰지 않도록 별도 파일명으로 엽니다. **시험 중 저장하지 않습니다.** 종료 시 "저장하지 않음"을 선택합니다.
- Solver는 실행하지 않습니다. Macro는 읽기 전용 조회 Macro만 사용합니다.
- 시험 시작 전과 종료 후에 운영 SHA-256 4종(Server, V7, 전역 MCP, 사용자 MCP)을 대조합니다.
- 진단 로그, Receipt, 출력에는 모델 정보가 포함될 수 있으므로 로컬 제한 폴더에 보존하고 Git에 넣지 않습니다.

## 2. 시험 절차

각 단계의 합격 기준을 충족하지 못하면 그 단계에서 중단하고 기록을 보존합니다. 자동 재시도, 재승인, 재제출은 하지 않습니다.

### E2E-0. 사전 상태

- 운영 해시 4종 일치. 시험 Root, client userdir, 시험 Workspace가 비어 있거나 신규 상태
- 개발 Runtime 전체 회귀 통과(최신 Commit 기준) 및 Tool 수 31/32/33 확인

### E2E-1. V8 Bridge Root 설정 (사용자 조작)

1. 사용자가 PowerShell에서 **새 STAR GUI**를 실행합니다(기존 세션에 붙지 않음).
   ```powershell
   $Install  = 'C:\Program Files\Siemens\21.04.009-R8'
   $TestRoot = 'C:\STARMCP\development\STAR_MCP_v120_bridge_v8_test'
   $ClientDir = 'C:\STARMCP\development\STAR_MCP_v120_v8_client'
   & (Join-Path $Install 'STAR-CCM+21.04.009-R8\star\bin\starccm+.bat') -noini -nbuserdir $ClientDir -jvmargs "-Dstar.bridge.base=$TestRoot"
   ```
2. 새 GUI에서 시험용 Simulation 사본을 엽니다.
3. File > Macro > Play Macro로 `C:\STARMCP\development\STAR_MCP_v120\runtime\BridgeLiveProbeV8.java`를 재생합니다.

- 합격 기준
  - 출력창에 `star.bridge.base must be set` 거부 메시지가 없음
  - 시험 Root에 `requests`, `results`, `processed`, `state` 폴더 생성
  - 운영 Root에는 새 파일 0건
- 불합격 시: 거부 메시지가 나오면 property 미수신(D-WP21-01 실패)으로 기록하고 중단합니다.

### E2E-2. 연결 및 Heartbeat

- 별도 VS Code 창에서 시험 Workspace를 엽니다. `starccm-v8-dev`는 실행 옵션 없이(31개 Tool) 시작합니다.
  - `--bridge-dir`와 env `STAR_BRIDGE_DIR`는 같은 시험 Root로 지정합니다.
- Tool 선택기에서 `starccm-v8-dev`만 활성화합니다. 운영 `starccm-local`은 이 채팅에서 제외합니다.
- `star_bridge_status`
  - 합격 기준: `online=true`, `bridge_version=8`, heartbeat 간격이 설정값 이내
- `star_ping`
  - 합격 기준: Request/Result 1쌍, Result의 session·request_id 일치

### E2E-3. Session 및 Root digest

- 합격 기준
  - `star_bridge_status`의 `bridge_root_sha256`이 Python 계산값과 일치
  - `ROOT_MISMATCH` 없음
  - Bridge Session ID가 이후 모든 Result에서 동일
- 대조 시험: 일부러 다른 Root로 MCP를 시작한 상태(별도 Workspace 재시작)를 만들어 `ROOT_MISMATCH`가 반환되는지 확인합니다. 선택 항목이며 실행 전에 별도로 승인을 받습니다.

### E2E-4. Simulation·Region·Boundary 조회

- `star_inspect_simulation`, `star_inspect_region`, `star_inspect_boundary`, `star_inspect_physics`, `star_inspect_solver`로 기본 정보를 조회합니다.
- 합격 기준
  - lookup 오류가 구조화되어 반환됨
  - 값을 추측해 채우지 않음
  - Region·Boundary 이름이 GUI 트리와 일치(사용자 표본 대조 5건 이상)

### E2E-5. 대형 Pagination (Region 45개 이상, Boundary 300개 이상)

- `star_inspect_simulation`을 V8 pagination 인자(`offset`, `limit` 1~200, `snapshot_id`)로 순회합니다.
  - 첫 페이지에서 받은 `snapshot_id`를 이후 모든 페이지에 지정하고, `has_more=false`가 될 때까지 진행합니다.
- 합격 기준
  - 전체 Region·Boundary 수가 GUI 개수와 일치
  - 페이지 연결 결과에 중복·누락 0
  - 행 번호가 연속됨
  - 순회 중 `SNAPSHOT_CHANGED` 없음
  - `partial`/잘림 표식 없음
- 변경 감지 확인(선택, 별도 승인): 순회 도중 GUI에서 Boundary 이름을 바꾸면 Simulation이 변경됩니다. 기본 계획에서는 **수행하지 않습니다.**

### E2E-6. 읽기 전용 Macro 승인 및 실행 (별도 승인 단계)

- 실제 수행 절차는 §2B의 B-1~B-5를 따릅니다. 아래 E2E-6~E2E-11은 합격 기준의 원 정의입니다.
- 거부 판정은 §2B B-2를 기준으로 합니다. 거부 상태는 응답 `status=DECLINED`와 lifecycle `approval_state=DECLINED`입니다.
  - 아래 원 정의의 `NOT_APPROVED`는 Client 오류나 연결 끊김 같은 상태라서 거부와 구분합니다.

- MCP를 `--allow-macro-execution`(32개 Tool)으로 재시작합니다. `--allow-stop`은 사용하지 않습니다.
- `star_prepare_macro` → `star_validate_macro` → `star_review_and_submit_macro` 순서로 진행합니다. 승인 폼에서 사용자가 직접 Yes와 Submit을 누릅니다.
- Macro 내용: 모든 Boundary 이름과 Region을 행 단위로 출력하는 **읽기 전용** Macro. 출력은 253행 이상이며, 2,000자 넘는 단일행은 없도록 짧은 레코드로 구성합니다.
- 합격 기준
  - 승인 1회당 Permit 1개 생성·소비
  - Request 1건, Operation 1건
  - 중복 제출 0건
  - Simulation 변경 0건(사용자 확인)
- 거부 경로 확인은 §2B B-2의 별도 신규 Macro로 수행합니다. 실행했던 Macro를 재승인·재제출하지 않습니다.
  - No → Submit: `status=DECLINED`, `approval_state=DECLINED`, Permit·실행 Request 증가 0. Esc 취소와 구분합니다.

### E2E-7. Request 결합 Receipt 전체 조회

- `star_get_macro_output`(request_id, offset/limit, snapshot_id)으로 끝까지 순회합니다.
- 합격 기준
  - `source=execution_evidence`
  - `source_binding_verified=true`
  - `complete_output_available=true`
  - `total_count`가 Macro 기대 행 수와 일치
  - 원본 Receipt와 행 단위 일치
  - 중복·누락 0, `SNAPSHOT_CHANGED` 없음

### E2E-8. Source SHA·Session·Request ID 검증

- 합격 기준
  - Receipt header의 request_id, macro_id, bridge_session, source SHA-256이 Prepare·승인 기록과 일치
  - 다른 Request의 Receipt가 결합되지 않음

### E2E-9. Lifecycle과 Receipt COMPLETE 일치

- `star_get_macro_execution`으로 확인합니다.
- 합격 기준
  - 승인 APPROVED, 제출·실행·증빙의 실제 상태 계약을 확인하며 실행 COMPLETED와 증빙 COMPLETE를 구분
  - Receipt에 BEGIN과 COMPLETE가 있고 FAILED는 없음
  - `evidence_state=COMPLETE`
  - verification_state=NOT_VERIFIED를 독립 검증 완료로 승격하지 않음

### E2E-10. 출력 잘림 및 불완전 상태 처리

- 2,000자를 넘는 단일행을 일부러 출력하는 시험은 이번 계획에 넣지 않습니다(2,000자 초과 API 조회는 개발 범위 밖).
- 기존 Mock 시험으로 확인한 OUTPUT_TRUNCATED / OUTPUT_LIMIT_REACHED 처리는, 실제 시험에서 해당 표식이 나왔을 때에만 판정합니다.
- 합격 기준: 표식이 있으면 `complete_output_available=false`이고, 검증 성공으로 판정하지 않습니다.

### E2E-11. Bridge 종료 및 V7 복귀

1. 실행 허용 MCP를 중지합니다. stop 기능은 사용하지 않으므로, 사용자가 시험 GUI의 Macro를 중지하거나 GUI를 저장 없이 종료합니다.
2. 시험 Workspace의 `mcp.json`을 삭제하거나 비활성화합니다.
3. 운영 STAR 세션과 운영 V7은 처음부터 건드리지 않았으므로 복귀 작업이 없습니다.
   - 확인 항목: 운영 Root에 새 파일 0건, 운영 해시 4종 일치
   - 이후 사용자가 평소 방식으로 V7을 재생해 `starccm-local`의 `star_bridge_status`가 정상인지 확인합니다.

## 2B. 단계 B 세부 절차 (B-0~B-9)

### 2B-1. 공통 조건

- Runtime: 자체 통신 개발 Runtime(`ff8b587` 이후)
- MCP: `starccm-v8-dev`
- Bridge Root: `C:\STARMCP\development\STAR_MCP_v120_bridge_v8_test`
- Workspace: `C:\STARMCP\development\STAR_MCP_v120_v8_workspace`
- STAR와 Bridge
  - 단계 A에서 실행한 STAR GUI와 V8 Bridge를 그대로 사용합니다.
  - Java 변경이 없으므로 STAR를 재시작하거나 Bridge를 다시 재생할 필요가 없습니다.
  - STAR를 재시작하면 started_ms가 바뀌므로, 이전에 준비한 Macro는 모두 무효가 됩니다. 다시 준비해야 합니다.
- Simulation: 폐기 가능한 시험용 사본. 저장하지 않고 Solver도 실행하지 않습니다.
- Copilot 채팅
  - 시험 Workspace 창의 **새 채팅**에서 Tool 선택기로 `starccm-v8-dev`만 활성화합니다.
  - 운영 `starccm-local`은 이 채팅에서 제외합니다.
- MCP 설정 단계
  - B-0: 현재 `.vscode\mcp.json`(실행 옵션 없음, 31개 Tool)
  - B-1부터: 사용자의 단계 B 착수 승인 후, 준비된 `stageB_mcp.json.template`를 `.vscode\mcp.json`에 적용합니다.
    - 적용 내용: `--allow-macro-execution`과 `STAR_MCP_APPROVAL_TIMEOUT_S=150` 추가(32개 Tool, `--allow-stop` 없음)
    - 이 시험 Workspace에서만 적용합니다.
    - 단계 A 설정은 `stageA_mcp.json.backup`에 보관했습니다.
  - 실제 결과: 사용자 재시작 후 32개 Tool을 확인했습니다. B-6 실패로 시험 MCP를 Stop했고 설정은 단계 A backup과 SHA-256 일치 상태로 원복했습니다. 실제 재개는 결함 수정의 별도 승인 이후 결정합니다.
- 매 시험의 Macro ID
  - B-2, B-3, B-4, B-5는 각각 **새로 준비한 Macro ID**를 사용합니다.
  - 이전 Macro를 재제출하거나 재승인하지 않습니다.
- 기록 개수는 Assistant가 시험 Root에서 시험 전후에 직접 셉니다.
  - 세는 항목: `permits`, `used_permits`, `operations`, 실행 Request
  - 실행 Request는 `requests`·`processed`의 `.req` 중 `action=execute_approved_macro`인 파일입니다.
  - 조회 Request(ping, inspect)는 실행 Request와 별도로 셉니다.
  - 전체 개수와 시험별 증가량을 구분해 기록합니다.
- 상태 판정 기준

| 사용자 조작 | Tool 응답 `status` | `end_reason` | `star_macro_status`의 lifecycle `approval_state` |
|---|---|---|---|
| Yes → Submit | `QUEUED` | accepted | APPROVED |
| No → Submit | `DECLINED` | declined | DECLINED |
| 무응답 150초 | `APPROVAL_TIMEOUT` | timeout | TIMEOUT |
| Esc | `DECLINED` | cancelled | CANCELLED |
| Chat Stop | `TOOL_CANCELLED` | tool_cancelled | CANCELLED |

- `SUBMISSION_UNCERTAIN`이 나오면 불합격으로 보고 시험을 중단합니다.
  - D-V8-02 수정 후에는 조회 기록만으로 이 상태가 나오지 않아야 합니다.
- 기준선(2026-12-01, 단계 B 착수 전 시험 Root)
  - permits, used_permits, operations, macros 폴더: 없음(0)
  - requests: 0
  - processed: 조회 23(실행 0)
  - results: 23
- 운영 Root로 시험 Request·Permit·Operation을 생성하지 않습니다. 기존 운영 Heartbeat 갱신과 시험의 변경을 구분하며, 운영 해시 4종과 기존 실행 기록의 시작·종료 계수를 대조합니다.

### 2B-2. 단계별 절차

| 단계 | 사용자 조작 | Copilot 입력 프롬프트 | 합격 기준 |
|---|---|---|---|
| **B-0** 연결 확인 (실행 옵션 없음) | ① 시험 Workspace 창에서 명령 팔레트 → `MCP: List Servers` → `starccm-v8-dev` → **Restart**(D-V8-01~03 수정 코드와 V7/V8 Instructions 적재)<br>② 새 채팅 열기, Tool은 `starccm-v8-dev`만 활성 | `starccm-v8-dev의 star_bridge_status와 star_ping만 호출하고 bridge_version, online, status, bridge_root_sha256, started_ms, simulation과 ping 결과를 알려줘. 다른 Tool은 호출하지 마.` | Tool 31개<br>`bridge_version=8`, `online=true`<br>root digest가 `6d675b61…`와 일치<br>`ROOT_MISMATCH` 없음<br>ping 성공<br>승인 Tool(`star_review_and_submit_macro`)이 목록에 없음 |
| (착수 승인) | 사용자가 단계 B 실행을 승인한다는 뜻을 Assistant에게 전달 | — | Assistant가 Stage B 설정을 적용하고 운영 해시 4종을 대조 |
| **B-1** 준비·실제 JAR 컴파일 | ① `MCP: List Servers` → `starccm-v8-dev` → **Restart**<br>② Tool 32개 확인 | `starccm-v8-dev로 다음 두 Macro를 각각 star_prepare_macro로 준비하고 star_validate_macro로 검증해줘. 승인 요청은 하지 마. (1) purpose "Stage B-2 read-only region count", body: mcpPrint("B2\|regions=" + sim.getRegionManager().getRegions().size()); (2) purpose "Stage B-3 read-only region count", body: mcpPrint("B3\|regions=" + sim.getRegionManager().getRegions().size()); 두 macro_id와 compile_status, classpath mode를 알려줘.` | 두 Macro ID가 서로 다름<br>`static_passed=true`, `compile_status=PASSED`, classpath `auto`<br>실행 기록 증가 0 |
| **B-2** 거부 | 승인 폼이 나오면 **No를 선택한 뒤 Submit** | `B-2 Macro <B2 macro_id>를 star_review_and_submit_macro로 승인 요청해줘. 결과를 받은 뒤 다시 요청하거나 재시도하지 마. 이어서 star_macro_status로 그 Macro의 approval_state를 알려줘.` | `status=DECLINED`, `end_reason=declined`, `submitted=false`, `permit_created=false`<br>lifecycle `approval_state=DECLINED`<br>permits·used_permits·operations·실행 Request 증가 0 |
| **B-3** 무응답 Timeout | 승인 폼이 나오면 **아무것도 누르지 않고** 150초 이상 기다림. 폼이 사라졌는지 기록. 남아 있어도 누르지 않음 | `B-3 Macro <B3 macro_id>를 star_review_and_submit_macro로 승인 요청해줘. 결과를 받은 뒤 재시도하지 마.` 응답을 받은 뒤: `star_macro_status로 <B3 macro_id>의 approval_state를 알려줘. 다른 Tool은 호출하지 마.` | `status=APPROVAL_TIMEOUT`, `submitted=false`<br>`approval_state=TIMEOUT`<br>기록 증가 0<br>**Timeout 직후와 60초 이상 후 모두 증가 0**<br>실제 STAR 연결 상태에서 늦은 Yes 제출 금지. 늦은 응답 처리의 Mock 근거와 실제 Client 미검증을 구분 |
| **B-4** 신규 Macro 승인·실행 | ① 준비·검증 결과와 전체 Source 확인<br>② 별도 승인 요청 후 **Yes → Submit**<br>③ STAR 출력 및 무변경 확인 | 먼저 `새 Macro를 준비·검증만 해줘. purpose "Stage B-4 read-only region count", body: mcpPrint("B4\|regions=" + sim.getRegionManager().getRegions().size()); 승인 요청은 하지 마.`<br>Source 확인 후 별도 입력: `<B4 macro_id>로 star_review_and_submit_macro를 1회만 호출하고 QUEUED이면 request_id로 star_get_macro_execution을 조회해줘. 재시도하지 마.` | Permit 생성·소비 및 실행 Request·Operation 각 +1<br>**실행 COMPLETED와 evidence_state=COMPLETE 확인 후 B-5 진행**<br>regions=45 및 모델 무변경(사용자 확인). QUEUED만으로 성공 판정 금지 |
| **B-5** 253행 이상 Receipt | ① 준비·컴파일 후 Source 확인<br>② 별도 승인 요청에 **Yes → Submit** | 먼저 `새 Macro를 준비·검증만 해줘. purpose "Stage B-5 read-only region boundary listing", body는 아래 Java 문장 그대로 사용해. 승인 요청은 하지 마.`<br>Source 확인 후 별도 입력: `<B5 macro_id>로 star_review_and_submit_macro를 1회만 호출해줘. 재시도하지 마.` | 실행 Request·Operation·소비 Permit 각 +1(누적 2)<br>실제 데이터 출력 367행(Region 45 + Boundary 321 + SUMMARY 1). BEGIN/COMPLETE·헤더 별도 계산. 완료·증빙 상태 확인 |
| **B-6** 전체 Pagination | 저장 기능이 없거나 응답이 잘리면 미완료로 기록 | `star_get_macro_output을 request_id <B5 request_id>, source execution_evidence, limit 200, offset 0부터 호출하고 첫 snapshot_id를 유지하며 반환된 next_offset으로 has_more=false까지 조회해줘. 오류면 중단해줘. 실제 반환 JSON 전체를 로컬 증빙으로 보존하고 원문으로 대체하거나 재구성하지 마. 페이지별 메타데이터와 마지막 SUMMARY를 알려줘.` | `source_binding_verified=true`, `complete_output_available=true`, 잘림 없음<br>데이터 367행 + 표식 2행 = 조회 rows 369행(파일 헤더는 제외)<br>동일 snapshot 전체 페이지와 원문을 행 단위 대조. 저장·조회 실패 시 성공 판정 금지 |
| **B-7** 결합 검증 | — | (Assistant가 직접 확인) | 각 파일에 실제 존재하는 필드만 대조. Permit은 macro_id·sha256·started_ms·simulation·approval·expires_ms이며 Request ID·Root digest 필드는 없음<br>Request ID는 승인·Operation·Request/Result·Receipt에서, Root는 Session에 대응하는 Heartbeat digest에서 확인<br>Receipt 및 출력 SHA·행·bytes를 원문과 실제 페이지 연결 결과에 대조 |
| **B-8** Lifecycle | — | `star_get_macro_execution을 request_id <B4 request_id>와 <B5 request_id>로 각각 호출해서 lifecycle 상태 축 전체를 알려줘.` | 승인 APPROVED, 제출, 실행 COMPLETED, 증빙 `evidence_state=COMPLETE`<br>Receipt에 BEGIN과 COMPLETE가 있고 FAILED 없음<br>"실행 완료"와 "독립 검증 완료"를 구분해 기록 |
| **B-9** 종료 | ① 시험 MCP Stop(도구 체크 해제와 구분)<br>② 시험 STAR만 저장 없이 종료. 창 구분이 불확실하면 추가 조작 금지 | — | 시험 설정 단계 A 원복·실행 허용 제거, 시험 MCP 프로세스 0, 미처리 실행·미소비 Permit 0<br>운영 해시·실행 기록 계수 대조<br>STAR 프로세스·Heartbeat 종료도 확인. 창만 안 보이고 Heartbeat가 지속되면 STAR 종료 미완료로 기록하고 강제 종료하지 않음 |

- B-5 본문(읽기 전용, 실제 JAR로 외부 컴파일 PASSED, 2,000자 넘는 행 없음)

```java
int r = 0;
int b = 0;
for (Region region : sim.getRegionManager().getRegions()) {
  r++;
  mcpPrint("R|" + r + "|" + region.getPresentationName());
  for (Boundary bd : region.getBoundaryManager().getBoundaries()) {
    b++;
    mcpPrint("B|" + b + "|" + region.getPresentationName() + "|" + bd.getPresentationName() + "|" + bd.getBoundaryType().getPresentationName() + "|c=" + bd.getConditions().getObjects().size() + "|v=" + bd.getValues().getObjects().size());
  }
}
mcpPrint("SUMMARY|regions=" + r + "|boundaries=" + b);
```

- B-5 출력의 `v=` 값과 단계 A의 **동일 Boundary·Session·속성**을 대조합니다([단계 B 보고서](./STAR_MCP_v120_V8_StageB_EndToEnd_Report.md) §9).
  - 0이면 정상적으로 비어 있을 가능성을 뒷받침하지만 상세 전체가 완전하다는 증거는 아닙니다.
  - 0보다 큰 경우에도 동일 속성의 실제 상세 조회와 대조하기 전에는 구현 한계로 단정하지 않습니다. 다른 Boundary를 대신 비교하지 않습니다.
- 실행 전에 매번 새 Source를 제공하고 확인받습니다. 이번 실제 시험은 준비·검증과 승인 프롬프트를 분리했습니다. B-4가 COMPLETED 및 evidence_state=COMPLETE가 된 뒤에만 B-5로 진행합니다.
- **실제 결과 및 재개 조건(2026-12-02)**
  - B-4 읽기 전용 실행·증빙 완료, B-5 실제 Region 45·Boundary 321·SUMMARY 1 데이터 출력 367행 생성.
  - B-6 첫 페이지에서 SOURCE_CORRUPT: unexpected evidence line 381. 실제 V8은 완전성 메타데이터를 출력 뒤에 쓰지만 output 파서는 앞에서만 허용합니다(D-V8-05).
  - 기존 Mock fixture는 그 메타데이터를 앞에 배치해 실제 레이아웃을 시험하지 못했습니다.
  - 전체 Pagination과 원문 연결 대조는 실패·미완료입니다. 원문 SHA·행·byte 수의 사후 진단 일치로 B-6을 대체하지 않습니다.
  - 코드 수정·자동 재제출 없이 중단했습니다. B-9는 MCP 중지·설정 원복을 완료했지만 사용자가 창을 닫았다고 보고한 뒤에도 시험 Heartbeat가 갱신돼 STAR 종료는 미확인입니다. 창이 보이지 않아 추가 조작·강제 종료하지 않았습니다. 수정은 별도 승인 후 진행하며, 먼저 보존된 실제 증빙을 읽기 전용으로 재검증할 수 있습니다.
- **D-V8-05 수정 후 현재 결과(위 중단 기록은 보존)**
  - Python 판독부 수정 및 실제 Java writer harness 포함 전체 314개 시험 PASS/0. Java Bridge·승인 정책 불변.
  - 제한 사본 Root의 실행 비활성 MCP에서 B-4/B-5를 실제 Tool 호출해 검증했습니다. 원래 Request/Session/Source/Root 증거는 변경하지 않았고 원본 76개 SHA-256도 불변입니다.
  - B-6은 limit 200과 50 모두 같은 첫 snapshot_id를 유지하며 반환 next_offset으로 끝까지 조회, JSON wire/페이지 원문 저장 및 실제 데이터와 행 단위 대조를 통과했습니다. B-4 3레코드, B-5 369레코드(데이터 367+표식 2), 누락·중복·잘림 0.
  - Copilot의 JSON 저장 한계는 기존 허용된 MCP harness 대안으로 검증했으며, 수정된 Tool의 실제 Copilot 경유 사용 자체는 수행하지 않았습니다.
  - B-7은 존재하는 필드만 결합 검증, B-8은 실제 star_get_macro_execution의 5축 APPROVED/CONSUMED/COMPLETED/COMPLETE/NOT_VERIFIED 확인. 새 실행이나 독립 모델 검증은 없습니다.
  - B-9: 시험 MCP 및 검증 MCP 종료·실행 설정 원복 완료. 사용자가 시험 창 정상 종료를 보고했지만 동일 시험 프로세스 4개와 Heartbeat 갱신이 남아 STAR 종료 확인은 미완료입니다. 2026-12-02 09:27 재확인도 같았습니다. 운영 창과 시험 창의 제목이 같으므로, B-9 재수행 시 시험 창을 PID(시험 userdir 명령줄)로 먼저 식별해야 합니다.
  - 완료 기준은 바꾸지 않습니다. B-9 충족 전 WP11 전체 완료와 WP12/WP9 착수는 보류합니다.
- **B-9 최종 확인(2026-12-02 후속, 위 기록은 보존)**
  - 읽기 전용 재확인에서 과거 시험 Client·Server PID 체인이 모두 사라졌습니다. 시험 userdir·시험 Root·개발 Runtime 명령줄 프로세스도 0입니다.
  - 시험 Heartbeat mtime은 10:55:15에 고정됐습니다(13:14 40초 3회, 13:46 30초 2회). 내용은 stale `RUNNING`입니다.
  - 남은 STAR는 PID·명령줄·시작 시각으로 구분한 운영 체인뿐이며 운영 Heartbeat는 정상 갱신 중입니다.
  - 시험 Root 미처리 Request·미소비 Permit 0입니다. 운영 SHA-256 4종과 운영 기록 계수는 불변입니다.
  - **B-9 PASS → 단계 B 완료 → WP11 완료.** 완료 기준은 변경하지 않았습니다. WP12 착수 조건을 충족했습니다.
- 외부 컴파일 확인(2026-12-01): B-2·B-3·B-4·B-5 본문 4종을 Runtime의 `prepare`·`validate` 경로로 컴파일했습니다.
  - 조건: 임시 Root, WP3 Auto Classpath(설치 JAR 148개, stub 0, 누락 0), JDK 25.0.1
  - 결과: 모두 `compile_status=PASSED`
  - 이것은 외부 컴파일 성공입니다. STAR 내부 실행 성공을 뜻하지 않습니다.
- 공통 중단 조건
  - 의도하지 않은 true/QUEUED 응답, `SUBMISSION_UNCERTAIN`, 기록 증가량 불일치
  - `ROOT_MISMATCH` 또는 Session 변경, STAR 오류
  - 위 경우 즉시 중단하고 기록을 보존합니다. 자동 재시도, 재승인, 재제출은 하지 않습니다.

## 3. 기록과 판정

- 단계별로 다음을 남깁니다.
  - 사용자 조작과 화면 결과
  - Tool 응답 요약(해시된 ID)
  - 기록 폴더 파일 수
  - 운영 해시
- 하나라도 불합격이면 V8 종단 검증은 **미완료**로 판정합니다. 데이터 잘림이나 불완전 상태가 있으면 성공으로 판정하지 않습니다.
- 종단 검증을 통과해도 운영 반영(V7→V8 전환)은 별도로 결정해야 합니다(로드맵 §8의 4번 항목).

## 4. 남은 위험

- ~~`-jvmargs` property가 실제 GUI Client JVM에 전달되는지 미확인~~ → 단계 A E2E-1에서 **전달 확인**
- 리플렉션 Getter의 실제 동작: 단계 A에서 오류 없이 동작함(부작용 부재는 정적으로 증명 불가 → 폐기 가능 사본, 저장 금지 유지)
- ~~Region·Boundary 기준 미달 가능성~~ → 시험 사본 Region 45, Boundary 321로 기준 충족
- ~~자체 통신 경로의 승인 UI 일치 미확인~~ → [자체 통신 승인 검증](./STAR_MCP_v120_Native_Approval_Validation_Report.md)에서 실제 Client 도달 가능 경로 일치
- Timeout 이후 늦은 응답 처리: 실제 Client에서 미검증(폼 자동 제거, 모의 시험만). B-3에서 Timeout 직후·61초 후 Permit·실행 Request·Operation 0건을 이미 확인했습니다
- ~~**D-V8-01**: 자체 통신 제출 무결성 검사가 V7만 허용합니다. 단계 B 전에 통합 수정이 필요합니다.~~ → `fcef2fc`에서 **해소**(V7/V8 공통 검사, V8 Root digest 필수)
- ~~E2E-6의 MCP 재시작 옵션(`--allow-macro-execution`)은 D-V8-01 수정 이후에만 의미가 있습니다.~~ → 수정 완료. 사용자 승인 후 시험 설정에 일시 적용했고, B-6 중단 후 B-9에서 단계 A로 원복했습니다.
- ~~**D-V8-02**: 조회 Request가 있는 Root에서 거부·Timeout·취소 응답이 SUBMISSION_UNCERTAIN으로 바뀜~~ → `ff8b587`에서 **해소**
- Boundary 상세 values 열거: 같은 Boundary의 conditions=2, values=0을 B-5 원문에서 확인해 정상 빈 컬렉션 가능성을 뒷받침했습니다. 상세 전체 완전성은 미확정, D-V8-04 경고 분리·개선은 WP12입니다
- SDK PoC의 `source_integrity`는 여전히 V7만 허용합니다(병합 금지). 단계 B는 자체 통신 Runtime으로만 수행합니다
