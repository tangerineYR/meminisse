# Meminisse Evaluation

Meminisse의 평가는 인터뷰 분기, 사건 라벨, 생성 문장의 근거, 원고 구조와 서사 일관성을 따로 확인합니다. 지표의 분모와 재현 조건은 [Evaluation Metrics](../../docs/evaluation/metrics.md)에 설명합니다.

## Run the Scripts

`backend/`에서 백엔드 가상환경의 Python을 사용합니다. 평가 도구가 설치되어 있지 않으면 `python -m pip install -r requirements/evaluation.txt`로 추가합니다. `python`은 가상환경의 실행 파일을 뜻합니다. 모델을 사용하는 평가에는 Upstage 키, 로컬 NLI 경로에는 해당 모델 의존성이 필요합니다. DB를 사용하는 비교 실험은 전용 개발 환경에서 실행합니다.

## Follow-up Routing

[분기 감사 보고서](results/followup_audit_%EB%B9%8C%EA%B2%8C%EC%9D%B4%EC%B8%A0%28v2%29.json)는 빌 게이츠를 바탕으로 작성한 합성 답변 100개를 분류합니다.

| 분기 | 요청 수 |
| --- | ---: |
| 필수 정보 보완 | 86 |
| 분량 보완 | 0 |
| 맥락 후속 질문 | 13 |
| 추가 질문 없음 | 1 |

이 집계는 첫 답변에 대한 질문 선택을 측정합니다. 질문의 자연스러움과 실제 사용자의 만족도, 꼬리질문이 원고에 미친 영향은 별도 평가 대상입니다.

~~~sh
python -m evals.followup_trigger_audit --file /private/interview-fixture.txt --name "평가 사례"
python -m evals.followup_audit_aggregate
~~~

## Groundedness Gate

[2차 근거 판정 결과](results/20260718T103728Z/groundedness_gate_report.json)는 허용할 정교화 10건과 근거 없는 서술 10건으로 구성된 단일 비교입니다.

| 판정 모델 | 전체 일치 | 근거 없는 문장을 통과시킴 | 허용할 문장을 계속 표시함 |
| --- | ---: | ---: | ---: |
| `solar-mini` | 19/20 | 0/10 | 1/10 |
| `solar-pro3` | 17/20 | 2/10 | 1/10 |

평가 규칙은 근거 없는 문장에 대한 `notSure`를 통과시키지 않은 것으로 처리합니다. 장 집필의 2차 판정은 기본값 `solar-mini`를 사용합니다. 세션 산문의 별도 왜곡 검사에서는 `solar-mini`가 1차 검사, `solar-pro3`가 2차 확인을 맡습니다. 호출 실패 또는 확실한 근거 판정이 아닌 경우 기존 표시를 유지합니다. [모델 설정](../app/clients/groundedness.py) · [검토 코드](../app/autobiography/verification.py)

~~~sh
python -m evals.groundedness_gate_accuracy
~~~

## Pilot and Long-form Results

합성 인터뷰 파일럿에서는 5개 페르소나 가운데 2개가 후처리까지 완료해 결과 파일을 남겼습니다. 기록에는 개별 대화와 사건 추출의 한계가 남아 있습니다. [파일럿 폴더](results/pilot_2026-07-12/)

- [사건 라벨 비교](results/pilot_2026-07-12/label_accuracy_report.json)는 두 성공 사례의 슬롯별 재현율과 정밀도를 기록합니다. 동행 정밀도는 0/2, 감사·후회 재현율은 각각 0/1입니다.
- [초기 서사 평가](results/pilot_2026-07-12/narrative_coherence_report.json)는 두 시도 중 성공 한 건을 보존하며 점수는 1.00입니다.
- [대표 장문 보고서](results/quantitative_report_billgates_20260720T031331Z.json)의 원고는 5부·18장·35,035자이며, 장 길이는 평균 약 1,925자입니다. 해당 보고서의 G-Eval 세 값은 0.70, 0.90, 0.90입니다. 다른 보존 보고서의 점수도 [과거 보고서 비교](../../docs/evaluation/metrics.md#historical-reports)에서 확인할 수 있습니다.

~~~sh
python -m evals.run_benchmark
python -m evals.deepeval_label_accuracy
python -m evals.deepeval_narrative_coherence
~~~

`run_benchmark`는 인메모리 저장소를 사용하며 인터뷰·후처리 경로를 직접 실행합니다. Solar 호출과 임베딩은 실제 모델 서비스를 사용하고 NLI는 로컬에서 실행합니다. 결과는 `evals/results/`의 실행별 디렉터리에 기록합니다.

## Baselines and Ablations

[합성 페르소나 비교](baseline_ablation_comparison.py)는 전체 흐름, 기준선, 동적 목차 제외, 사건 분할 제외, 꼬리질문 제외 조건을 비교합니다. [개발 DB 비교](real_data_comparison.py)는 시드로 준비한 평가 계정과 조건별 별도 계정을 사용하고, [후속 답변 시뮬레이션](real_followup_simulation.py)의 `with_followup` 조건을 평가할 수 있습니다. 실행 인자와 데이터 준비는 각 스크립트의 도움말을 참고합니다.

~~~sh
python -m evals.baseline_ablation_comparison --help
python -m evals.real_data_comparison --help
python -m evals.quantitative_report --help
~~~

저장소에 공개한 결과는 분기 감사, 소규모 파일럿과 개별 원고 보고서입니다. 사용자 대상 SUS 설문과 대규모 조건 비교는 공개 결과에 포함되어 있지 않습니다.