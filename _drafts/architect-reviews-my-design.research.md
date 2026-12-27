# 리서치: 아키텍트가 된 내가 지금 내 설계를 리뷰한다면

확인일: 2026-12-27

## 먼저 알아 둘 것

- 이 글에는 내부 근거(작성자의 코드, 커밋, 업무 경험)가 없습니다. 사례는 꾸민 것입니다: "월말에 고지서 300만 건을 보내는 시스템을 만들어 주세요."
- "지금의 나"의 반응은 흔한 첫 반응으로 쓴 가정입니다. 작성자 본인의 답은 작성자가 채워야 합니다.
- 기술사 자격을 딴 아키텍트라는 설정은 상상입니다. 본문 첫머리에서 밝혀야 합니다.
- 질문의 순서는 인프런 강의 "AI 시대, 개발자여 아키텍트로 오라! - 소프트웨어 아키텍처 설계의 원칙과 실전"(코딩하는기술사)의 흐름을 따랐습니다. 아래 사실의 근거는 모두 공개 1차 자료입니다.
- 겹침: `_posts/2026-12-06-architecture-when-code-is-cheap.md`가 아키텍처의 정의(번복하기 어려운 결정)를 이미 다룹니다. 정의는 되풀이하지 않고 링크합니다.

## 근거

따옴표 안은 원문 그대로입니다. 줄바꿈과 추출 과정의 띄어쓰기만 정리했습니다.

### 질문 1. 언제까지, 몇 건이 실패해도 되나

- [S1] (외부) 품질 시나리오를 다듬을 때 적는 여섯 가지는 stimulus, response, source of stimulus, environment, artifact stimulated, response measure입니다. response measure는 "the measure by which the system's response will be evaluated"입니다. 같은 보고서는 목록 앞의 예제 설명에서 "An important part of the response is a clear response measure."라고 씁니다. 출처: Barbacci 외, Quality Attribute Workshops (QAWs), Third Edition, CMU/SEI-2003-TR-016, https://www.sei.cmu.edu/documents/716/2003_005_001_14249.pdf
- [S2] (외부) 데이터 처리 파이프라인의 freshness SLO는 대개 "X% of data processed in Y", "The oldest data is no older than Y", "The pipeline job has completed successfully within Y" 형식 가운데 하나입니다. 출처: Google, The Site Reliability Workbook, Data Processing Pipelines, https://sre.google/workbook/data-processing/
- [S2-2] (외부) 같은 장은 정확성 SLO의 예로 청구 파이프라인을 듭니다. "a correctness error in a billing pipeline could result in customers being charged too much or too little." 분기마다 틀린 청구서를 0.1% 이하로 두는 목표도 예로 적습니다(해당 장의 예시 값). 출처: 위와 같음
- [S2-3] (외부) 단계별 SLO만 재면 사용자가 겪는 전체 상태를 놓칩니다. "customers only care about the SLO for the sum of all stages." 출처: 위와 같음
- [S3] (외부) SLO를 100% 지키라고 요구하는 것은 "both unrealistic and undesirable"이고, 대신 SLO를 놓쳐도 되는 비율(error budget)을 둡니다. 데이터 처리 파이프라인은 처리량과 end-to-end latency를 주로 봅니다. 출처: Google, Site Reliability Engineering, Service Level Objectives, https://sre.google/sre-book/service-level-objectives/
- [S4] (외부) "100% is probably never the right reliability target". 출처: 같은 책, Embracing Risk, https://sre.google/sre-book/embracing-risk/
- (계산, 외부 출처 없음) 꾸민 값 300만 건을 고르게 보내면, 72시간 창에서는 초당 약 12건, 8시간 창에서는 약 104건, 2시간 창에서는 약 417건입니다. 실패 허용을 0.1%로 두면 3,000건, 0.01%로 두면 300건입니다. 창과 비율도 꾸민 값입니다. 재시도와 장애 여유는 넣지 않은 값입니다.

### 질문 2. 무엇이 바뀌면 설계가 바뀌나

- [A1] (외부) sensitivity point는 "a property of one or more components (and/or component relationships) that is critical for achieving a particular quality attribute response"입니다. tradeoff point는 "a property that affects more than one attribute and is a sensitivity point for more than one attribute"입니다. 출처: Kazman 외, ATAM: Method for Architecture Evaluation, CMU/SEI-2000-TR-004, https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf
- [A2] (외부) 같은 보고서는 아직 내리지 않은 결정도 표시해 두라고 합니다. "it is important to flag key decisions that have been made as well as key decisions that have not yet been made." 출처: 위와 같음
- [S1-2] (외부) QAW에서 architectural driver 목록에는 상위 요구사항, 사업 동인, 제약, 품질 속성이 들어갑니다("high-level requirements, business drivers, constraints, and quality attributes"). 출처: CMU/SEI-2003-TR-016 (위 [S1])
- [E1] (외부, 외부 채널의 한도가 설계 입력이 되는 예) Amazon SES는 계정과 리전마다 24시간 발송 한도와 초당 발송 속도를 둡니다. 24시간 한도를 넘는 호출은 거절합니다. 초당 속도는 "You can exceed this quota for short bursts, but not for sustained periods of time." 출처: AWS, Amazon SES, Managing your Amazon SES sending limits, https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html (확인일에 옛 주소 manage-sending-quotas.html에서 301 이동)
  - SES는 이메일 채널의 한 예입니다. 고지서 사례의 채널과 사업자는 정하지 않았습니다.

### 질문 3. 어떤 변경을 한곳에 가두나

- [P1] (외부) "it is almost always incorrect to begin the decomposition of a system into modules on the basis of a flowchart. We propose instead that one begins with a list of difficult design decisions or design decisions which are likely to change. Each module is then designed to hide such a decision from the others." 출처: D. L. Parnas, On the Criteria To Be Used in Decomposing Systems into Modules, Communications of the ACM 15(12), 1972. 확인한 사본: https://www.win.tue.nl/~wstomv/edu/2ip30/references/criteria_for_modularization.pdf
- [H1] (외부) Hexagonal Architecture의 의도 문장은 "Allow an application to equally be driven by users, programs, automated test or batch scripts, and to be developed and tested in isolation from its eventual run-time devices and databases."입니다. 출처: Alistair Cockburn, Hexagonal Architecture, https://alistair.cockburn.us/hexagonal-architecture/

### 질문 4. 이 패턴으로 무엇을 잃나

- [Q1] (외부) 큐 기반 부하 평준화의 고려 사항: 큐는 단방향이라 응답이 필요하면 따로 만들어야 합니다. 생산 속도의 평균이 소비 속도를 넘으면 큐가 계속 늘고 지연이 커집니다. 소비자를 자동으로 늘려도 하류 호출 속도를 제한하지 않으면 과부하가 하류로 옮겨 갑니다. 대부분의 큐는 at-least-once라 같은 메시지를 두 번 받을 수 있습니다. 순서는 모든 조건에서 유지되지 않습니다. 호출자가 곧바로 결과를 받아야 하면 맞지 않을 수 있습니다. 출처: Microsoft, Queue-Based Load Leveling pattern, https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling
- [Q2] (외부) 경쟁 소비자 패턴은 메시지 순서를 보장하지 않고, 처리에 계속 실패하는 메시지(poison message)를 따로 빼야 합니다. 작업이 정해진 순서로 실행돼야 하면 맞지 않을 수 있습니다. 출처: Microsoft, Competing Consumers pattern, https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers
- [Q3] (외부) Amazon SQS standard queue는 최소 한 번 전달을 보장하며 "more than one copy of a message might be delivered, and messages may occasionally arrive out of order." 출처: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html
- [I1] (외부) 브로커의 exactly-once 기능도 소비자가 외부 시스템에 만드는 부수 효과는 제어하지 못합니다("They can't control the side effects that consumers implement in external systems."). 외부 API 호출처럼 트랜잭션에 넣을 수 없는 일은 in-progress를 기록하고, 호출하고, completed로 바꿉니다. in-progress로 남은 기록은 일부만 끝났거나 다른 소비자가 처리 중일 수 있어서 대사(reconcile)하거나 사람에게 넘깁니다. 출처: Microsoft, Idempotent Consumer pattern, https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer
- [I2] (외부) Stripe API는 클라이언트가 만든 idempotency key로 재시도를 알아봅니다. API v1은 키를 최소 24시간이 지난 뒤 지웁니다. 지운 키를 다시 쓰면 새 요청으로 처리합니다. 받는 쪽이 키를 지원하면 호출자가 중복을 막을 수 있다는 예입니다. 출처: https://docs.stripe.com/api/idempotent_requests
  - (#163) 본문에서 뺐습니다. 아래 [I3]부터 [I6]이 대신합니다.
- [I3] (외부, 원리) 응답을 받지 못하면 실행됐는지 알 수 없습니다. "perhaps due to a network timeout, the provisioning process receives no response. ... It's not clear whether the singleton workload is running or not." 처리됐지만 응답이 돌아오지 않는 경우도 듭니다. "If the first request is received and processed but the response never makes it back to the caller then the caller will retry". 출처: Malcolm Featonby, Making retries safe with idempotent APIs, The Amazon Builders' Library, https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/
- [I4] (외부, 원리) 서비스는 식별자를 본 적이 있는지 먼저 확인하고, 처음이면 처리하며, 토큰 기록과 변경 작업을 원자적으로 묶습니다. "the service first checks to see if it has seen this identifier before." 영원히 보관하기는 어렵습니다. "it's impractical to retain that knowledge indefinitely." 출처: 위와 같음
- [I5] (외부) NHN Cloud 알림톡 API v2.3: 발송 요청의 수신자마다 recipientGroupingKey(최대 100자)를 넣을 수 있고, 메시지 리스트 조회의 조건으로 쓸 수 있습니다. 조회는 requestId, 발송 요청 일시 범위, 등록 일시 범위 가운데 하나가 필수입니다. 일시 범위는 최대 31일이고 90일 이전 데이터는 조회되지 않습니다. X-NC-API-IDEMPOTENCY-KEY는 "10분간 동일한 key로 요청 시 해당 요청을 실패 처리합니다." 출처: https://docs.nhncloud.com/ko/Notification/KakaoTalk%20Bizmessage/ko/alimtalk-api-guide/
- [I6] (외부) Resend는 키를 24시간 보관하고, 같은 요청을 다시 보내면 보내지 않고 같은 응답을 줍니다("our API will give the same response, without actually sending the email again"). 처리 중인 키는 409를 돌려줍니다. 출처: https://resend.com/docs/dashboard/emails/idempotency-keys
- [SQ1] (외부) Square는 주문이 청구서에 연결되면 line_items, taxes, discounts처럼 금액에 영향을 주는 필드를 고치지 못하게 합니다. "To update these immutable fields, you must cancel the invoice, which also cancels the order." 출처: https://developer.squareup.com/docs/invoices-api/overview
- [C1] (외부, 선택) CQRS는 "for most systems CQRS adds risky complexity." 출처: Martin Fowler, CQRS, https://martinfowler.com/bliki/CQRS.html

- [BG1] (외부) 작업을 백그라운드로 돌릴지의 주된 기준은 "whether the task can run without user interaction and without requiring the UI to wait for completion"입니다. 예약 실행의 전형으로 batch-processing routines를, 백그라운드 작업의 예로 long-running workflows를 듭니다. 몰리는 요청에는 큐 기반 부하 평준화를 권합니다. 출처: Microsoft, Background jobs, https://learn.microsoft.com/en-us/azure/architecture/best-practices/background-jobs
- [SB1] (외부) 배치는 "large volumes of information that is most efficiently processed without user interaction"의 처리이고, 대개 "time-based events (such as month-end calculations, notices, or correspondence)"를 포함합니다. 출처: https://docs.spring.io/spring-batch/reference/spring-batch-intro.html

### 질문 5. 반년 뒤에도 이유를 알 수 있나

- [N1] (외부) 과거 결정의 이유를 모르는 새 사람에게 남는 선택은 "Blindly accept the decision."과 "Blindly change it."입니다. ADR의 항목은 Title, Context, Decision, Status, Consequences이고, 긍정, 부정, 중립 결과를 모두 적으며, 전체는 한두 쪽입니다. 바뀐 결정은 지우지 않고 superseded로 표시해 대체 결정을 가리킵니다. 출처: Michael Nygard, Documenting Architecture Decisions (2011), https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- [R1] (외부) arc42 9절에는 중요하거나 비싸거나 규모가 크거나 위험한 결정을 근거와 함께 적습니다. 이유는 "Stakeholders of your system should be able to comprehend and retrace your decisions."입니다. 출처: https://docs.arc42.org/section-9/
- [D1] (외부) C4 model은 system context, containers, components, code의 확대 단계로 독자마다 다른 이야기를 합니다. "you don't need to use all 4 levels of diagram; only those that add value". 출처: https://c4model.com/diagrams
- [K1] (외부) 상자와 화살표 한 장만으로는 상자가 프로세스, 소스, 컴퓨터 가운데 무엇을 뜻하는지 가리기 어렵습니다. 그래서 logical, process, physical, development 뷰와 시나리오로 나눠 적자는 제안입니다. 출처: Philippe Kruchten, The 4+1 View Model of Software Architecture, IEEE Software 12(6), 1995. 확인한 사본: https://arxiv.org/abs/2006.04975
- [A3] (외부) ATAM은 결정을 risk와 non-risk로 적습니다. non-risk는 가정에 기대는 좋은 결정이고, 그 가정이 바뀌면 다시 정당화해야 합니다. 출처: CMU/SEI-2000-TR-004 (위 [A1])

### 질문 6. 틀렸다는 것을 무엇으로 아나

- [M1] (외부) 네 가지 golden signal은 latency, traffic, errors, saturation입니다. 감시는 "what's broken, and why?"에 답해야 합니다. 출처: Google SRE book, Monitoring Distributed Systems, https://sre.google/sre-book/monitoring-distributed-systems/
- [M2] (외부) USE method는 "For every resource, check utilization, saturation, and errors." 출처: Brendan Gregg, https://www.brendangregg.com/usemethod.html
- [M3] (외부) RED method는 서비스마다 Rate, Errors, Duration을 봅니다. 출처: Grafana Labs 블로그가 옮긴 Tom Wilkie의 발표(2018), https://grafana.com/blog/the-red-method-how-to-instrument-your-services/
- [M4] (외부) 파이프라인 SLI의 예: coverage는 배치에서 "the proportion of jobs that processed above some target amount of data", correctness는 "The proportion of records coming into the pipeline that resulted in the correct value coming out." 출처: Google, The Site Reliability Workbook, Implementing SLOs, https://sre.google/workbook/implementing-slos/
- [M5] (외부) "Your SLIs and SLOs should change over time as realities about the service they represent change." 처음에는 SLO를 자주, 아마 매달 검토합니다. 출처: 위와 같음
- [M6] (외부) Google의 예시 error budget 정책은 4주 창의 예산을 넘기면 P0 문제와 보안 수정 외의 변경과 배포를 멈춥니다. 처벌 목적이 아니라고 적습니다. 예시 정책이며 일반 규칙이 아닙니다. 출처: https://sre.google/workbook/error-budget-policy/
- [M7] (외부) canary는 "a partial and time-limited deployment of a change in a service and its evaluation"입니다. 출처: Google SRE workbook, Canarying Releases, https://sre.google/workbook/canarying-releases/
- [E2] (외부) Amazon SES의 이벤트에서 Send는 발송 요청이 성공했고 SES가 전달을 시도할 것이라는 뜻입니다. Delivery는 수신 메일 서버에 전달했다는 뜻입니다. 둘은 다른 이벤트입니다. 출처: https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html

## 인사이트 후보

아래는 근거에서 이끌어 낸 판단입니다. 외부 자료가 말한 것이 아니라 이 글의 해석입니다.

1. "300만 건을 보낸다"는 요청은 아직 요구사항이 아닙니다. 마감 창과 실패 허용을 붙여야 설계를 고를 수 있습니다. 같은 300만 건도 72시간이면 초당 약 12건, 2시간이면 약 417건입니다. 근거: [S1], [S2], [S3], 계산
2. "보냈다"의 뜻부터 정해야 합니다. 요청 접수, 수신 서버 전달, 내용 정확성은 서로 다른 측정입니다. 근거: [E2], [S2-2], [S2-3], [M4]
3. 모든 요구를 같은 무게로 받지 않고, 값이 바뀌면 구조가 바뀌는 항목을 먼저 찾습니다. 후보는 마감 창, 외부 채널의 속도와 일일 한도, 중복 발송 허용 여부입니다. 아직 모르는 값은 "안 정함"으로 적습니다. 근거: [A1], [A2], [E1]
4. 컨트롤러, 서비스, 저장소 계층이나 생성, 렌더링, 발송 순서로 나누는 것은 처리 흐름을 따른 분해입니다. 바뀔 결정(발송 채널과 사업자, 고지서 양식, 재발송 규칙)을 각각 한 곳에 숨기는 분해와 비교합니다. 바뀔 결정 목록은 꾸민 사례의 가정입니다. 근거: [P1], [H1]
5. 큐는 부하를 뒤로 미루는 대신 중복, 순서, 적체를 떠안게 합니다. 평균 유입이 처리 속도를 넘으면 큐는 마감을 지켜 주지 않습니다. 근거: [Q1], [Q2], [Q3]
6. 외부로 나가는 발송은 트랜잭션에 넣을 수 없습니다. "호출은 했는데 결과를 모르는" 상태가 남고, 그 건을 다시 보낼지(중복 위험) 두지(누락 위험)는 업무가 정할 질문입니다. 사업자가 idempotency key를 받으면 재시도가 쉬워지지만 보관 기간에 묶입니다. 무응답의 두 원인, 키가 중복을 막는 원리, 우리 번호를 넣는 이유를 사례보다 먼저 설명합니다. 근거: [I1], [I3], [I4], [I5], [I6]
7. 결정은 결과보다 전제를 남겨야 다시 볼 수 있습니다. ADR의 Context에 마감 창과 채널 한도를 적어 두면, 값이 바뀔 때 superseded를 판단할 수 있습니다. 근거: [N1], [R1], [A3]
8. 운영 지표는 질문 1의 약속을 그대로 재야 합니다. 마감 안 처리 비율, 정확성, 전달 결과를 재고, CPU 같은 자원 지표는 원인을 찾는 데 씁니다. 근거: [M1], [M2], [M3], [M4]
9. 맺음: 지표가 약속을 어기면 설계를, 약속이 현실을 못 담으면 약속을 고칩니다. 여섯 번째 질문이 첫 번째 질문으로 돌아갑니다. 근거: [M5], [M6]

## 소주제 이름 후보

표기를 아래 셋으로 확정합니다.

- 지켜야 할 약속 : 질문 1(언제까지, 몇 건이 실패해도 되나)과 질문 2(무엇이 바뀌면 설계가 바뀌나). 인사이트 1, 2, 3
- 경계와 대가 : 질문 3(어떤 변경을 한곳에 가두나)과 질문 4(이 패턴으로 무엇을 잃나). 인사이트 4, 5, 6
- 이유와 반증 : 질문 5(반년 뒤에도 이유를 알 수 있나)와 질문 6(틀렸다는 것을 무엇으로 아나). 인사이트 7, 8, 9

## 미해결 질문

열지 못했거나 확인하지 못한 것입니다. 1차 근거가 없는 주장은 본문에서 뺍니다.

- ISO/IEC 25010:2023의 품질 특성 이름은 확인하지 못했습니다. ISO 페이지와 미리보기 PDF가 403을 돌려줬습니다. 특성 목록을 본문에 쓰지 않습니다.
- architectural tactic의 정의 원문은 확인하지 못했습니다. SEI CMU/SEI-2003-TR-004는 초록만 읽었고, 본문 PDF는 403이었습니다. 정의를 인용하지 않습니다.
- "개발자는 흔히 큐와 배치부터 떠올린다", "요구사항을 모두 수용한다" 같은 첫 반응에는 외부 근거가 없습니다. 가정으로 쓰고 작성자 노트를 남깁니다.
- "정식 ATAM은 실무에서 거의 쓰지 않는다" 같은 현황 주장은 근거를 찾지 않았습니다. 쓰지 않습니다.
- 고지서 발송의 법적 요건(전자고지 동의, 발송 시간 제한, 도달 인정)은 조사하지 않았습니다. 본문에서 단정하지 않습니다.
- 우편, 문자, 알림톡 사업자의 속도 한도와 중복 방지 기능은 확인하지 않았습니다. 채널 사례는 SES 문서만 확인했습니다. (#163에서 알림톡은 NHN Cloud, 이메일 키는 Resend 문서를 확인했습니다. 우편과 문자, 속도 한도는 그대로 미확인입니다.)
- Parnas 논문은 대학 서버의 사본, Kruchten 논문은 arXiv의 저자 초고 사본으로 확인했습니다. 출판본과 대조하지 않았습니다.

## 검증 기록

확인일: 2026-12-27. 확인 방법의 "원문 대조"는 아래 URL의 HTML이나 PDF를 내려받아 텍스트로 바꾼 뒤 해당 문장을 찾아 읽은 것입니다. 초안에 `(확인 필요)` 플래그는 없었습니다. 각주는 모두 원문을 열었습니다.

| 번호 | 본문 주장 | 서지/출처 | 확인 방법 | 본문 대비 정합성 | 결과 |
|---|---|---|---|---|---|
| V-1 | 품질 요구를 시나리오로 다듬고, 여섯 항목 중 하나가 response measure | Mario R. Barbacci, Robert Ellison, Anthony J. Lattanze, Judith A. Stafford, Charles B. Weinstock, William G. Wood, Quality Attribute Workshops (QAWs), Third Edition, CMU/SEI-2003-TR-016, ESC-TR-2003-016, August 2003, https://www.sei.cmu.edu/documents/716/2003_005_001_14249.pdf | 원문 대조 (여섯 항목 목록) | 정확 | 확정 |
| V-2 | 72시간, 8시간, 2시간의 초당 처리량과 실패 허용 건수 | 계산 | 3,000,000을 259,200초, 28,800초, 7,200초로 나눠 11.57, 104.17, 416.67. 0.1%는 3,000, 0.01%는 300 | 정확 | 확정 |
| V-3 | 100% 준수 요구는 "both unrealistic and undesirable", 놓쳐도 되는 비율을 정함 | Google, Site Reliability Engineering, "Service Level Objectives", https://sre.google/sre-book/service-level-objectives/ | 원문 대조 | 정확. 원문은 SLO를 항상 지키라는 요구를 말함. 실패 허용 0%와는 인접한 주장이며, 신뢰성 목표 100%를 직접 다룬 곳은 Embracing Risk 장(S4) | 확정 |
| V-4 | SES의 Send와 Delivery 뜻 | AWS, Amazon SES Developer Guide, "Monitoring your email sending", https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html | 원문 대조 | 정확. 억제 목록에 걸린 건도 Send로 센다는 단서는 본문에 없음 | 확정 |
| V-5 | 청구 파이프라인의 정확성 오류와 과다, 과소 청구 | Rita Sodt, Igor Maravić 외, "Data Processing Pipelines", The Site Reliability Workbook 13장, edited by Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara, Stephen Thorne (O'Reilly, 2018), https://sre.google/workbook/data-processing/ | 원문 대조, 머리말의 편집자 표기 확인 | "같은 SRE 저자들"은 틀림. "이어진다"는 원문 could result in보다 강함 | 교정 |
| V-6 | ATAM의 sensitivity point와 tradeoff point 정의 | Rick Kazman, Mark Klein, Paul Clements, ATAM: Method for Architecture Evaluation, CMU/SEI-2000-TR-004, August 2000, https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf | 원문 대조 (7.2절) | 정확 | 확정 |
| V-7 | SES의 24시간 한도와 초당 속도, 24시간 한도 초과 호출은 거절 | AWS, Amazon SES Developer Guide, "Production access and sending limits in Amazon SES", https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html | 원문 대조, 옛 각주 주소의 301 응답 확인 | 한도는 계정 단위가 아니라 계정과 리전 단위. 각주의 제목과 주소가 옛것 | 교정 |
| V-8 | 72시간에 300만 건이면 하루 100만 건, 한도가 낮으면 마감 불가 | 계산, V-7 | 3,000,000 / 3일. 이동하는 24시간 창 셋의 합이 한도의 3배 | 정확 (사업자 하나를 쓴다는 전제) | 확정 |
| V-9 | 아직 내리지 않은 핵심 결정도 표시 | V-6의 보고서 | 원문 대조 ("flag key decisions ... not yet been made") | 정확 | 확정 |
| V-10 | 흐름도를 출발점으로 한 분해는 거의 항상 틀림, 바뀔 결정을 모듈이 숨김 | D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", Communications of the ACM 15(12), December 1972, https://www.win.tue.nl/~wstomv/edu/2ip30/references/criteria_for_modularization.pdf | 원문 대조 (Conclusion). 대학 서버 사본 | 정확 | 확정 |
| V-11 | Hexagonal Architecture의 의도 | Alistair Cockburn, "Hexagonal Architecture", https://alistair.cockburn.us/hexagonal-architecture/ | 원문 대조 (Intent) | 정확 | 확정 |
| V-12 | 큐의 적체, 하류 과부하, 중복 전달, 순서 | Microsoft, Azure Architecture Center, "Queue-Based Load Leveling pattern", https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling | 원문 대조 (Problems and considerations) | 정확 | 확정 |
| V-13 | 계속 실패하는 메시지를 따로 빼야 함 | Microsoft, "Competing Consumers pattern", https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers | 원문 대조 (poison message) | 정확 | 확정 |
| V-14 | exactly-once는 외부 부수 효과를 제어하지 못함, in-progress와 completed, 대사나 사람 처리 | Microsoft, "Idempotent Consumer pattern", https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer (Last updated 2026-09-05) | 원문 대조 | 정확. "사업자 기록과" 대사한다는 부분은 사례에 맞춘 구체화 | 확정 (#163: 대사 서술은 본문에서 빠짐. 외부 부수 효과, 보내는 중과 완료 서술은 남음) |
| V-15 | Stripe API v1은 24시간이 지난 키를 지우고 재사용을 새 요청으로 처리 | Stripe API Reference, "Idempotent requests", https://docs.stripe.com/api/idempotent_requests | 원문 대조 | 정확 | 확정 (#163: 본문에서 빠짐, 각주 [^stripe] 삭제) |
| V-16 | 상자와 화살표의 모호함과 4+1 뷰 | Philippe Kruchten, "The 4+1 View Model of Software Architecture" (원고 제목 "Architectural Blueprints"), IEEE Software 12(6), November 1995, pp. 42-50, https://arxiv.org/abs/2006.04975 | 원고 PDF와 arXiv 초록 페이지 대조 ("Early draft, better quality than IEEE published version") | 정확. "그림은 버린 대안과 전제를 말해 주지 않는다"는 이 글의 판단. Kruchten은 설명 문서에 rationale과 constraints를 함께 담는다고 씀 | 확정 |
| V-17 | C4는 가치가 있는 단계만 그림 | C4 model, "Diagrams", https://c4model.com/diagrams | 원문 대조 | 정확 | 확정 |
| V-18 | 새 사람의 두 선택, ADR 다섯 항목, 한두 쪽, superseded | Michael Nygard, "Documenting Architecture Decisions", November 15, 2011, https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions | 원문 대조 | 정확 | 확정 |
| V-19 | ATAM의 non-risk는 가정과 함께 적고 가정이 바뀌면 다시 정당화 | V-6의 보고서 7.1절 | 원문 대조 | 정확 | 확정 |
| V-20 | arc42 9절에 중요, 위험 결정을 근거와 함께 적음 | arc42 Documentation, "9. Architecture Decisions", https://docs.arc42.org/section-9/ | 원문 대조 (Content, Motivation) | 내용은 정확. 앞 문장(가정 변경 시 재정당화)과 "같은 이유"라는 연결은 원문에 없음 | 교정 |
| V-21 | 신선도 목표의 형식, 단계별 측정의 한계 | V-5의 장 | 원문 대조 (Data freshness, End-to-end measurement) | 정확 | 확정 |
| V-22 | 정확성 SLI 정의, 현실이 바뀌면 SLI와 SLO를 바꿈 | Google, The Site Reliability Workbook, "Implementing SLOs", https://sre.google/workbook/implementing-slos/ | 원문 대조 | 정확 | 확정 |
| V-23 | golden signals, USE, RED의 항목과 "원인을 찾을 때 쓴다" | Google SRE book "Monitoring Distributed Systems", https://sre.google/sre-book/monitoring-distributed-systems/ ; Brendan Gregg "The USE Method", https://www.brendangregg.com/usemethod.html ; Grafana Labs "The RED Method" (2018-08-03), https://grafana.com/blog/the-red-method-how-to-instrument-your-services/ | 원문 대조 | 항목은 정확. 용도를 원인 탐색으로 한정한 문장은 출처와 어긋남 (증상 감시와 SLA 알림에도 씀) | 교정 (이 글의 선택으로 바꿔 씀) |
| V-24 | canary의 정의 | Google, The Site Reliability Workbook, "Canarying Releases", https://sre.google/workbook/canarying-releases/ | 원문 대조 | 정확 | 확정 |
| V-25 | 강의 이름과 필명, 질문 순서가 강의 흐름을 따름 | 인프런 "AI 시대, 개발자여 아키텍트로 오라! - 소프트웨어 아키텍처 설계의 원칙과 실전", 코딩하는기술사, https://www.inflearn.com/course/in-the-age-of-ai-dev | 공개 강의 페이지의 제목 확인, 강의 순서 대조 | 정확 | 확정 |
| V-26 | 아키텍처 정의는 이전 글에서 다룸 (내부 링크) | `_posts/2026-12-06-architecture-when-code-is-cheap.md` | 저장소 파일 확인 (절 "번복하기 어려운 결정") | 정확 | 확정 |
| V-27 | 도입부 표: 질문 순서대로 품질 요구사항, 트레이드오프와 드라이버, 모듈성과 스타일, 패턴, 뷰와 결정 기록과 평가, 모니터링과 배포. 표 밖 주제로 실전 사례 설계, Redis와 Kafka, 아키텍트의 성장과 리더십 | V-25의 공개 강의 페이지 커리큘럼 | 페이지 HTML을 내려받아 강의 항목의 순서를 확인 | 정확. 주제 이름은 일반 용어로 다시 붙임. 질문과 주제를 짝지은 것은 이 글의 구성 | 확정 |
| V-28 | 확정(finalize)한 청구서는 금액을 고치지 못하고, 새 청구서로 바꾸거나 credit note를 발행 | Stripe Documentation, "How invoicing works", https://docs.stripe.com/invoicing/overview ; "Status transitions and finalization", https://docs.stripe.com/invoicing/integration/workflow-transitions ; 보조 확인 "Edit finalized invoices", https://docs.stripe.com/invoicing/invoice-edits | 2026-12-27에 세 문서의 .md 본문을 내려받아 대조 (Finalized invoice restrictions, Invoice statuses, Credit notes, API variant의 monetary amounts 문장) | 정확. credit note는 금액을 줄이는 문서이고, 새 청구서로 바꾸면 원본은 void됨. 고지서를 고치지 않는다는 것은 이 사례의 선택이며 본문이 "정하기로 합니다"로 씀 | 확정 |
| V-29 | 납부기한 6월 14일 24시에서 안내 14일과 재발송 1일을 빼면 첫 발송 기한은 5월 31일 0시, 마감 창 72시간 | 계산 (날짜는 꾸민 값) | 6월 14일 24시(= 6월 15일 0시) - 14일 = 6월 1일 0시, - 1일 = 5월 31일 0시. 5월 28일 0시부터 3일 = 72시간 | 정확. 안내 기간의 법적 요건은 확인하지 않았다고 본문이 밝힘 | 확정 |
| V-30 | 72시간이 처리 속도 표, 하루 100만 건, ADR 예시, Stripe 키 보관 문단에서 같은 값 | 계산, V-2, V-8, V-15 | 3,000,000 / 259,200초 = 11.57, / 28,800초 = 104.17, / 7,200초 = 416.67, / 3일 = 100만. ADR의 72시간, 초당 약 12건, 하루 100만 건 이상 대조 | 정확. 하루 100만 건은 첫 발송만 센 하한 | 확정 (#163: Stripe 키 보관 문단 부분은 빠짐. 72시간 대조는 V-40에서 다시 함) |
| V-31 | SES의 Bounce 뜻 | AWS, Amazon SES Developer Guide, "Monitoring your email sending", https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html | 2026-12-27 HTML을 내려받아 이벤트 유형 정의 대조 | 영구 거절만 적어 원문보다 좁았음. SES가 재시도를 끝낸 soft bounce도 포함. 원문은 soft bounce가 자동 응답처럼 수신함 도달 뒤에 올 수도 있다고 덧붙이며, 이 단서는 본문에 넣지 않음 | 교정 |
| V-32 | 발행 중복은 유일 제약으로 막고, exactly-once는 외부 부수 효과를 제어하지 못함. "보내는 중"과 "완료", 대사 또는 사람 처리 | Microsoft, Azure Architecture Center, "Idempotent Consumer pattern", https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer | 2026-12-27 HTML을 내려받아 "Guard against concurrent duplicates", "Handle side effects that can't join the transaction", 첫 절 대조 | 정확. 원문의 유일 제약 대상은 deduplication key이고, "청구 한 건에 유효한 고지서 하나"를 키로 삼는 것은 사례에 맞춘 적용. 정정 고지서가 있으므로 구현에서는 유효한 것에만 제약을 걸어야 함 | 확정 (#163: 대사 서술은 본문에서 빠짐. 유일 제약과 exactly-once 서술은 남음) |
| V-33 | 다섯 단계를 그대로 모듈로 삼지 않고 바뀔 결정으로 나눔 | D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", Communications of the ACM 15(12), December 1972, https://www.win.tue.nl/~wstomv/edu/2ip30/references/criteria_for_modularization.pdf | 2026-12-27 대학 서버 사본 PDF를 내려받아 Conclusion 대조 ("modules will not correspond to steps in the processing") | 모순 없음. 바뀔 결정 목록은 사례의 가정 | 확정 |
| V-34 | 청구, 고지서, 발송, 재발송, 이중 청구, 지표 분모 서술의 정합성 | 초안 내부 대조 | 흐름 절, 실패 문단, 중복 문단, ADR, 지표 절을 서로 대조 | 실패 허용의 분모가 "고지서"여서 발행 누락이 빠졌고 지표 절의 "청구 확정 건"과 어긋남. 분모를 청구 확정 건으로 맞춤. 나머지는 어긋남 없음 | 교정 |
| V-35 | 응답이 없는 이유는 요청 유실과 처리 뒤 응답 유실 두 가지이고 호출자에게 똑같이 보임 | [I3] | 2026-12-27 HTML을 내려받아 본문 대조 | 두 경우를 나란히 놓은 구성과 "똑같은 무응답"은 원문의 두 서술에서 이끈 설명. "이유가 둘"은 사업자가 처리했는지를 기준으로 나눈 것 | 확정 |
| V-36 | 키가 중복을 막는 것은 받는 쪽이 키와 결과를 저장하기 때문이고, 지운 뒤에는 새 요청과 구분하지 못함 | [I4], [I6] | 원문 대조 | 저장과 재확인은 원문. 지운 뒤 구분하지 못한다는 문장은 저장에 기대는 원리에서 이끈 추론. Resend와 AWS는 결과를 돌려주고 NHN은 실패로 처리하므로 본문은 "다시 처리하지 않는다"로 씀 | 확정 |
| V-37 | 사업자가 붙인 번호는 받지 못한 응답 안에 있고, 호출자가 넣은 값으로 내역을 찾을 수 있음 | [I5] | NHN 문서의 발송 응답(requestId)과 메시지 리스트 조회 파라미터 대조 | 정확. 조회에는 일시 범위 같은 필수 조건이 함께 필요하며 본문에는 쓰지 않음 | 확정 |
| V-38 | Resend는 24시간 보관과 처음 결과 반환, NHN 알림톡은 10분 동안 같은 키를 실패 처리 | [I5], [I6] | 2026-12-27 원문을 내려받아 대조 | 정확. 새 키로 보내면 중복이 된다는 문장은 두 서술에서 이끈 판단 | 확정 |
| V-39 | Square는 연결된 주문의 품목, 세금, 할인을 고치지 못하고 청구서를 취소해야 함 | [SQ1] | 원문 대조 | 정확. 원문 대상은 Invoices API의 주문 금액 필드 | 확정 |
| V-40 | 24시간과 10분은 72시간 창보다 짧음 | V-29, V-38 | 계산 | 정확 | 확정 |
| V-41 | 결과를 기다리는 사람이 없으면 비동기로 처리할 수 있음 | [BG1] | 2026-12-27 HTML을 내려받아 대조 | 원문은 백그라운드 작업의 기준. 본문의 "실시간"은 요청받은 자리에서 바로 답한다는 뜻으로 정의해 씀 | 확정 |
| V-42 | 실시간, 비동기, 배치는 서로 다른 질문의 답이라 함께 씀 | [BG1], [SB1], [Q1] | 원문의 기준을 세 질문으로 다시 묶음 | 세 질문의 구성은 이 글의 판단. 원문이 이 셋을 이렇게 나누지는 않음 | 확정 (이 글의 정리) |
| V-43 | "배치는 양이 많아서가 아니라 재료가 마감 때 모이기 때문", "큐는 일이 느려서가 아니라 ..." | [SB1], [BG1] | 원문 대조 | 일반 규칙으로는 틀림. 양이 많은 것도 배치의 이유이고, 오래 걸리는 것도 비동기의 이유. "이 사례에서"로 좁히고 다른 이유를 함께 씀 | 교정 |
| V-44 | 사례 표의 네 단계와 방식 | 초안 내부 대조 | 흐름 절, 첫 설계, ADR, 맺음과 대조 | 꾸민 사례의 설계 선택. 도달 확인과 다시 보내기 버튼은 첫 설계에 없는 범위이며 버튼은 본문이 가정이라고 밝힘 | 확정 |
| V-45 | 키를 지운 뒤의 재시도는 새 요청으로 처리될 수 있음 (그림) | [I2], [I4] | V-36과 같은 원리, V-15에서 대조한 Stripe 문서의 지운 키 처리 | 정확. 받는 쪽의 구현에 따라 다르므로 "수 있음"으로 씀. 기간 값은 그림에 넣지 않음 | 확정 |

## 응집 점검 기록
- 예고 사슬: 이름 {지켜야 할 약속 | 경계와 대가 | 이유와 반증} → 도입부 예고와 소제목 전부 일치. `###` 여섯 개와 맺음 절은 이름 대상이 아니라 스크립트의 "이름에 없는 소제목" 출력은 정상.
- 손본 곳: "보냈다" 문단 8문장을 측정 이벤트 설명과 정확성 설명 두 문단으로 분리 / 멈춘 건 문단을 "이런 건은" 앞에서 분리 / ADR 해설 문단을 "ATAM도" 앞에서 분리 / 큐를 "줄"로 바꿔 부른 두 곳을 "큐"로 통일(비유를 처음 든 문장은 유지) / "원인을 찾는 데 둡니다"를 "원인을 찾는 용도로 둡니다"로 다듬음
- 손대지 않기로 한 곳: 도입부 둘째 문단 6문장은 예고 구조라 유지(먼저, 다음으로, 마지막으로는 번호 라벨이 아니라 순서 안내) / 맺음의 "처음의 설계와 리뷰 뒤의 설계" 문단 6문장은 한 주제라 유지 / "떠안는 것은 적체, 중복, 순서입니다" 뒤의 실패 메시지 문장은 "도"로 덧붙인 항목이라 우산 문장을 고치지 않음
- 사람 결정 대기: 없음 (우산 문장 요청 없음, writer 되돌림 없음). 본문의 작성자 노트는 작성자가 채울 자리
- 2차 수정: 도입부에 질문, 강의 주제, 절을 잇는 표를 넣고 겹치는 문장을 줄임. 예고 사슬 {지켜야 할 약속 | 경계와 대가 | 이유와 반증}은 유지. 맺음 절에 약속, 설계, 결정 기록, 지표의 순환 그림(자체 작성 인라인 SVG, 새 사실 없음)을 추가. cohesion_check.py 플래그는 맺음의 6문장 문단 1개이며 위 판단대로 유지
- 3차 점검(고지서 흐름 절 추가 뒤): 예고 사슬 {지켜야 할 약속 | 경계와 대가 | 이유와 반증}은 도입부, 표, 소제목에서 일치. 새 배경 절은 이름 대상이 아니며 도입부가 한 문장으로 예고함
- 3차 손본 곳: 실패 종류 문단을 "0%라고" 앞에서 분리하고 종류를 나누는 문장에 주어를 둠 / Bounce 설명 문장을 둘로 나눔 / 첫 설계의 "만들고"를 "발행하고"로, "고지서 사업자"를 "발송 사업자"로 통일 / 두 중복을 "앞의 것, 뒤의 것" 대신 "중복 발송"과 "이중 청구"로 지칭 / Stripe의 청구서에 (invoice)를 붙여 이 글의 청구, 고지서와 구분 / 경계 문단의 "앞의 다섯 단계"가 가리키는 대상을 명시
- 3차 손대지 않기로 한 곳: 도입부 첫 문단 6문장은 한 흐름(요청, 리뷰 설정, 사례 설명)이라 유지 / 맺음의 6문장 문단은 기존 판단대로 유지 / "고지서의 중복은 두 가지입니다"는 바로 뒤에서 두 중복을 대비하는 우산 문장이라 유지 / "300만 건"과 ADR의 "300만 장"은 ADR 코드 블록과 제목을 건드리지 않으려고 유지(본문이 고지서 수라고 밝힘)
- 3차 사람 결정 대기: 없음
- 4차 점검(#163, 발송 내역 조회와 idempotency key 설명 교체): 예고 사슬 {지켜야 할 약속 | 경계와 대가 | 이유와 반증}은 변경 없음. 고친 곳은 "이 패턴으로 무엇을 잃나" 절 안. 배열은 무응답의 원인, 조회와 우리 번호, 재조회와 업무 판단, 키의 원리, 회사 예시 순. "대사"라는 말은 본문에서 모두 빠졌고 기대는 문장 없음. 그림 두 장 추가(자체 작성 인라인 SVG, 새 사실 없음)
- 4차 손본 곳: 키의 원리 문단이 8문장이라 "요청이 사라졌던" 앞에서 둘로 나눔. cohesion_check.py가 남긴 6문장 플래그 가운데 "무슨 일이" 문단은 조회와 우리 번호라는 한 주제라 유지
- 5차 점검(#163, "큐와 배치가 애초에 필요한가" 추가): 예고 사슬 {지켜야 할 약속 | 경계와 대가 | 이유와 반증}과 질문 여섯 개는 변경 없음. 새 내용은 "이 패턴으로 무엇을 잃나" 절 맨 앞에 두고 새 소제목을 만들지 않음. 배열은 세 질문(원리), 그림, 사례 표, 이 사례의 이유. 겹치던 "큐를 고른 이유" 문장은 "그래서 이 사례에는 큐가 남습니다"로 줄임. ADR 맥락에 기다리는 사람이 없다는 전제 한 줄 추가. 그림 두 장 추가(자체 작성 인라인 SVG, 새 사실 없음)
- 5차 손대지 않기로 한 곳: cohesion_check.py의 6문장 플래그(도입부, 조회 문단, 그림 블록, 맺음)는 각각 한 주제라 유지. 나열 3항목(세 질문)은 앞 문단이 우산 문장
