# Evaluation Metrics

| 지표 | 분모와 해석 |
| --- | --- |
| 꼬리질문 선택 비율 | 분기 감사의 전체 답변 중 추가 질문으로 분류된 답변 |
| 근거 판정 정확도 | 수작업으로 라벨을 정한 근거·문장 쌍 중 판정이 일치한 비율 |
| 근거 없는 문장의 오통과 | 근거가 없는 쌍 중 모델이 `grounded`로 처리한 비율 |
| 정보 보존율 | 확정한 상위 K개 키워드 중 원고에서 정규화 매칭되는 비율 |
| 왜곡·확인 표시 | 인터뷰 세션의 왜곡 표시, 집필 중 검토 표시, 문장별 판정 오류를 각각 집계 |
| 서사 일관성 | G-Eval 모델 점수와 반복별 분포. 원고 수와 시도·성공 횟수를 함께 기록 |

세션 왜곡 표시율, 장별 검토 표시 수와 문장 단위 판정 오류는 분모가 다릅니다. 자료의 실제 사건과 생성 내용의 외부 사실 관계는 이 평가 범위 밖입니다. [평가별 실행 조건과 결과](../../backend/evals/README.md)

## Historical Reports

[대표 장문 보고서](../../backend/evals/results/quantitative_report_billgates_20260720T031331Z.json)는 5부 18장, 35,035자를 기록합니다. 당시 추출한 키워드 기준 Top-10·20·30 일치 수는 9·16·23개였습니다. 전체 키워드 목록과 원본 입력·원고의 식별 정보는 공개 보고서에 빠져 있어 같은 계산을 재현하기 어렵습니다.

[이전 원고 평가 A](../../backend/evals/results/quantitative_report_billgates_20260720T030019Z.json), [B](../../backend/evals/results/quantitative_report_billgates_20260720T030433Z.json), [C](../../backend/evals/results/quantitative_report_billgates_20260720T031019Z.json)와 대표 보고서는 원고 길이와 장 구조가 같게 기록되어 있습니다. 네 결과의 G-Eval 중앙값은 각각 0.80, 0.20, 0.50, 0.90입니다. 기록된 키워드 집합과 평가 반복마다 결과가 달라질 수 있으므로 개별 사례의 수치로 해석합니다.

## Repeatable Scoring

신규 평가는 순서를 고정한 키워드 목록을 사용합니다. 세션을 ID 순으로 정렬한 뒤 실제 사용자 발화를 저장 순서로 내보내고, `backend/`에서 후보 목록을 한 번 생성합니다. 생성 원고를 보지 않은 상태에서 후보를 검토하고 버전으로 보관합니다.

~~~sh
python -m evals.frozen_keywords --source /private/source.txt --output /private/keywords-v1.json
python -m evals.quantitative_report --email <evaluation-account> --keyword-fixture /private/keywords-v1.json
~~~

채점은 지정된 키워드 목록으로 수행합니다. 입력이 바뀌면 새 평가 버전을 준비합니다. 사용자 인터뷰 원문은 평가 환경에 보관합니다. 공개 합성 자료는 같은 입력에서 비교 로직이 일정하게 작동하는지 확인하는 용도입니다. 새 보고서의 필드와 기록 조건은 [보고서 스키마](quantitative-report.schema.json)에 정의되어 있습니다.