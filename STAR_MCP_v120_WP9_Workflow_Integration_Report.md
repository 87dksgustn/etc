# STAR-MCP v1.2 — WP9 업무 수행 경로 연결

- 2026-12-04 · Benchmark 02 후속 개발 · 로드맵 개정 25
- TEST D의 두 설정은 합격했으나 WP9는 미사용이었다. 이번에는 개발 Runtime과 회귀만 검증했다. 실제 STAR 변경, Macro 실행 또는 운영 반영은 하지 않았다.

## TEST D에서 확인한 사실과 미확정 원인

| 항목 | 근거 및 판정 |
|---|---|
| MCP Instructions | 실제 시험 프로세스의 `initialize.received` → `initialize.response.prepared` → `response.sent`가 동일 요청으로 연결되고 송신 오류가 없었다. 당시 시험 MCP 설정은 개발 Runtime과 격리 Root를 가리켰고 `9d28c21` 소스는 WP9 직접 경로 및 저장 관련 탐색·질문 금지 지침을 `initialize.result.instructions`에 넣는다. 로그는 응답 본문이나 모델 입력을 보존하지 않는다. 서버에서 VS Code로 송신한 근거이지 Copilot이 지침을 모델 컨텍스트에 합성했다는 증거가 아니다. |
| Tool 및 Schema | 실제 시험 프로세스가 오류 없는 `tools/list` 응답 43건을 송신했다. 별도 harness에서는 WP9 준비·평가가 모두 노출됐고 Tool 34/35개를 확인했다. 시험에서는 다른 MCP Tool 41회가 호출됐지만 WP9 호출은 없었다. 최상위 조합 키워드가 없어도 nested `anyOf`, `const` 등의 모델별 수용 여부와 최종 모델 Tool 목록은 미확인이다. WP9 Schema가 거부됐다는 직접 증거도 없다. |
| 선택지 겹침 | Setting Trial과 Universal Workflow 설명도 Boundary/Physics 변경을 제안했고 공용 준비·컴파일·제출 결과에는 WP9까지 이어지는 입력이 없었다. B·C와 달리 D는 Setting Trial이나 Universal Workflow도 준비하지 않았다. Universal Capabilities를 한 번 조회한 뒤 일반 Macro 경로를 사용했다. |
| 계약 작성 부담 | 복합 변경은 실제 대상 경로, 7개 속성의 전후 상태·값 종류·단위, 방식 전환의 ADD/REMOVE 및 감시 scope를 제출 전 입력해야 한다. 기존 요약 Snapshot은 속성을 주지 않았고 원시 조회는 수동 페이지 검사가 필요했다. 이 구조와 연결 단절은 코드에서 확인했다. 그것이 모델의 실제 선택을 얼마나 좌우했는지는 추정이다. |
| 저장 탐색·질문 | 기존 지침 끝부분에 금지가 있었지만 저장 API 탐색 3회와 질문 1회가 관찰됐다. 일반 API Tools가 저장 관련 검색도 허용한다는 점은 확인했다. 지침 미전달, 낮은 우선순위 또는 모델의 판단 중 무엇이 원인인지는 확인되지 않았다. 이번 변경은 금지 안내를 앞에 배치하고 정상 검증의 최종 응답에서 다시 안내한다. 저장 API를 강제 차단했다거나 재발이 해결됐다고 판정하지 않는다. |

## 연결된 실행 경로

1. `star_get_settings_snapshot(scope, object_path)`는 지원 scope를 서버 측에서 수집하고 대상과 하위 객체의 정확한 경로·현재 값·단위·조건부 부재를 돌려준다. 관련 없는 행을 반환하지 않는다. 불완전·모호·세션 불일치 결과는 계약 재료로 내주지 않는다. 이 조회는 계약이나 baseline을 만들지 않는다.
2. `star_prepare_macro`와 `star_validate_macro`는 단계별 `next_action`을 제공한다. 실제 컴파일 성공·V8 능력 확인 시 WP9 준비와 필수 입력을 안내한다. LLM은 실제 사용자 요청의 목표값과 감시 범위를 명시적으로 선언한다. 자동 계약 생성, 추정값, 실행 후 계약 생성은 없다.
3. 저장된 `BASELINE_READY`의 안내로 기존 승인 Tool에 Macro와 **선택적 `plan_id`**를 전달한다. 공급한 plan ID는 승인 전·후와 요청 게시 직전에 다시 확인하며 Source SHA도 계획과 대조한다. 별도 승인을 추가하거나 기존 승인 조건을 완화하지 않는다.
4. 제출의 `next_action`은 실제 Request와 Plan을 `star_evaluate_change_verification(poll_execution=true)`에 전달한다. 대기 중에는 조회 상태만 반환하고, 완료 증빙이 확인된 후에만 새 독립 Snapshot과 기존 WP9 비교를 수행한다. 간결한 결과에는 verdict, 감시/제외 scope, 차이·미지원 건수와 예시, 평가 ID가 포함된다. 실패 또는 불확실할 때 변경을 재실행하지 않는다.

**범위와 호환성:** 신규 Tool, Bridge 수정, 자동 재실행·롤백은 없다. 기존 인자와 직접 평가/paired-Macro/V7 경로는 유지한다. 직접 경로는 선택이며 기존 객체만 지원한다. 승인·Permit·Source SHA·Session·Root·precondition 및 Request에 결합된 V8 실행/조회 증빙을 계속 검사한다. 영역·경계·물리·전역 파라미터·필드 함수 중 선택한 COMPLETE scope의 지원 속성만 검증한다. Solver/all, D-WP12-01, 미지원 속성 및 비원자성 제한은 유지한다. 대상 조회는 Copilot에 보내는 출력을 줄이지 Bridge의 반복 페이지 처리 자체를 줄이지는 않는다.

## 검증

- 집중 회귀 36/36 OK, 종료 코드 **0**. 대상 입력 및 조건부 부재, 잘못된/사라진 계획으로 승인·게시 방지, 보강된 완료 확인, 별도 Readback 없는 1회 승인, 미완료 증빙 거부와 실패 판정, 기존 schema·호환 경로를 확인했다.
- 전체 회귀 **369/369 OK, 종료 코드 0** (`tests\run_tests.ps1`, Python 3.14.3/JDK 25.0.1). 변경 전 364건에 집중 테스트 5건을 추가했다. 실제 승인 UI·통신 시험을 재실행하지 않았다.
- 최신 Runtime을 새 임시 Root에서 실행한 오프라인 stdio 확인: 읽기 전용 34개, 실행 옵션 35개, 양쪽 WP9 준비·평가 노출, stop 미노출, Macro·Request·Permit 없음. Copilot 모델 수용이나 실제 STAR 연결 시험이 아니다.
- 보존 TEST D 사전 경계 Snapshot 12페이지를 오프라인 재생했다. 두 대상 프로젝션은 각각 약 8.8k·7.4k자였고 방식은 각각 Field Function·Constant였다. 실제 STAR나 Copilot을 사용한 새 시험이 아니다.
- 운영 Runtime·V7 Bridge·전역 MCP 설정의 SHA 4개 및 운영 Root의 기존 파일 계수 6개가 기준과 일치했다. 시험 Workspace는 읽기 전용 상태로 유지했다.

## 다음 시험과 WP10

- **D-1 — 기능 시험:** 별도 착수 승인 후 Test1의 기존 격리 Workspace와 TEST D 폐기용 사본 또는 새 동일 복사본을 사용한다. V8 `snapshot_v1`, WP9 Tool 실제 호출 가능 여부, 5개 scope 기준과 현재 Inlet/Outlet 조건을 읽기 전용으로 확인한다. 이후 WP9 직접 경로를 명시해 복합 변경을 요청한다. 판정 근거는 변경 Macro/사람 승인 각 1회, Request에 결합된 `readback_source=SNAPSHOT`, 별도 Readback Request 없음, 선언 속성 일치 및 감시 범위 내 선언 외 변경 없음, GUI 값·단위다. 승인 버튼은 사용자가 직접 조작한다. 현재 준비 자료는 있으나 라이브 조건과 목표값은 승인 후 확정한다.
- **D-2 — 자율 선택 시험:** WP9나 Tool 이름을 힌트로 주지 않는다. D-1 이후 같은 지원 범위에 드는 신규 CAE 업무와 통합할 수 있다. D-1 성공을 자율 선택 성과로 계산하지 않는다. 시간, API 탐색, 대기/승인, 저장 질문, 터미널 사용을 각각 기록한다.
- **WP10 미착수:** D-1/D-2에서 반복 조회, 대기 중 단절 또는 중단 후 판단이 여전히 실제 병목인 경우에만 기존 증빙에 기반한 단계·중단 상태의 최소 표준화를 검토한다. 광범위한 Workflow 엔진, 기존 경로 통합 강제, 승인 변경은 별도 제안 사항이다. PHASE 4 계획은 유지한다.

D-1 요청 예시(초기 상태와 목표값을 확정한 뒤 입력): “이 폐기용 복사본의 Inlet 질량유량을 Constant로 바꾸고 Outlet 압력도 함께 변경해줘. 지정한 두 목표값만 적용하고, WP9 직접 Snapshot 경로로 요청한 변경과 감시 범위 내 선언 외 변경 여부를 확인해줘. 저장하지 마.”

## 문서 보존

Benchmark 02 당시에는 최신 상세 보고서를 Test1에만 둔다는 방침과 Runtime 무변경을 근거로 공개 요약만 커밋했다. 이번 요청에 따라 당시 상세 보고서와 로드맵 개정 24를 원본 그대로 비공개 개발 Git `647bcf1`에 보존했다. 개정 25의 작업본은 Test1에 두고 별도로 비공개 Git에 이력을 남긴다. 공개본에는 일반화된 요약과 로드맵만 반영하며 비공개 Runtime, 모델·Simulation, 실제 Snapshot, 승인·Permit 증빙, 로그는 포함하지 않는다.
