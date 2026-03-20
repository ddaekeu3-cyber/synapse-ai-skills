# SynapseAI Test Criteria
> 모든 SKILL.md에 적용. 프롬프트 A, B, C 공통.

## 형식 검증 (자동)

| ID | 항목 | Pass 기준 | 판정 방법 |
|----|------|----------|----------|
| F-01 | 파일 존재 | SKILL.md 존재, 0바이트 아님 | 파일 체크 |
| F-02 | frontmatter | name, description, version 존재 | YAML 파싱 |
| F-03 | name 포맷 | ^[a-z0-9][a-z0-9-]* | regex |
| F-04 | description 길이 | 20자 이상 200자 이하 | len() |
| F-05 | description 트리거 | 동사 포함 (Recommend, Find, Suggest, Detect, Check 등) | keyword |
| F-06 | 본문 길이 | 500줄 이하 (가이드는 300줄) | wc -l |
| F-07 | 보안 패턴 | eval, exec, curl, wget, base64가 실행 맥락으로 쓰이지 않음 | grep 후 수동 확인 |

## 엣지 케이스 검증 (자동)

| ID | 항목 | Pass 기준 | 판정 방법 |
|----|------|----------|----------|
| E-01 | slug 일관성 | 같은 스킬이 다른 표기로 나오지 않음 | 모든 clawhub install 추출 → 중복 체크 |
| E-02 | 크로스 참조 | 언급된 synapse-ai/ 스킬의 SKILL.md가 파일 시스템에 존재 | ls 체크 |
| E-03 | catalog 일치 | 모든 추천 slug가 build/skill-catalog.md에 있음 | 문자열 대조 |
| E-04 | fallback 존재 | "입력이 매칭 안 될 때" 처리 지시가 있음 (대화형 스킬만) | keyword 검색 |
| E-05 | 빈 입력 처리 | 빈 입력 시 대응 지시가 있음 (대화형 스킬만) | keyword 검색 |

## Fail 처리
1. 실패 항목 분석
2. SKILL.md 수정 (해당 부분만)
3. 실패 항목만 재테스트
4. 최대 3회 반복
5. 이후에도 Fail → MANUAL REVIEW: [사유]
