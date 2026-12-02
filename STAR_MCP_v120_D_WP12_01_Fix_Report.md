# STAR-MCP v1.2.0 — D-WP12-01 Solver Time Step Snapshot 수정 보고서

- 작성일: 2026-12-02
- 상태: **개발 수정·회귀·실제 STAR API JAR 컴파일 완료; 수정 후 실제 STAR 동작은 미검증**
- 개발 코드 Commit: `c0095bd`
- 관련 설계: [WP12 Snapshot 보고서](./STAR_MCP_v120_WP12_Snapshot_Report.md) 및 [실제 재검증 계획](./STAR_MCP_v120_WP12_Live_Test_Plan.md)

## 1. 문제

WP12 실제 STAR 조회에서 Solver Time Step 계산값 getter `getValue()`가 `CALL_FAILED`를 반환했다. 당시 Bridge는 원인 정보를 기록하지 않아 solver 및 all scope가 `INCOMPLETE`였으며, 원인을 확정할 수 없었다. 이 보고서는 그 과거 live 결과를 변경하거나 성공으로 승격하지 않는다.

## 2. 수정

- 설치된 STAR API에서 `getValue()`의 deprecated 상태와 `getRawValue()` API 존재를 확인했다.
- `BridgeLiveProbeV8.java`의 Snapshot Quantity 읽기 경로를 allowlist된 `getRawValue()`로 바꿨다. getter 부재·호출 실패 시 계산값을 추정하지 않고 기존 상태 계약(UNSUPPORTED/CALL_FAILED 및 INCOMPLETE)을 유지한다.
- 실패 시 제한된 `probe_diagnostic` 레코드에 `phase`, `getter`, `exception_class`, `root_cause_class`만 보존한다. 예외 메시지는 기록하지 않아 Simulation명, Expression, 경로 등 원문 민감값이 진단에 섞이지 않게 한다.
- `star_settings_snapshot.py`는 진단 레코드를 설정 비교 행과 분리하고 페이지 시간 및 부분 수집 메타데이터를 보존한다. 진단 메타데이터는 설정 비교용 digest의 일부가 아니다.
- `Profile.getMethod(Class)`, `FieldFunctionManager.getFunction(String)`, setter, evaluate, Solver 실행/step, 저장 API는 추가하거나 호출하지 않았다. Bridge V7, 운영 Runtime, SDK PoC, 승인 및 Permit 정책은 변경하지 않았다.

## 3. 검증

수정된 `runtime/BridgeLiveProbeV8.java` Source SHA-256: `e9e8264a372eee43b77728148926d78ec7e0b30d61d4f553f2cd784a8ac8c3a2`.

| 구분 | 결과 |
|---|---|
| Mock API / Java- Python 계약 | 정상 `getRawValue()` 원문·단위와 호출 실패 상태를 구분. 예외/root-cause 클래스 파싱 확인. 진단에 테스트용 비공개 모델명·Expression·경로 토큰이 없음 |
| 실제 설치 STAR API JAR 외부 컴파일 | JDK 25.0.1, WP3 Auto Classpath, 설치 JAR 148개, stub 0, `javac` return code **0**, class file 1개 |
| Classpath 검사 경고 | 중복 class 이름 94건. 이는 classpath 탐색 경고이며 `javac` 출력은 비어 있고 컴파일 실패는 없었다 |
| 전체 Runtime 회귀 | `tests/run_tests.ps1`: **347/347 OK**, 250.631초, 종료 코드 **0** |
| 실행 전제 | Python 3.14.3, MCP SDK 1.30.0 사전 점검 통과 |
| 수정 후 실제 STAR | **미수행**. live STAR가 반환하는 값·단위, solver/all 완전성은 재검증 전 미확정 |

전체 회귀는 WP12 수정과 WP9 개발 변경을 함께 포함한 현재 작업 트리에서 수행했다. Mock 결과와 실제 JAR 외부 컴파일은 실제 STAR GUI 실행을 대체하지 않는다.

## 4. 후속 조치

사용자가 격리 시험 STAR에서 수정된 V8 Bridge Macro를 직접 재생한 뒤 `scope=solver`와 `scope=all`을 다시 수집해야 한다. 그때도 INCOMPLETE이면 bounded 예외 클래스 진단을 확인하고, 원문 예외 메시지는 수집·공개하지 않는다. 기존 WP12 live 결과는 역사적 결과로 유지한다. 재검증 전까지 WP9는 solver·all을 검증 입력으로 사용할 수 없다.
