---
layout: post
date: 2026-12-27
title: "아키텍트가 된 내가 지금 내 설계를 리뷰한다면"
subtitle: "고지서 300만 건을 보내 달라는 요청 앞에서, 먼저 떠오른 설계에 여섯 번 되묻기"
tags: [아키텍처, 설계, 운영]
---

"월말에 고지서 300만 건을 보내는 시스템을 만들어 주세요." 이런 요청을 받으면 큐와 배치부터 떠올리기 쉽습니다. 이 글은 그 첫 설계를 아키텍트가 리뷰하는 상상입니다. 리뷰어는 몇 년 뒤 기술사 자격을 따고 아키텍트가 된 저입니다. 자격도 리뷰어도 상상 속의 설정이에요. 여기서 고지서는 통신비나 전기료 같은 후불 요금 고지서입니다. 사례와 수치는 설명하려고 꾸민 것입니다.

리뷰어는 정답 구조 대신 질문을 던집니다. 질문은 먼저 **지켜야 할 약속**을 묻습니다. 다음으로 **경계와 대가**를, 마지막으로 **이유와 반증**을 묻습니다. 반증은 선택이 틀렸다는 것을 보여 주는 증거를 말해요.

질문의 순서는 인프런 강의 "AI 시대, 개발자여 아키텍트로 오라! - 소프트웨어 아키텍처 설계의 원칙과 실전"(코딩하는기술사)의 흐름을 따랐습니다. 강의를 요약하지는 않고, 같은 순서를 꾸민 사례 하나에 적용해 봤습니다. 질문에 앞서 고지서 한 장이 거치는 흐름부터 짚습니다.

<style>.arch-map th,.arch-map td{word-break:keep-all;padding-left:.5em;padding-right:.5em;}</style>

| 질문 | 강의에서 다루는 주제 | 이 글의 절 |
|---|---|---|
| 언제까지, 몇 건이 실패해도 되나 | 품질 요구사항 | 지켜야 할 약속 |
| 무엇이 바뀌면 설계가 바뀌나 | 트레이드오프와 드라이버 | 지켜야 할 약속 |
| 어떤 변경을 한곳에 가두나 | 모듈성과 스타일 | 경계와 대가 |
| 이 패턴으로 무엇을 잃나 | 패턴 | 경계와 대가 |
| 반년 뒤에도 이유를 알 수 있나 | 뷰, 결정 기록, 평가 | 이유와 반증 |
| 틀렸다는 것을 무엇으로 아나 | 모니터링과 배포 | 이유와 반증 |
{: .arch-map}

실전 사례 설계, Redis와 Kafka, 아키텍트의 성장과 리더십도 강의 주제지만 이 글에서는 다루지 않습니다. 아키텍처의 정의는 [코드가 싸지면 아키텍처는 무엇을 지키나]({{ site.baseurl }}/2026/12/06/architecture-when-code-is-cheap.html)에서 다뤘으므로 되풀이하지 않습니다.

## 고지서는 어떻게 태어나고 끝나나

"보낸다"는 고지서의 일생에서 한 대목입니다. 이 사례의 흐름은 이렇게 가정합니다.

1. **청구 확정**: 사용량과 계약으로 금액을 계산하고 마감합니다.
2. **고지서 발행**: 번호, 금액, 납부기한, 양식을 고정합니다.
3. **발송**: 채널을 골라 보냅니다. 고지서 한 장을 여러 번 보낼 수 있습니다.
4. **도달 확인**: 전달, 반송, 무응답을 구분합니다. 반송되면 3번으로 돌아가 다시 보내거나 채널을 바꿉니다.
5. **납부 확인**: 입금과 고지서를 맞추고, 미납이면 독촉합니다. 금액이 틀렸으면 2번으로 돌아가 정정 고지서를 새로 발행합니다.

발행한 고지서는 고치지 않고 정정하기로 합니다. Stripe의 청구서(invoice) 기능도 확정(finalize)한 청구서의 금액을 고치지 못하게 합니다. 바로잡을 때는 새 청구서로 바꾸거나 감액 문서(credit note)를 발행합니다.[^stripe-invoice] Square도 청구서에 연결된 주문의 품목, 세금, 할인을 고치지 못하게 하고, 바꾸려면 청구서를 취소하게 합니다.[^square] 그래서 **청구, 고지서, 발송은 서로 다른 대상입니다.** 청구 한 건의 고지서는 다시 발행될 수 있고, 고지서 한 장은 여러 번 발송될 수 있습니다.

첫 설계는 이렇게 가정하겠습니다. 배치가 월말에 청구가 확정된 대상을 읽어 큐에 넣습니다. 소비자 여러 개가 큐에서 꺼내 고지서를 발행하고, 외부 발송 사업자를 호출합니다. 위 흐름에서 발행과 발송만 다루고, 도달 확인과 납부 확인은 없습니다. 코드는 컨트롤러, 서비스, 저장소 계층으로 나눕니다.

## 지켜야 할 약속

### 언제까지, 몇 건이 실패해도 되나

첫 설계는 "300만 건을 보낸다"에서 출발합니다. 리뷰어는 이 문장이 아직 요구사항이 아니라고 말합니다. 언제까지 보내야 하는지, 몇 건이 실패해도 되는지가 없기 때문입니다.

카네기멜런 대학 SEI의 품질 속성 워크숍 보고서는 품질 요구를 시나리오로 다듬습니다. 시나리오에 적는 여섯 가지 중 하나가 response measure, 즉 응답을 평가할 측정값입니다.[^qaw] 고지서 사례에서는 **마감 창**과 **실패 허용**이 그 값입니다. 마감 창은 발송을 시작해 끝낼 때까지 쓸 수 있는 시간이고, 실패 허용은 보내지 못해도 되는 비율입니다.

마감 창은 납부기한에서 거꾸로 구합니다. "300만 건"은 발송 횟수가 아니라 고지서 수입니다. 날짜는 모두 꾸몄습니다.

- 발송 시작: 5월 28일 0시 (청구 확정 뒤)
- 납부기한: 6월 14일 24시
- 안내 기간: 고객이 받고 나서 납부할 때까지 보장할 14일
- 재발송 시간: 반송된 고지서를 다시 보낼 1일

납부기한에서 14일을 빼면 6월 1일 0시입니다. 재발송 시간 하루를 더 빼면 5월 31일 0시입니다. 첫 발송은 이때까지 끝나야 하므로 마감 창은 72시간입니다. 이 계산은 이메일이나 앱 알림 같은 전자 발송을 가정하므로, 우편이라면 반송 확인에 걸리는 시간을 따져 재발송 시간을 다시 잡아야 합니다. 안내 기간의 법적 요건은 확인하지 않았습니다.

창이 달라지면 같은 300만 건이 다른 문제가 됩니다. 8시간과 2시간은 비교하려고 넣은 값입니다. 첫 발송만 고르게 보낸다고 치고, 재시도와 장애 여유는 뺐습니다.

| 마감 창 | 필요한 처리 속도 |
|---|---|
| 72시간 | 초당 약 12건 |
| 8시간 | 초당 약 104건 |
| 2시간 | 초당 약 417건 |

실패는 먼저 종류를 나눠야 합니다. 청구는 확정됐는데 고지서가 없는 발행 누락, 보냈지만 닿지 않은 반송, 닿았지만 청구액이 틀린 금액 오류로 나눕니다. 이 사례의 실패 허용은 청구 확정 건 가운데 마감 창 안에 고지서를 발송하지 못한 비율로 둡니다. 발송은 사업자가 접수한 것까지로 셉니다. 0.1%면 3,000건, 0.01%면 300건입니다.

0%라고 답하고 싶을 수 있습니다. Google의 SRE 책은 목표를 100% 지키라고 요구하는 것이 "both unrealistic and undesirable"이라고 씁니다. 대신 목표를 놓쳐도 되는 비율을 미리 정해 둡니다.[^sre-slo]

"보냈다"의 뜻도 정해야 합니다. 이메일 서비스인 Amazon SES를 예로 들면, Send는 발송 요청이 성공했고 SES가 전달을 시도한다는 뜻입니다. Delivery는 수신 메일 서버에 전달했다는 뜻이고, Bounce는 수신 메일 서버의 영구 거절을 뜻합니다. SES가 재시도를 그만둔 일시 반송도 여기에 들어갑니다.[^ses-event] 첫 설계가 사업자 호출의 성공을 "발송 완료"로 저장하면, 재는 것은 Send 쪽이고 반송은 보이지 않습니다.

금액이 틀린 고지서는 전달에 성공해도 실패입니다. Google의 SRE 워크북은 청구 파이프라인의 정확성 오류가 과다 청구나 과소 청구로 이어질 수 있다고 적습니다.[^sre-pipeline] 그래서 약속은 접수, 전달, 정확성 가운데 무엇을 말하는지까지 적어야 합니다. 고지서의 법적 도달 요건은 이 글에서 확인하지 않았습니다.

### 무엇이 바뀌면 설계가 바뀌나

약속에 값이 붙으면 요구사항 목록이 늘어납니다. 첫 설계는 그 목록을 모두 같은 무게로 받습니다. 큐로 부하를 견디고, 화면에서 진행률을 보여 주고, 양식도 자유롭게 바꾸게 합니다. 리뷰어는 목록을 다 받기 전에 묻습니다. 어느 값이 바뀌면 구조를 다시 그려야 합니까?

SEI의 아키텍처 평가 기법 ATAM은 그런 자리를 sensitivity point라고 부릅니다. 특정 품질 속성의 결과를 크게 좌우하는 구조상의 성질입니다. 그 성질이 둘 이상의 속성을 함께 흔들면 tradeoff point입니다.[^atam] 고지서 사례에서 저는 세 값을 후보로 둡니다. 마감 창, 발송 사업자의 속도와 일일 한도, 중복 발송을 허용하는지입니다.

발송 사업자의 한도는 내 코드 밖에 있는 설계 입력입니다. SES는 계정과 리전마다 24시간 발송 한도와 초당 발송 속도를 둡니다. 24시간 한도를 넘는 호출은 거절합니다.[^ses-quota] 300만 건을 72시간에 보내려면 하루 100만 건을 받아 줘야 합니다. 사업자의 하루 한도가 그보다 낮으면, 소비자를 아무리 늘려도 마감을 지키지 못합니다.

아직 모르는 값도 있습니다. ATAM 보고서는 내린 결정뿐 아니라 아직 내리지 않은 핵심 결정도 표시해 두라고 씁니다.[^atam] 그래서 리뷰어는 빈칸을 추측으로 채우지 말고 "안 정함"이라고 적게 합니다. 고지서 사례는 전자 발송 안에서 어떤 채널과 사업자를 쓸지가 지금도 안 정함입니다.

**여기까지 제가 하려던 이야기는** 이렇습니다. "300만 건을 보낸다"에는 납부기한에서 구한 마감 창과 실패 허용이 붙어야 합니다. 그리고 요구를 모두 받기 전에, 구조를 바꾸는 값을 먼저 찾아야 합니다. 다음 질문은 그 값이 바뀔 때 어디를 고치느냐입니다.

## 경계와 대가

### 어떤 변경을 한곳에 가두나

첫 설계는 기술 계층으로 코드를 나눕니다. 컨트롤러, 서비스, 저장소입니다. 처리 순서를 따라 생성, 렌더링, 발송으로 나누는 방법도 쉽게 떠오릅니다. 리뷰어는 두 방법에 같은 질문을 던집니다. 발송 사업자가 바뀌면 파일 몇 곳을 고칩니까?

Parnas는 1972년 논문에서 처리 흐름도를 출발점으로 모듈을 나누는 것은 거의 항상 틀렸다고 썼습니다. 대신 까다로운 결정과 바뀌기 쉬운 결정을 먼저 꼽아 보자고 제안합니다. 그리고 모듈마다 그 결정 하나를 다른 모듈에게서 숨깁니다.[^parnas]

고지서 사례에서 바뀔 결정은 청구 계산 규칙, 발행 확정과 정정 규칙, 고지서 양식, 발송 채널과 사업자, 재발송 규칙이라고 가정합니다. 고지서 흐름의 다섯 단계를 그대로 모듈로 삼지 않고, 이 결정을 기준으로 나눕니다. 재발송 규칙은 발송과 도달 확인에 걸치지만 판단은 한 모듈에 둡니다. 사업자 호출 방식과 오류 코드는 발송 어댑터 안에 가두고, 양식은 렌더링 모듈만 압니다.

Cockburn의 Hexagonal Architecture도 같은 방향의 도구입니다. 실행 시점의 장치와 데이터베이스가 없어도 애플리케이션을 개발하고 검증할 수 있게 하려는 구조입니다.[^hex] 다만 경계는 무엇이 바뀔지에 대한 예측입니다. 목록이 틀리면 경계도 틀린 자리에 섭니다.

### 이 패턴으로 무엇을 잃나

잃는 것을 따지기 전에, 큐와 배치가 애초에 필요한지부터 묻습니다. 실시간, 비동기, 배치는 셋 중 하나를 고르는 선택지가 아닙니다. 서로 다른 질문의 답이라서 한 시스템에서 함께 쓸 수 있습니다.

1. **요청한 사람이 그 자리에서 결과를 기다리나요?** 기다리면 요청받은 자리에서 바로 답하고(실시간), 아니면 비동기로 처리할 수 있습니다.[^bg]
2. **일의 재료가 언제 다 모이나요?** 건마다 바로 있으면 건별로 처리하고, 마감해야 모이면 배치로 처리합니다.
3. **받는 쪽이 몰리는 양을 감당하나요?** 감당하면 바로 보내고, 못 하면 큐에 쌓아 속도를 조절합니다.[^queue]

<figure class="arch-gate-embed">
<style>
.arch-gate-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .arch-gate-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.arch-gate-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.arch-gate-embed .ag-group{fill:none;stroke:var(--accent);stroke-width:1.5;}
.arch-gate-embed .ag-box{fill:var(--box);stroke:var(--muted);stroke-width:1.2;}
.arch-gate-embed .ag-q{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.arch-gate-embed .ag-kind{fill:var(--accent);font-size:13.5px;text-anchor:middle;}
.arch-gate-embed .ag-cond{fill:var(--muted);font-size:13px;text-anchor:middle;}
.arch-gate-embed .ag-ans{fill:var(--ink);font-size:14px;font-weight:700;text-anchor:middle;}
.arch-gate-embed .ag-plus{fill:var(--muted);font-size:20px;text-anchor:middle;}
.arch-gate-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 404" role="img" aria-label="서로 다른 세 질문. 결과를 지금 기다리는지는 응답 방식을 정한다. 일의 재료가 언제 모이는지는 처리 단위를 정한다. 받는 쪽이 몰리는 양을 감당하는지는 유입 조절을 정한다. 세 답은 함께 쓴다.">
<rect class="ag-group" x="10" y="4" width="340" height="116" rx="10"/>
<text class="ag-q" x="180" y="29">결과를 지금 기다리나?</text>
<text class="ag-kind" x="180" y="49">정하는 것: 응답 방식</text>
<rect class="ag-box" x="20" y="60" width="156" height="50" rx="7"/>
<text class="ag-cond" x="98" y="80">기다린다</text>
<text class="ag-ans" x="98" y="100">실시간 응답</text>
<rect class="ag-box" x="184" y="60" width="156" height="50" rx="7"/>
<text class="ag-cond" x="262" y="80">기다리지 않는다</text>
<text class="ag-ans" x="262" y="100">비동기</text>
<text class="ag-plus" x="180" y="139">+</text>
<rect class="ag-group" x="10" y="144" width="340" height="116" rx="10"/>
<text class="ag-q" x="180" y="169">재료가 언제 다 모이나?</text>
<text class="ag-kind" x="180" y="189">정하는 것: 처리 단위</text>
<rect class="ag-box" x="20" y="200" width="156" height="50" rx="7"/>
<text class="ag-cond" x="98" y="220">건마다 바로</text>
<text class="ag-ans" x="98" y="240">건별 처리</text>
<rect class="ag-box" x="184" y="200" width="156" height="50" rx="7"/>
<text class="ag-cond" x="262" y="220">마감해야</text>
<text class="ag-ans" x="262" y="240">배치</text>
<text class="ag-plus" x="180" y="279">+</text>
<rect class="ag-group" x="10" y="284" width="340" height="116" rx="10"/>
<text class="ag-q" x="180" y="309">받는 쪽이 감당하나?</text>
<text class="ag-kind" x="180" y="329">정하는 것: 유입 조절</text>
<rect class="ag-box" x="20" y="340" width="156" height="50" rx="7"/>
<text class="ag-cond" x="98" y="360">감당한다</text>
<text class="ag-ans" x="98" y="380">바로 보냄</text>
<rect class="ag-box" x="184" y="340" width="156" height="50" rx="7"/>
<text class="ag-cond" x="262" y="360">못 한다</text>
<text class="ag-ans" x="262" y="380">큐와 속도 조절</text>
</svg>
<figcaption>셋 중 하나를 고르지 않습니다. 세 질문에 따로 답하고, 답을 함께 씁니다.</figcaption>
</figure>

고지서의 일에 이 질문을 던지면 단계마다 답이 다릅니다. "다시 보내기" 버튼은 고객이 화면에서 누른다고 더 가정한 것입니다.

<style>.arch-way th,.arch-way td{word-break:keep-all;padding-left:.4em;padding-right:.4em;}.arch-way th:nth-child(1){width:24%;}.arch-way th:nth-child(2){width:28%;}</style>

| 단계 | 방식 | 이유 |
|---|---|---|
| 청구 확정 | 배치 | 한 달 사용량이 다 모여야 금액이 정해집니다 |
| 발행과 발송 | 비동기와 큐 | 화면 앞에서 기다리는 사람이 없고, 발송 사업자에 속도 한도가 있습니다 |
| 도달 확인 | 비동기, 배치로 보완 | 결과가 나중에 오고, 오지 않은 건은 모아서 조회합니다 |
| 고객이 누른 다시 보내기 | 접수는 실시간, 발송은 비동기 | 고객은 접수됐는지만 바로 알면 됩니다 |
{: .arch-way}

이 사례에서 배치를 쓰는 이유는 금액의 재료가 마감 때 모이기 때문입니다. 큐를 쓰는 이유는 기다리는 사람이 없고 받는 쪽에 한도가 있기 때문입니다. 다른 이유도 있습니다. 처리할 양이 많아 묶으려고 배치를 쓰기도 하고,[^spring-batch] 일이 오래 걸려 응답과 떼려고 비동기로 돌리기도 합니다.[^bg]

그래서 이 사례에는 큐가 남습니다. 큐는 창구 앞의 대기 줄과 같아서, 몰린 일을 받아 두고 처리할 수 있는 속도로 내보냅니다. 리뷰어는 얻는 것은 인정하고, 큐 때문에 무엇을 떠안는지 묻습니다.

떠안는 것은 적체, 중복, 순서입니다. 큐는 처리 속도를 늘려 주지 않습니다. 2시간 창이 약속인데 초당 100건밖에 못 보내면, 큐가 받아 둔 일은 마감 뒤에 나갑니다. 소비자를 늘려도 사업자 호출 속도를 제한하지 않으면 과부하가 하류로 옮겨 갑니다.[^queue] 대부분의 큐는 같은 메시지를 두 번 이상 전달할 수 있고, 순서를 언제나 지켜 주지도 않습니다.[^queue] 계속 실패하는 메시지는 따로 빼는 처리도 필요합니다.[^consumers]

고지서의 중복은 두 가지입니다. 같은 고지서를 뜻하지 않게 두 번 보내는 중복 발송과, 한 청구에 유효한 고지서가 두 장 발행되는 이중 청구입니다. 막는 자리도 다릅니다. 중복 발송은 발송 건(고지서 번호와 발송 회차)에서, 이중 청구는 발행 건(청구 한 건에 유효한 고지서 하나)에서 막습니다. 반송 뒤의 재발송은 새 회차라서 중복이 아닙니다.

첫 설계처럼 소비자가 발행과 발송을 함께 하면, 큐의 재전달이 두 중복을 모두 만들 수 있습니다. 이중 청구는 데이터베이스의 유일 제약으로 막을 수 있습니다.[^idem] 중복 발송은 다릅니다. 브로커의 exactly-once 기능도 소비자가 외부 시스템에 만드는 부수 효과를 제어하지 못합니다.[^idem] 사업자 호출은 데이터베이스 트랜잭션에 넣을 수 없기 때문입니다.

대신 쓸 수 있는 방법은 발송 건마다 호출 전에 "보내는 중"을 기록하고, 호출한 뒤 "완료"로 바꾸는 것입니다. 그러면 "보내는 중"에 멈춘 건이 생깁니다. 보냈는지, 못 보냈는지, 다른 소비자가 처리 중인지 알 수 없는 건입니다.

왜 알 수 없을까요? 호출자가 받는 단서는 응답뿐인데, 응답이 없는 이유가 둘이기 때문입니다. 요청이 가다가 사라지면 사업자는 아무것도 하지 않습니다. 사업자가 처리한 뒤 응답이 오다가 사라지면, 고지서는 이미 접수됐습니다. 호출자에게는 둘 다 똑같은 무응답입니다.[^aws-retry] 그래서 "응답이 없었다"를 "안 보내졌다"로 읽으면 안 됩니다.

<figure class="arch-lost-embed">
<style>
.arch-lost-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .arch-lost-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.arch-lost-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.arch-lost-embed .ax-title{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.arch-lost-embed .ax-who{fill:var(--muted);font-size:13.5px;text-anchor:middle;}
.arch-lost-embed .ax-life{fill:none;stroke:var(--muted);stroke-width:1;stroke-dasharray:3 4;}
.arch-lost-embed .ax-msg{fill:none;stroke:var(--muted);stroke-width:1.5;}
.arch-lost-embed .ax-lost{fill:none;stroke:var(--accent);stroke-width:2.5;}
.arch-lost-embed .ax-label{fill:var(--ink);font-size:13.5px;text-anchor:middle;}
.arch-lost-embed .ax-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.arch-lost-embed .ax-same{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.arch-lost-embed .ax-head{fill:var(--muted);}
.arch-lost-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 272" role="img" aria-label="두 경우의 비교. 왼쪽은 요청이 가다가 사라져 사업자가 처리하지 않았다. 오른쪽은 사업자가 접수했지만 응답이 오다가 사라졌다. 호출자에게는 둘 다 응답 없음으로 보인다.">
<defs>
<marker id="ax-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="ax-head" d="M0 0L10 5L0 10z"/></marker>
</defs>
<text class="ax-title" x="88" y="20">요청이 사라짐</text>
<text class="ax-title" x="272" y="20">응답이 사라짐</text>
<path class="ax-life" d="M180 8V202"/>
<text class="ax-who" x="34" y="48">호출자</text>
<text class="ax-who" x="140" y="48">사업자</text>
<text class="ax-who" x="214" y="48">호출자</text>
<text class="ax-who" x="320" y="48">사업자</text>
<path class="ax-life" d="M34 58V202M140 58V202M214 58V202M320 58V202"/>
<text class="ax-label" x="65" y="82">요청</text>
<path class="ax-msg" d="M34 92H94" marker-end="url(#ax-head)"/>
<path class="ax-lost" d="M100 85l14 14M114 85l-14 14"/>
<rect class="ax-box" x="96" y="128" width="78" height="32" rx="6"/>
<text class="ax-label" x="135" y="149">처리 안 함</text>
<text class="ax-label" x="267" y="82">요청</text>
<path class="ax-msg" d="M214 92H318" marker-end="url(#ax-head)"/>
<rect class="ax-box" x="284" y="106" width="72" height="32" rx="6"/>
<text class="ax-label" x="320" y="127">접수함</text>
<text class="ax-label" x="291" y="166">응답</text>
<path class="ax-msg" d="M320 176H264" marker-end="url(#ax-head)"/>
<path class="ax-lost" d="M244 169l14 14M258 169l-14 14"/>
<rect class="ax-same" x="20" y="214" width="320" height="48" rx="8"/>
<text class="ax-title" x="180" y="244">호출자에게는 둘 다 "응답 없음"</text>
</svg>
<figcaption>사업자에게 일어난 일은 다르지만 호출자가 받는 것은 같습니다.</figcaption>
</figure>

무슨 일이 있었는지는 처리하는 쪽이 압니다. 그래서 이런 건은 다시 보내기 전에 사업자의 발송 내역부터 조회합니다. 문제는 무엇으로 찾느냐입니다. 사업자가 붙인 번호는 받지 못한 응답 안에 있습니다. 그래서 보낼 때 고지서 번호와 발송 회차를 함께 넣고, 그 값으로 찾을 수 있어야 합니다. NHN Cloud의 알림톡 API는 호출자가 넣은 값으로 발송 내역을 찾게 해 줍니다.[^nhn]

내역에 없다고 바로 다시 보내지는 않습니다. 아직 처리 중일 수 있으므로 잠시 뒤 다시 조회합니다. 언제까지 조회할지는 마감 창에서 거꾸로 정합니다. 그때까지도 모르면 다시 보내거나(중복 위험) 그대로 둘지(누락 위험)를 골라야 합니다. 저는 이 선택이 개발자가 아니라 업무가 답할 질문이라고 봅니다.

<figure class="arch-ask-embed">
<style>
.arch-ask-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .arch-ask-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.arch-ask-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.arch-ask-embed .aq-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.arch-ask-embed .aq-pick{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.arch-ask-embed .aq-name{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.arch-ask-embed .aq-sub{fill:var(--muted);font-size:13.5px;text-anchor:middle;}
.arch-ask-embed .aq-edge{fill:var(--muted);font-size:13.5px;}
.arch-ask-embed .aq-line{fill:none;stroke:var(--muted);stroke-width:1.5;}
.arch-ask-embed .aq-head{fill:var(--muted);}
.arch-ask-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 462" role="img" aria-label="판단 흐름. 응답을 못 받으면 우리 번호로 발송 내역을 조회한다. 있으면 완료로 기록한다. 없으면 잠시 뒤 다시 조회한다. 정한 시각까지도 없으면 업무가 고른다. 다시 보내면 중복 위험이 있고 그대로 두면 누락 위험이 있다.">
<defs>
<marker id="aq-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="aq-head" d="M0 0L10 5L0 10z"/></marker>
</defs>
<rect class="aq-box" x="30" y="10" width="200" height="44" rx="8"/>
<text class="aq-name" x="130" y="37">응답을 못 받음</text>
<path class="aq-line" d="M130 54V88" marker-end="url(#aq-head)"/>
<rect class="aq-box" x="30" y="90" width="200" height="54" rx="8"/>
<text class="aq-name" x="130" y="113">발송 내역 조회</text>
<text class="aq-sub" x="130" y="132">우리 번호로</text>
<path class="aq-line" d="M230 117H268" marker-end="url(#aq-head)"/>
<text class="aq-edge" x="234" y="110">있음</text>
<rect class="aq-box" x="270" y="90" width="80" height="54" rx="8"/>
<text class="aq-name" x="310" y="113">"완료"로</text>
<text class="aq-name" x="310" y="132">기록</text>
<path class="aq-line" d="M130 144V194" marker-end="url(#aq-head)"/>
<text class="aq-edge" x="138" y="174">없음</text>
<rect class="aq-box" x="30" y="196" width="200" height="54" rx="8"/>
<text class="aq-name" x="130" y="219">다시 조회</text>
<text class="aq-sub" x="130" y="238">잠시 뒤</text>
<path class="aq-line" d="M230 223H310V146" marker-end="url(#aq-head)"/>
<text class="aq-edge" x="246" y="216">있음</text>
<path class="aq-line" d="M130 250V300" marker-end="url(#aq-head)"/>
<text class="aq-edge" x="138" y="280">정한 시각까지 없음</text>
<rect class="aq-pick" x="80" y="302" width="200" height="44" rx="8"/>
<text class="aq-name" x="180" y="329">업무가 고른다</text>
<path class="aq-line" d="M180 346V368H95V388" marker-end="url(#aq-head)"/>
<path class="aq-line" d="M180 368H265V388" marker-end="url(#aq-head)"/>
<rect class="aq-box" x="15" y="390" width="160" height="60" rx="8"/>
<text class="aq-name" x="95" y="416">다시 보냄</text>
<text class="aq-sub" x="95" y="437">중복 위험</text>
<rect class="aq-box" x="185" y="390" width="160" height="60" rx="8"/>
<text class="aq-name" x="265" y="416">그대로 둠</text>
<text class="aq-sub" x="265" y="437">누락 위험</text>
</svg>
<figcaption>다시 보내기 전에 먼저 묻고, 끝까지 모를 때만 고릅니다.</figcaption>
</figure>

사업자가 idempotency key를 받으면 재시도가 쉬워집니다. idempotency key는 호출자가 붙이는 식별자로, 받는 쪽이 같은 요청의 재시도를 알아보게 합니다. 원리는 받는 쪽의 기억입니다. 받는 쪽은 키와 처리 결과를 저장해 두고, 같은 키가 다시 오면 새로 처리하지 않습니다.[^aws-retry]

요청이 사라졌던 경우에는 받는 쪽에 키가 없으므로 그때 처리합니다. 응답이 사라졌던 경우에는 키가 남아 있으므로 또 보내지 않습니다. 그래서 호출자는 두 경우를 가르지 못해도 같은 키로 다시 요청할 수 있습니다. 다만 이 기억에는 기한이 있습니다. 받는 쪽이 키를 지우면, 늦게 온 재시도를 새 요청과 구분할 수 없습니다.

<figure class="arch-key-embed">
<style>
.arch-key-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .arch-key-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.arch-key-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.arch-key-embed .ak-axis{fill:none;stroke:var(--muted);stroke-width:1.5;}
.arch-key-embed .ak-kept{fill:none;stroke:var(--accent);stroke-width:5;}
.arch-key-embed .ak-tie{fill:none;stroke:var(--muted);stroke-width:1;}
.arch-key-embed .ak-dot{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.arch-key-embed .ak-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.arch-key-embed .ak-late{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.arch-key-embed .ak-name{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.arch-key-embed .ak-sub{fill:var(--muted);font-size:13.5px;text-anchor:middle;}
.arch-key-embed .ak-head{fill:var(--muted);}
.arch-key-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 386" role="img" aria-label="위에서 아래로 흐르는 시간. 첫 요청에서 받는 쪽이 키를 저장한다. 기한 안의 재시도는 다시 처리하지 않는다. 기한이 지나면 키를 지운다. 그 뒤의 재시도는 새 요청으로 처리될 수 있다.">
<defs>
<marker id="ak-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="ak-head" d="M0 0L10 5L0 10z"/></marker>
</defs>
<text class="ak-sub" x="36" y="16">시간</text>
<path class="ak-axis" d="M36 24V376" marker-end="url(#ak-head)"/>
<path class="ak-kept" d="M36 61V241"/>
<circle class="ak-dot" cx="36" cy="61" r="6"/>
<path class="ak-tie" d="M42 61H64"/>
<rect class="ak-box" x="64" y="32" width="284" height="58" rx="8"/>
<text class="ak-name" x="206" y="56">첫 요청</text>
<text class="ak-sub" x="206" y="77">처리하고 키와 결과를 저장</text>
<circle class="ak-dot" cx="36" cy="151" r="6"/>
<path class="ak-tie" d="M42 151H64"/>
<rect class="ak-box" x="64" y="122" width="284" height="58" rx="8"/>
<text class="ak-name" x="206" y="146">기한 안의 재시도</text>
<text class="ak-sub" x="206" y="167">다시 처리하지 않음</text>
<circle class="ak-dot" cx="36" cy="241" r="6"/>
<path class="ak-tie" d="M42 241H64"/>
<rect class="ak-box" x="64" y="212" width="284" height="58" rx="8"/>
<text class="ak-name" x="206" y="236">기한이 지남</text>
<text class="ak-sub" x="206" y="257">받는 쪽이 키를 지움</text>
<circle class="ak-dot" cx="36" cy="331" r="6"/>
<path class="ak-tie" d="M42 331H64"/>
<rect class="ak-late" x="64" y="302" width="284" height="58" rx="8"/>
<text class="ak-name" x="206" y="326">그 뒤의 재시도</text>
<text class="ak-sub" x="206" y="347">새 요청으로 처리될 수 있음</text>
</svg>
<figcaption>굵은 구간에서만 받는 쪽이 재시도를 알아봅니다.</figcaption>
</figure>

보관 기간과 응답은 회사마다 다릅니다. 이메일 서비스인 Resend는 키를 24시간 보관하고, 재시도에는 처음 보낸 결과를 돌려줍니다.[^resend] NHN Cloud의 알림톡은 10분 동안 같은 키의 요청을 실패로 처리합니다.[^nhn] 이 실패를 "안 보내졌다"로 읽고 새 키로 보내면 중복 발송이 됩니다. 두 기간 모두 72시간 창보다 짧습니다. 그래서 사업자를 고를 때 키를 얼마나 보관하는지, 우리 번호로 내역을 찾을 수 있는지를 함께 물어야 합니다.

**여기까지 제가 하려던 이야기는** 이렇습니다. 지켜야 할 약속에서 마감 창, 사업자 한도, 중복 허용 여부를 골랐습니다. 경계와 대가에서는 바뀔 결정을 모듈에 가두고, 큐의 적체와 두 가지 중복을 따졌습니다. 그런데 이 판단은 지금의 값에 기대고 있습니다. 값이 바뀐 뒤에 누가 이 판단을 다시 볼 수 있을까요?

## 이유와 반증

### 반년 뒤에도 이유를 알 수 있나

첫 설계의 설명 자료는 상자와 화살표를 그린 그림 한 장입니다. 리뷰어는 묻습니다. 반년 뒤에 합류한 사람이 왜 큐를 썼는지 이 그림에서 알 수 있습니까?

Kruchten은 4+1 뷰 논문에서 상자 하나가 프로세스인지, 소스인지, 컴퓨터인지 알기 어렵다고 지적하고, 관점을 나눠 적자고 제안합니다.[^kruchten] C4 model은 확대 단계를 나누되, 가치가 있는 단계만 그리라고 합니다.[^c4] 하지만 관점을 나눠 그려도 그림은 결과를 보여 줄 뿐, 버린 대안과 전제를 말해 주지 않습니다.

Michael Nygard는 이유를 모르는 새 사람에게 두 선택만 남는다고 썼습니다. 결정을 무조건 받아들이거나, 무조건 바꾸는 것입니다. 그가 제안한 결정 기록(ADR)은 제목, 맥락, 결정, 상태, 결과를 한두 쪽에 적습니다.[^adr] 고지서 사례로 쓰면 이런 모양이 됩니다. 값은 모두 꾸민 것입니다.

```markdown
# 3. 발송 요청을 큐에 쌓고 속도를 제한해 보낸다

상태: 승인

## 맥락
- 고지서 300만 장, 마감 창 72시간(납부기한에서 구함), 실패 허용 0.1%다.
- 필요한 속도는 재시도를 빼고 초당 약 12건이다.
- 발송 결과를 화면 앞에서 기다리는 사람은 없다.
- 전자 발송을 가정한다. 발송 사업자는 안 정함. 일일 한도는 하루 100만 건 이상이어야 한다.

## 결정
대상을 큐에 넣고, 소비자 전체의 호출 속도를 제한한다.

## 결과
- 좋음: 몰린 일을 받아 두고 사업자 한도 안에서 보낸다.
- 나쁨: 중복 전달과 "보내는 중"에 멈춘 건을 처리해야 한다.
- 중립: 사업자를 정하면 속도 제한 값을 다시 정한다.
```

이 기록에서 다시 쓰이는 부분은 맥락입니다. 납부기한이나 안내 기간이 바뀌어 마감 창이 2시간으로 줄면, 읽는 사람은 전제가 깨졌다는 것을 바로 압니다. 그때는 기록을 지우지 않고 대체됨(superseded)으로 표시해 새 결정을 가리킵니다.[^adr]

ATAM도 지금은 괜찮은 결정을 가정과 함께 적고, 가정이 바뀌면 다시 정당화하게 합니다.[^atam] arc42 문서 틀은 중요하거나 위험한 결정을 근거와 함께 적으라고 합니다.[^arc42] 그래서 이유를 적을 때는, 그 결정이 언제 틀려지는지도 함께 적어야 합니다.

### 틀렸다는 것을 무엇으로 아나

첫 설계는 배포에서 끝납니다. 감시 화면에는 CPU와 메모리, 큐 길이를 올립니다. 리뷰어는 이 화면이 모두 정상인데 고지서가 마감을 넘기는 날을 묻습니다. 그날 무엇이 알려 줍니까?

답은 첫 질문에서 정한 약속을 실패 종류별로 재는 것입니다. 청구 확정 건 중 고지서를 발행한 비율, 마감 창 안에 발송한 비율, 전달과 반송의 비율, 금액이 맞는 비율입니다. 분모를 청구 확정 건에서 시작해야 발행 누락이 보입니다. Google의 워크북은 파이프라인의 신선도 목표를 "정한 시간 안에 처리한 데이터의 비율" 같은 모양으로 적습니다.[^sre-pipeline] 정확성은 파이프라인에 들어온 레코드 중 맞는 값이 나온 비율로 잽니다.[^sre-impl] 단계마다 따로 재면 전체를 놓칩니다. 고지서를 받는 사람에게 의미 있는 것은 모든 단계를 지난 결과입니다.[^sre-pipeline]

이 글에서는 자원과 서비스의 지표를 원인을 찾는 용도로 둡니다. latency, traffic, errors, saturation을 보는 방법이 있고, 자원마다 사용률, 포화, 오류를 보는 USE, 서비스마다 요청률, 오류, 소요 시간을 보는 RED가 있습니다.[^signals] 이 지표들은 왜 늦는지를 좁혀 줍니다. 약속을 어겼는지는 약속을 잰 지표가 말해 줍니다.

약속을 재면 바꾸는 방법도 달라집니다. 저라면 고지서 양식을 바꿀 때 300만 건 전체에 바로 적용하지 않겠습니다. 일부에 정해진 시간 동안만 적용하고 평가하는 canary 배포를 쓰겠습니다.[^canary] 평가 기준도 정확성과 전달 결과입니다.

**여기까지 제가 하려던 이야기는** 이렇습니다. 지켜야 할 약속을 정하고, 그 약속에 맞춰 경계와 대가를 골랐습니다. 이유와 반증에서는 결정의 전제를 기록하고, 약속을 재는 지표를 두었습니다. 전제는 선택이 언제 틀려지는지를 말하고, 지표는 지금 틀렸는지를 말합니다. 남은 것은 틀렸다는 신호를 받은 다음입니다. 실패한 뒤의 대처는 [고지서 300만 건, 실패한 다음을 설계하기]({{ site.baseurl }}/2026/12/29/bill-sending-failure.html)에서 잇습니다.

## 그래서 무엇을 배웠나

지표가 약속을 어기면 설계를 고칩니다. 지표는 지켜지는데 고지서를 받는 쪽의 문제가 남는다면, 약속이 현실을 담지 못한 것입니다. 그때는 약속을 고칩니다. Google의 워크북도 서비스의 현실이 바뀌면 지표와 목표를 바꿔야 한다고 씁니다.[^sre-impl] 그래서 여섯 번째 질문은 첫 번째 질문으로 돌아갑니다. 언제까지, 몇 건이 실패해도 됩니까?

<figure class="arch-loop-embed">
<style>
.arch-loop-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .arch-loop-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.arch-loop-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.arch-loop-embed .al-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.arch-loop-embed .al-name{fill:var(--ink);font-size:16px;font-weight:700;text-anchor:middle;}
.arch-loop-embed .al-sub{fill:var(--muted);font-size:13.5px;text-anchor:middle;}
.arch-loop-embed .al-next{fill:none;stroke:var(--muted);stroke-width:1.5;}
.arch-loop-embed .al-back{fill:none;stroke:var(--accent);stroke-width:2;stroke-dasharray:5 4;}
.arch-loop-embed .al-note{fill:var(--accent);font-size:14.5px;}
.arch-loop-embed .al-head-next{fill:var(--muted);}
.arch-loop-embed .al-head-back{fill:var(--accent);}
.arch-loop-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 372" role="img" aria-label="약속에서 설계, 결정 기록, 지표로 이어지는 순환. 지표가 약속을 어기면 설계로 돌아가고, 약속이 현실을 못 담으면 약속으로 돌아간다.">
<defs>
<marker id="al-next-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="al-head-next" d="M0 0L10 5L0 10z"/></marker>
<marker id="al-back-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path class="al-head-back" d="M0 0L10 5L0 10z"/></marker>
</defs>
<rect class="al-box" x="112" y="12" width="136" height="54" rx="8"/>
<text class="al-name" x="180" y="45">약속</text>
<path class="al-next" d="M180 66V108" marker-end="url(#al-next-head)"/>
<rect class="al-box" x="112" y="110" width="136" height="54" rx="8"/>
<text class="al-name" x="180" y="134">설계</text>
<text class="al-sub" x="180" y="153">경계와 대가</text>
<path class="al-next" d="M180 164V206" marker-end="url(#al-next-head)"/>
<rect class="al-box" x="112" y="208" width="136" height="54" rx="8"/>
<text class="al-name" x="180" y="241">결정 기록</text>
<path class="al-next" d="M180 262V304" marker-end="url(#al-next-head)"/>
<rect class="al-box" x="112" y="306" width="136" height="54" rx="8"/>
<text class="al-name" x="180" y="339">지표</text>
<path class="al-back" d="M112 333H98V137H110" marker-end="url(#al-back-head)"/>
<text class="al-note" text-anchor="end"><tspan x="90" y="218">지표가 약속을</tspan><tspan x="90" y="236">어기면</tspan><tspan x="90" y="254">설계를 고침</tspan></text>
<path class="al-back" d="M248 333H262V39H250" marker-end="url(#al-back-head)"/>
<text class="al-note" text-anchor="start"><tspan x="270" y="170">약속이 현실을</tspan><tspan x="270" y="188">못 담으면</tspan><tspan x="270" y="206">약속을 고침</tspan></text>
</svg>
<figcaption>지표에서 나가는 점선 두 개가 설계와 약속으로 돌아갑니다.</figcaption>
</figure>

처음의 설계와 리뷰 뒤의 설계는 그림만 보면 크게 다르지 않을 수 있습니다. 큐도 배치도 남습니다. 몇 가지 일은 자리를 옮깁니다. 발행은 배치가 맡고, 보낼 일은 데이터베이스에 먼저 남긴 뒤 큐로 옮기며, 작업자는 발송만 합니다. 그러면 큐가 같은 메시지를 다시 전달해도 고지서가 새로 발행되지 않습니다. 큐로 옮기다가 멈춰도 보낼 일은 데이터베이스에 남아 다시 옮길 수 있습니다. 중복 발송은 여전히 따로 막아야 합니다. 더 크게 달라진 것은 구조 옆에 붙은 문장들입니다. 마감 창은 몇 시간인지, 중복은 누가 판단하는지, 어떤 값이 바뀌면 이 결정을 버리는지입니다. 이 상상에서 제가 얻은 것은 새 패턴이 아닙니다. **아키텍트의 리뷰는 구조를 바꾸기 전에, 그 구조가 지키는 약속을 묻는 일입니다.**

<figure class="arch-diff-embed">
<style>
.arch-diff-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .arch-diff-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.arch-diff-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.arch-diff-embed .ad-title{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.arch-diff-embed .ad-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.arch-diff-embed .ad-moved{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.arch-diff-embed .ad-name{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.arch-diff-embed .ad-sub{fill:var(--muted);font-size:13px;text-anchor:middle;}
.arch-diff-embed .ad-line{fill:none;stroke:var(--muted);stroke-width:1.5;}
.arch-diff-embed .ad-split{fill:none;stroke:var(--muted);stroke-width:1;stroke-dasharray:3 4;}
.arch-diff-embed .ad-head{fill:var(--muted);}
.arch-diff-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 428" role="img" aria-label="리뷰 전후의 구성 비교. 리뷰 전에는 배치가 대상을 큐에 넣고, 소비자가 발행과 발송을 함께 한다. 리뷰 후에는 배치가 발행을 맡아 보낼 일을 데이터베이스에 먼저 남기면, 그 일이 큐로 옮겨지고, 작업자는 발송만 한다. 양쪽 모두 마지막에 발송 사업자를 호출한다.">
<defs>
<marker id="ad-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="ad-head" d="M0 0L10 5L0 10z"/></marker>
</defs>
<text class="ad-title" x="90" y="20">리뷰 전</text>
<text class="ad-title" x="270" y="20">리뷰 후</text>
<path class="ad-split" d="M180 8V420"/>
<rect class="ad-box" x="12" y="34" width="156" height="54" rx="8"/>
<text class="ad-name" x="90" y="57">배치</text>
<text class="ad-sub" x="90" y="76">대상 읽기</text>
<path class="ad-line" d="M90 88V196" marker-end="url(#ad-head)"/>
<rect class="ad-box" x="12" y="198" width="156" height="54" rx="8"/>
<text class="ad-name" x="90" y="230">큐</text>
<path class="ad-line" d="M90 252V278" marker-end="url(#ad-head)"/>
<rect class="ad-box" x="12" y="280" width="156" height="54" rx="8"/>
<text class="ad-name" x="90" y="303">소비자</text>
<text class="ad-sub" x="90" y="322">발행과 발송</text>
<path class="ad-line" d="M90 334V360" marker-end="url(#ad-head)"/>
<rect class="ad-box" x="12" y="362" width="156" height="54" rx="8"/>
<text class="ad-name" x="90" y="394">발송 사업자</text>
<rect class="ad-moved" x="192" y="34" width="156" height="54" rx="8"/>
<text class="ad-name" x="270" y="57">배치</text>
<text class="ad-sub" x="270" y="76">대상 읽기와 발행</text>
<path class="ad-line" d="M270 88V114" marker-end="url(#ad-head)"/>
<rect class="ad-moved" x="192" y="116" width="156" height="54" rx="8"/>
<text class="ad-name" x="270" y="139">데이터베이스</text>
<text class="ad-sub" x="270" y="158">고지서와 보낼 일</text>
<path class="ad-line" d="M270 170V196" marker-end="url(#ad-head)"/>
<rect class="ad-box" x="192" y="198" width="156" height="54" rx="8"/>
<text class="ad-name" x="270" y="230">큐</text>
<path class="ad-line" d="M270 252V278" marker-end="url(#ad-head)"/>
<rect class="ad-moved" x="192" y="280" width="156" height="54" rx="8"/>
<text class="ad-name" x="270" y="303">작업자</text>
<text class="ad-sub" x="270" y="322">발송만</text>
<path class="ad-line" d="M270 334V360" marker-end="url(#ad-head)"/>
<rect class="ad-box" x="192" y="362" width="156" height="54" rx="8"/>
<text class="ad-name" x="270" y="394">발송 사업자</text>
</svg>
<figcaption>큐와 배치는 양쪽에 있습니다. 굵은 테두리가 달라진 자리입니다.</figcaption>
</figure>

상상 속의 리뷰어를 기다릴 필요는 없습니다. 다음 설계에서는 큐를 그리기 전에 마감 창과 실패 허용부터 적어 보려 합니다. 답을 모르면 "안 정함"이라고 적겠습니다.

[^qaw]: Mario R. Barbacci 외, *Quality Attribute Workshops (QAWs), Third Edition*, CMU/SEI-2003-TR-016. <https://www.sei.cmu.edu/documents/716/2003_005_001_14249.pdf>
[^sre-slo]: Google, *Site Reliability Engineering*, "Service Level Objectives". <https://sre.google/sre-book/service-level-objectives/>
[^stripe-invoice]: Stripe Documentation, "How invoicing works". <https://docs.stripe.com/invoicing/overview>; "Status transitions and finalization". <https://docs.stripe.com/invoicing/integration/workflow-transitions>
[^square]: Square Developer Documentation, "Invoices API". <https://developer.squareup.com/docs/invoices-api/overview>
[^ses-event]: AWS, Amazon SES Developer Guide, "Monitoring your email sending". <https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html>
[^sre-pipeline]: Google, *The Site Reliability Workbook*, "Data Processing Pipelines". <https://sre.google/workbook/data-processing/>
[^atam]: Rick Kazman, Mark Klein, Paul Clements, *ATAM: Method for Architecture Evaluation*, CMU/SEI-2000-TR-004. <https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf>
[^ses-quota]: AWS, Amazon SES Developer Guide, "Production access and sending limits in Amazon SES". <https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html>
[^parnas]: D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", *Communications of the ACM* 15(12), 1972. 대학 서버의 사본으로 확인했습니다. <https://www.win.tue.nl/~wstomv/edu/2ip30/references/criteria_for_modularization.pdf>
[^hex]: Alistair Cockburn, "Hexagonal Architecture". <https://alistair.cockburn.us/hexagonal-architecture/>
[^bg]: Microsoft, Azure Architecture Center, "Background jobs". <https://learn.microsoft.com/en-us/azure/architecture/best-practices/background-jobs>
[^spring-batch]: Spring Batch Reference Documentation, "Spring Batch Introduction". <https://docs.spring.io/spring-batch/reference/spring-batch-intro.html>
[^queue]: Microsoft, Azure Architecture Center, "Queue-Based Load Leveling pattern". <https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling>
[^consumers]: Microsoft, Azure Architecture Center, "Competing Consumers pattern". <https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers>
[^idem]: Microsoft, Azure Architecture Center, "Idempotent Consumer pattern". <https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer>
[^aws-retry]: Malcolm Featonby, "Making retries safe with idempotent APIs", The Amazon Builders' Library. <https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/>
[^nhn]: NHN Cloud, "알림톡 API v2.3 가이드". <https://docs.nhncloud.com/ko/Notification/KakaoTalk%20Bizmessage/ko/alimtalk-api-guide/>
[^resend]: Resend Documentation, "Idempotency Keys". <https://resend.com/docs/dashboard/emails/idempotency-keys>
[^kruchten]: Philippe Kruchten, "The 4+1 View Model of Software Architecture", *IEEE Software* 12(6), 1995. arXiv의 저자 원고 사본으로 확인했습니다. <https://arxiv.org/abs/2006.04975>
[^c4]: C4 model, "Diagrams". <https://c4model.com/diagrams>
[^adr]: Michael Nygard, "Documenting Architecture Decisions", 2011. <https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>
[^arc42]: arc42 Documentation, "Section 9". <https://docs.arc42.org/section-9/>
[^sre-impl]: Google, *The Site Reliability Workbook*, "Implementing SLOs". <https://sre.google/workbook/implementing-slos/>
[^signals]: Google, *Site Reliability Engineering*, "Monitoring Distributed Systems" <https://sre.google/sre-book/monitoring-distributed-systems/>; Brendan Gregg, "The USE Method" <https://www.brendangregg.com/usemethod.html>; Grafana Labs, "The RED Method" <https://grafana.com/blog/the-red-method-how-to-instrument-your-services/>
[^canary]: Google, *The Site Reliability Workbook*, "Canarying Releases". <https://sre.google/workbook/canarying-releases/>
