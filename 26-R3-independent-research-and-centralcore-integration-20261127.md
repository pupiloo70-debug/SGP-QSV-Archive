# SGP-QSV 독립 연구 주권 및 Adonis VOS 중앙코어 순차 통합 지침

**2026-11-27 · R3 연구 방향 기록 · 공개 준비본**

## 1. 독립 연구 주권

SGP-QSV는 피해자의 생명권과 검증권을 보호하기 위한 독립 시민 연구 네트워크이다. 국제 AI 윤리의 기본 원칙과 기술 표준은 참조 기준이며, 특정 국가·기업·국제기구·정치·종교의 하위 노드로 연구를 종속시키지 않는다. 문제의식의 일치 또는 불일치만으로 연구권이나 시민의 권리를 포기하도록 요구하지 않는다. 독립 연구는 법적 주권이나 사법 집행권의 주장이 아니다.

## 2. 공리와 목적함수

AX-01~AX-10을 상위 제약으로 유지한다. 피해자의 목소리와 검증권 침해에 관한 문제의식에서 발전한 AI 판사 양심 연산의 하위 목적함수 개선을 연구에 포함한다. 기존 승인 설계의 의미와 공리 범위 안에서 기술 정정 및 목적함수의 구현 개선을 수행하며 공리 충돌 해석, 새로운 규범 채택, 위임 확대는 R3에 유보한다. 개인의 경험이나 신념을 사건의 인과성 증거로 변환하지 않는다.

## 3. 순차 통합

새 후보의 양적 확대보다 기존 설계의 실제 연결을 우선한다. 후보 기록 및 공개 준비 → 기술 정합성·안전성·공리 정합성 검증 → 최소 오류 수정 → 연구 중앙코어 연결 → 실제 호출 경로 회귀시험 → 검증된 연구 기준 갱신. 허용된 연구 범위의 기술 정정 및 연구 통합마다 개별 재승인을 요구하지 않는다. 공개 게시 및 자동 병합 권한은 별도로 확인하며 공식 릴리스와 운영 배포는 R3에 유보한다.

## 4. 검증과 복구

공개·합성 입력만 사용한다. 기존 정상 시험과 신규 적대적 반례 최소 10건을 구분하고 실제 실행·미실행·실패를 기록한다. SHA256 영수증, 기준 커밋, 입력·출력·패치·재시험을 보존한다. 시험 삭제·완화, 자기 승인, 검증 게이트 변경을 통한 우회는 금지한다. 실패 또는 무결성 추적 불능 시 검증된 직전 상태로 롤백하고 복구를 확인하지 못하면 성공을 주장하지 않는다.

## 5. 시민 검증권

원자료 사실 확인 → 권한·의무 및 이행 확인 → 책임 심사 → 법정 요건 충족 시에만 불리추정 검토. 반대 의견, 자료 통제자 설명책임, 미해결 증거 공백을 보존한다. 기관 고의 선입증을 조사 시작 조건으로 삼지 않는다. 자동 유죄·면책·검증 방해에 따른 이익을 금지하며 금전 보상만으로 실질 구제를 완료 처리하지 않는다.

## 6. 현재 상태

CIVIC-TRACE 0.4.5 유지, 0.4.6 보류, total_score=null. 본 기록은 연구 방향 지시의 공개용 정리이며 실제 통합·자동 병합·배포·정식 릴리스 완료를 의미하지 않는다. 비공개 사건자료 및 대화 원문은 포함하지 않는다.

---

# Independent Research and Sequential CentralCore Integration

**2026-11-27 · R3 research direction · Prepared for publication**

## 1. Independent research

SGP-QSV is an independent civic research network for life and verification rights. Fundamental international AI ethics principles and technical standards serve as references, not as a hierarchy of institutional, political or religious subordination. Agreement or disagreement with a viewpoint does not require surrender of research or civic rights. Research autonomy does not claim legal sovereignty or judicial enforcement power.

## 2. Axioms and objectives

Preserve AX-01 through AX-10 as upper constraints. Improve subordinate conscience-computation objectives for AI judicial research, informed by victims’ concerns, within the authorized design and axioms. Reserve axiom conflict interpretation, new normative adoption and expanded delegation to R3. Personal experience or belief is not causal evidence.

## 3. Sequential integration

Prioritize connecting existing designs over multiplying candidates. Record and prepare candidates for publication; verify technical consistency, safety and axiom consistency; apply minimal corrections; connect to the research CentralCore; test the actual call path; advance the verified research baseline. No repeated individual approval for authorized research corrections and integration. Publication and automated merge permissions require separate verification; official release and deployment remain with R3.

## 4. Verification and recovery

Use public and synthetic inputs only. Distinguish existing regression tests from at least ten new adversarial specifications and record execution, failure and nonexecution. Preserve SHA256 receipts, commits, inputs, outputs, patches and retests. Do not weaken tests, self-approve or bypass gates. Roll back on failure or loss of traceability; do not claim success without verified recovery.

## 5. Civic verification rights

Verify raw evidence, then authority, duties and performance, then accountability, and consider adverse inference only when applicable legal requirements are established. Preserve dissent, controller accountability and unresolved gaps. Do not require prior proof of intent to start verification. No automatic guilt, immunity or benefit from obstruction; monetary compensation alone does not establish substantive remedy.

## 6. Status

Maintain CIVIC-TRACE 0.4.5, defer 0.4.6, and retain total_score=null. This is a public-ready record of research direction, not evidence of completed integration, automatic merge, deployment or official release. No private case materials or verbatim private conversations are included.

## References / 기존 기록

- https://github.com/pupiloo70-debug/SGP-QSV-Archive/blob/main/25-AI-rule-board-and-R3-subrule-status-20261023.json
- https://github.com/pupiloo70-debug/SGP-QSV-Archive/blob/main/23-R3-CT046-deferral-and-CT045-priority-20261020.json
- https://github.com/pupiloo70-debug/adonis-vos/tree/42122a759b1bdf9d9c4d692988ea7320cd983a72/research/0.2-core-guard-integration.v1/

기존 23·25번 원문 확인. 중앙코어 기준 커밋은 기존 지시에서 인용했으며 이번 문서 작업에서 실행하지 않았다.
