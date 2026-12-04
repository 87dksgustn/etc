# STAR-MCP v1.2 — CAE 업무 사용성 Benchmark 04

## 판정 및 범위

- TEST E 설정 변경: **미착수**. 확인한 후보의 실제 참조와 물리적 파급이 충분히 규명되지 않아 안전한 10% 증가 목표를 확정하지 않았다. 다른 적합한 대상이 없다는 증명은 아니다.
- D-2 WP9 자율 선택: **미시험**. 실제 자연어 업무 Chat을 시작하지 않았으며 정확도·첫 시도 성공·의도 외 변경 여부를 판정할 수 없다. D-1의 직접 경로 기능 합격은 자율 선택 합격이 아니다.
- 실제 설정 변경, Solver·Mesh 실행, 저장 및 WP10 개발은 수행하지 않았다. 기존 전체 회귀 369/369 OK, 종료 코드 0은 이전 결과이며 이번에 반복하지 않았다.

## MCP 사전 조사

- 격리 사본에 Bridge V8과 `snapshot_v1` 연결, 동일 Session/Root 및 heartbeat를 확인했다. 실행 비활성 harness에서 34개 Tool을 열거했다. 다섯 scope(regions, boundaries, physics, global_parameters, field_functions)의 수집과 선언된 범위 완전성은 COMPLETE였다. Boundary의 EMPTY/UNSUPPORTED 항목과 미지원 속성까지 검증했다는 의미가 아니다. Solver/all은 제외한다.
- Snapshot에서 후보 `NN`의 값은 0.2, value 상태 OK, 단위 문자열은 빈 값이었다. 빈 문자열만으로 무차원이라고 판단하지 않았다. JavaDoc 탐색 뒤 실제 컴파일 PASSED인 읽기 전용 Macro를 정상 MCP 승인 경로로 1회 제출했다. 동일 ID·SHA의 Request 결과 OK, BEGIN 1·COMPLETE 1·FAILED 0, 출력 완전성을 확인했다. 별도 실행 검증 상태는 NOT_VERIFIED다.
- Macro에서 세 후보 모두 `isDimensionless()=true`를 확인했다. `NN=0.2`는 Field Function 한 개, `N_Max=0.9`는 `${N}<${N_Max}` 수량, `N=0.9`는 수량 및 Field Function 등 일곱 직접 참조가 반환됐다. 이는 전이적 의존관계, 형상·Mesh 영향 또는 물리적 타당성의 완전한 증거가 아니다. 특히 0.22 또는 0.99를 안전하다고 추정하지 않았다.
- JavaDoc 결과 파일은 보존됐으나 한 harness 명령은 Windows 콘솔 인코딩 오류로 종료 코드 1이었다. 그 명령 전체를 성공으로 기록하지 않는다. 사전 harness 및 읽기 전용 Macro는 실제 업무 시험의 성과·호출 수·시간에 포함하지 않는다.

## 승인·Computer Use 및 효율

- 사용자 지침에 따라 STAR 내부 조회는 MCP로 수행했다. Computer Use는 시험 Chat 및 환경 보조에 사용했으며 GUI에서 확인한 정보는 MCP 결과로 판정하지 않았다.
- 사전 읽기 전용 Macro 승인 기록은 APPROVED 1건이다. 해당 폼의 실제 조작 주체는 기록만으로 확인되지 않아 Agent 대행 또는 사용자 직접 승인으로 임의 분류하지 않는다. 추가 사용자 개입은 확인된 준비·확인 요청이 있었으므로 0회가 아니다. 본 시험의 승인·거절·추가 개입 횟수는 미측정이다.
- 사전 Chat은 Fusion Standard에서 GPT-6.1 Terra로 라우팅된 것으로 표시됐다. 이는 본 시험의 라우팅이 아니다. Credit, 본 시험의 전체 및 실제 처리시간, Tool·API·polling 횟수는 미측정이다. Benchmark 02의 TEST D는 약 4분, Tool 41회, API 탐색 14회, 승인 1회, 추가 개입 1회였다. 미착수 시험과 속도를 비교해 개선을 주장할 수 없다.
- 별도 GUI 교차 검증은 수행하지 않았다. 시험 MCP는 중지하고 시험 Workspace의 실행 허용 옵션을 제거했다. 시험 STAR 창은 UI를 읽거나 캡처할 수 없어 저장하지 않은 종료를 확인하지 못했다. stop 비활성 조건을 Macro로 우회하지 않았다.
- 확인한 운영 Runtime·Bridge·전역 MCP 설정의 SHA와 운영 Root의 기존 파일 계수는 사전 기준과 일치한다. 이는 확인한 항목의 불변을 의미하며 운영 환경 전체의 모든 상태를 증명하지 않는다.

## 다음 작업

모델 소유자가 의미와 허용 범위가 문서화된 단순 Parameter를 제공하거나, MCP/Java API로 참조 객체의 상위 관계와 파생 효과를 충분히 확인한 다음 안전한 목표를 선정한다. 그 후 별도 새 자연어 Chat에서 TEST E/D-2를 수행한다. 기능 개선은 실제 병목 근거를 확보한 뒤 최소 범위로 제안하며 WP10 전체 구현을 전제하지 않는다.
