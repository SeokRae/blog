---
layout: post
date: 2026-12-29
title: "고지서 300만 건, 실패한 다음을 설계하기"
subtitle: "보냈는지 모를 때, 금액이 틀렸을 때, 시스템이 스스로 끝내지 못할 때"
tags: [아키텍처, 설계, 운영]
---

고지서 300만 건을 보내다 보면 일부는 잘못됩니다. 어떤 건은 보냈는지 알 수 없습니다. 어떤 건은 금액이 틀렸습니다. 어떤 건은 시스템이 혼자 끝내지 못해 사람을 기다립니다. 이 글은 그다음에 무엇을 할지 설계해 본 기록입니다.

[아키텍트가 된 내가 지금 내 설계를 리뷰한다면]({{ site.baseurl }}/2026/12/27/architect-reviews-my-design.html)에서 이어지는 글입니다. 이 시스템은 설명하려고 꾸민 사례이고, 제가 만들거나 운영한 적은 없습니다. 수치도 꾸민 값입니다.

구조는 그 글에서 리뷰한 뒤의 모습을 전제합니다. 배치(정해 둔 때에 모아서 처리하는 작업)가 고지서를 발행합니다. 보낼 일은 데이터베이스에 먼저 남긴 뒤 큐(처리할 일을 줄 세워 두는 곳)로 옮깁니다. 작업자(큐에서 일을 꺼내는 프로세스)는 발송만 합니다.

실패를 설계한다고 하면 재시도를 몇 번 할지부터 정하기 쉽습니다. 그런데 저는 사실 횟수가 중요한 게 아니라, 이런 상황에 대한 대처가 있다는 게 중요한 것 같습니다. 그래서 보냈는지 모름, 틀린 금액, 끝내지 못한 일에서 각각 어떤 대처를 두었는지 적어 봅니다.

## 보냈는지 모름

작업자가 발송 사업자(발송을 대신해 주는 회사)를 호출했는데 응답이 없습니다. 쉽게 떠오르는 답은 실패로 적고 다시 보내는 것입니다. 정할 것은 재시도 횟수뿐인 것처럼 보여요.

이 답은 사업자가 이미 접수한 경우에 깨집니다. 접수한 뒤 응답만 사라지면, 작업자는 "실패"로 적고 새 번호를 만들어 다시 보냅니다. 사업자에게는 다른 요청이므로 고객은 같은 고지서를 두 번 받습니다. 횟수를 3번에서 1번이나 10번으로 바꿔도 이 순서는 그대로입니다. 요청이 사라진 경우와 응답이 사라진 경우를 호출자가 가를 수 없는 이유는 [이전 글]({{ site.baseurl }}/2026/12/27/architect-reviews-my-design.html)에서 다뤘습니다.

그래서 제가 잡은 방향은, 보내졌는지 아닌지는 확실하게 알 수 없으니 상태를 확인한 뒤에 멱등 처리하는 것이었습니다. 멱등 처리는 같은 요청이 여러 번 가도 결과가 한 번만 생기게 하는 것입니다.

이 설계에서는 응답이 없으면 그 건을 "보내는 중"에 그대로 둡니다. 다시 처리할 때는 보내기 전에 발송 번호로 사업자의 내역을 조회합니다. 발송 번호는 호출할 때 새로 만들지 않고 미리 정해 둡니다.

조회해서 내역에 있으면 접수로 기록합니다. 몇 번 조회해도 없으면, 사업자가 idempotency key(같은 요청임을 알아보게 하는 값)를 기억하는 기한인지 봅니다. 기한 안이면 같은 발송 번호로 다시 보냅니다. 기한이 지났으면 자동 재시도를 멈추고 **보류**로 남깁니다. 보류는 사업자가 고지서를 받았는지 모른다는 뜻입니다.

<figure class="fail-unknown-embed">
<style>
.fail-unknown-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .fail-unknown-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.fail-unknown-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.fail-unknown-embed .fu-group{fill:none;stroke:var(--muted);stroke-width:1;stroke-dasharray:3 4;}
.fail-unknown-embed .fu-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.fail-unknown-embed .fu-key{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.fail-unknown-embed .fu-title{fill:var(--ink);font-size:15px;font-weight:700;}
.fail-unknown-embed .fu-name{fill:var(--ink);font-size:14px;font-weight:700;text-anchor:middle;}
.fail-unknown-embed .fu-step{fill:var(--ink);font-size:13.5px;text-anchor:middle;}
.fail-unknown-embed .fu-why{fill:var(--accent);font-size:13px;}
.fail-unknown-embed .fu-line{fill:none;stroke:var(--muted);stroke-width:1.5;}
.fail-unknown-embed .fu-head{fill:var(--muted);}
.fail-unknown-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 406" role="img" aria-label="위쪽은 떠오르는 답이 깨지는 순서. 사업자가 접수했지만 응답이 사라지고, 실패로 기록해 새 번호로 다시 보내면 고객이 두 번 받는다. 아래쪽은 고친 답. 모름 상태에서는 근거가 있을 때만 옮겨 간다. 내역에 있으면 접수로 기록하고, 내역에 없지만 사업자가 키를 기억하면 같은 번호로 다시 보내고, 기한이 지났으면 보류한다.">
<defs>
<marker id="fail-unknown-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="fu-head" d="M0 0L10 5L0 10z"/></marker>
</defs>
<rect class="fu-group" x="6" y="4" width="348" height="138" rx="10"/>
<text class="fu-title" x="16" y="27">떠오르는 답: 실패로 적고 다시</text>
<rect class="fu-box" x="14" y="40" width="96" height="34" rx="6"/>
<text class="fu-step" x="62" y="62">사업자 접수</text>
<path class="fu-line" d="M110 57H130" marker-end="url(#fail-unknown-head)"/>
<rect class="fu-box" x="132" y="40" width="96" height="34" rx="6"/>
<text class="fu-step" x="180" y="62">응답 사라짐</text>
<path class="fu-line" d="M228 57H248" marker-end="url(#fail-unknown-head)"/>
<rect class="fu-box" x="250" y="40" width="96" height="34" rx="6"/>
<text class="fu-step" x="298" y="62">실패로 기록</text>
<path class="fu-line" d="M298 74V96" marker-end="url(#fail-unknown-head)"/>
<rect class="fu-box" x="212" y="98" width="134" height="34" rx="6"/>
<text class="fu-step" x="279" y="120">새 번호로 다시</text>
<path class="fu-line" d="M212 115H184" marker-end="url(#fail-unknown-head)"/>
<rect class="fu-key" x="14" y="98" width="168" height="34" rx="6"/>
<text class="fu-name" x="98" y="120">고객이 두 번 받음</text>
<text class="fu-title" x="16" y="171">고친 답: 근거가 있을 때만 옮김</text>
<rect class="fu-key" x="14" y="182" width="150" height="48" rx="8"/>
<text class="fu-name" x="89" y="202">모름</text>
<text class="fu-step" x="89" y="221">먼저 내역 조회</text>
<path class="fu-line" d="M36 230V264H224" marker-end="url(#fail-unknown-head)"/>
<path class="fu-line" d="M36 264V324H224" marker-end="url(#fail-unknown-head)"/>
<path class="fu-line" d="M36 324V384H224" marker-end="url(#fail-unknown-head)"/>
<text class="fu-why" x="46" y="256">내역에 있음</text>
<text class="fu-why" x="46" y="316">없음, 사업자가 키를 기억함</text>
<text class="fu-why" x="46" y="376">없음, 키 기한이 지남</text>
<rect class="fu-box" x="226" y="244" width="128" height="40" rx="8"/>
<text class="fu-name" x="290" y="269">접수로 기록</text>
<rect class="fu-box" x="226" y="304" width="128" height="40" rx="8"/>
<text class="fu-name" x="290" y="329">같은 번호로 다시</text>
<rect class="fu-box" x="226" y="364" width="128" height="40" rx="8"/>
<text class="fu-name" x="290" y="389">보류</text>
</svg>
<figcaption>"모름"에서 나가는 화살표에는 옮겨도 되는 근거가 붙습니다.</figcaption>
</figure>

여기서 배운 것은 **자동으로 다시 보내도 되는지는 횟수가 아니라 사업자의 기억이 남아 있는지가 정한다**는 점입니다. 대신 잃는 것도 있습니다. 보류한 건은 늦게 나가거나 끝내 못 나갈 수 있습니다.

발송 번호로 내역을 조회할 수 있다는 것과 키 기한 24시간은 이 설계의 가정입니다. 실제 사업자를 고를 때 확인해야 합니다.

**여기까지 제가 하려던 이야기는** 이렇습니다. 응답이 없는 건은 "실패"가 아니라 "모름"입니다. 모름은 내역이나 사업자의 기억이라는 근거가 있을 때만 앞으로 나가고, 근거가 없으면 멈춥니다. 그런데 보낼 내용 자체가 틀렸다면 어떻게 해야 할까요?

## 틀린 금액

요금 담당자가 단가를 100원 대신 10,000원으로 등록했다고 해 봅니다. 고지서 300만 장 가운데 30만 장이 틀린 금액으로 저장됐고, 발송 전 검사가 배치를 멈췄습니다. 이 검사가 틀린 금액을 언제나 잡아 주지는 않습니다.

쉽게 떠오르는 답은 지우고 다시 만드는 것입니다. 지운 뒤에 고객이 왜 늦었는지 물으면 문제가 드러납니다. 몇 명이 얼마나 틀렸는지 조회하려 해도 틀린 행이 없습니다.

이미 나간 고지서라면 금액을 고치는 답이 떠오릅니다. 그러면 고객의 손에 있는 고지서와 데이터베이스의 금액이 달라지고, 고객이 무엇을 받았는지 보여 줄 기록이 사라집니다.

제 생각은 아직 보내지 않았으니 틀린 30만 장만 버리고 다시 계산하되, 버리는 방식은 삭제가 아니어야 한다는 것이었습니다. 지우면 왜 틀렸는지 기록이 사라지니, 폐기로 표시하고 남겨야 한다고 봤어요. 다시 계산하기 전에 원데이터, 곧 승인된 요금 문서부터 확인해야 합니다. 확인 없이 돌리면 틀린 단가로 또 계산할 수 있습니다.

폐기할 고지서는 금액이 아니라 단가로 고릅니다. 적게 쓴 고객의 고지서는 틀린 금액도 평범해 보이기 때문입니다. 그래서 이 설계에서는 고지서 항목마다 어떤 단가를 썼는지 남기고, 단가표도 덮어쓰지 않습니다. 폐기 표시에는 이유, 근거, 폐기한 사람을 함께 적습니다. 그런 다음 새 실행 번호로 배치를 돌려 그 고객만 다시 계산합니다.

보낸 고지서는 그대로 둡니다. 금액을 고치면 받은 기록이 사라지므로, 바로잡는 고지서를 새로 만들어야 한다고 봤습니다. 정정 고지서는 앞 고지서를 가리킵니다. 정정한 합계와 함께 이미 낸 금액, 이번에 낼 금액이나 돌려받을 금액을 적습니다. 합계만 적으면 고객이 두 번 낼 수 있습니다.

<figure class="fail-amount-embed">
<style>
.fail-amount-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .fail-amount-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.fail-amount-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.fail-amount-embed .fm-box{fill:var(--box);stroke:var(--muted);stroke-width:1.5;}
.fail-amount-embed .fm-old{fill:var(--box);stroke:var(--muted);stroke-width:1.5;stroke-dasharray:5 4;}
.fail-amount-embed .fm-new{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.fail-amount-embed .fm-split{fill:none;stroke:var(--accent);stroke-width:2;}
.fail-amount-embed .fm-line{fill:none;stroke:var(--muted);stroke-width:1.5;}
.fail-amount-embed .fm-head{fill:var(--muted);}
.fail-amount-embed .fm-title{fill:var(--ink);font-size:15px;font-weight:700;text-anchor:middle;}
.fail-amount-embed .fm-label{fill:var(--accent);font-size:13px;text-anchor:middle;}
.fail-amount-embed .fm-name{fill:var(--ink);font-size:14px;font-weight:700;text-anchor:middle;}
.fail-amount-embed .fm-sub{fill:var(--muted);font-size:13px;text-anchor:middle;}
.fail-amount-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 384" role="img" aria-label="경계 양쪽의 비교. PDF를 만들기 전에 고지서를 지우면 몇 명이 틀렸는지 답할 수 없다. 고친 답은 틀린 고지서를 폐기 표시로 남기고 새 고지서를 유효하게 바꾸는 것이다. 보낸 뒤에 금액을 고치면 고객이 받은 고지서와 데이터베이스가 달라진다. 고친 답은 보낸 고지서를 그대로 두고 정정 고지서를 덧붙이는 것이다.">
<defs>
<marker id="fail-amount-head" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="fm-head" d="M0 0L10 5L0 10z"/></marker>
</defs>
<path class="fm-split" d="M180 8V354"/>
<text class="fm-title" x="90" y="22">PDF 만들기 전</text>
<text class="fm-title" x="270" y="22">보낸 뒤</text>
<text class="fm-label" x="90" y="46">떠오르는 답</text>
<text class="fm-label" x="270" y="46">떠오르는 답</text>
<rect class="fm-box" x="10" y="54" width="160" height="36" rx="7"/>
<text class="fm-name" x="90" y="77">지우고 다시 만듦</text>
<rect class="fm-box" x="190" y="54" width="160" height="36" rx="7"/>
<text class="fm-name" x="270" y="77">금액을 고침</text>
<path class="fm-line" d="M90 90V110" marker-end="url(#fail-amount-head)"/>
<path class="fm-line" d="M270 90V110" marker-end="url(#fail-amount-head)"/>
<rect class="fm-box" x="10" y="112" width="160" height="52" rx="7"/>
<text class="fm-sub" x="90" y="133">몇 명이 틀렸는지</text>
<text class="fm-sub" x="90" y="153">답할 행이 없음</text>
<rect class="fm-box" x="190" y="112" width="160" height="52" rx="7"/>
<text class="fm-sub" x="270" y="133">고객 손의 금액과</text>
<text class="fm-sub" x="270" y="153">DB가 달라짐</text>
<text class="fm-label" x="90" y="192">고친 답: 바꿔 끼움</text>
<text class="fm-label" x="270" y="192">고친 답: 덧붙임</text>
<rect class="fm-old" x="10" y="202" width="160" height="52" rx="7"/>
<text class="fm-name" x="90" y="223">틀린 고지서</text>
<text class="fm-sub" x="90" y="243">폐기 표시로 남김</text>
<rect class="fm-box" x="190" y="202" width="160" height="52" rx="7"/>
<text class="fm-name" x="270" y="223">보낸 고지서</text>
<text class="fm-sub" x="270" y="243">그대로 둠</text>
<path class="fm-line" d="M90 254V288" marker-end="url(#fail-amount-head)"/>
<text class="fm-sub" x="132" y="276">유효 이동</text>
<path class="fm-line" d="M270 290V256" marker-end="url(#fail-amount-head)"/>
<text class="fm-sub" x="312" y="276">가리킴</text>
<rect class="fm-new" x="10" y="290" width="160" height="52" rx="7"/>
<text class="fm-name" x="90" y="311">새 고지서</text>
<text class="fm-sub" x="90" y="331">이것만 유효</text>
<rect class="fm-new" x="190" y="290" width="160" height="52" rx="7"/>
<text class="fm-name" x="270" y="311">정정 고지서</text>
<text class="fm-sub" x="270" y="331">차액을 적음</text>
<text class="fm-title" x="180" y="376">양쪽 모두 앞의 것을 지우지 않음</text>
</svg>
<figcaption>PDF를 만들기 전의 고지서는 바꿔 끼우고, 보낸 고지서에는 덧붙입니다.</figcaption>
</figure>

여기서 배운 것은 **고객에게 나가기 전의 고지서는 초안이고, 나간 고지서는 고객이 받은 기록**이라는 점입니다. 다만 이 설계의 폐기는 "발송 전"보다 좁은 "PDF 만들기 전"까지입니다. PDF가 있고 발송을 기다리는 건은 발송을 취소하고 정정본을 보냅니다. 보내는 중이거나 보류인 건은 결과가 정해질 때까지 기다립니다.

대신 잃는 것은 쌓이는 기록과, "유효한 고지서"만 골라야 하는 조회 조건입니다.

**여기까지 제가 하려던 이야기는** 이렇습니다. 보냈는지 모름은 "모름"이라는 상태로 남겼고, 틀린 금액은 "폐기"와 "정정"으로 남겼습니다. 두 경우 모두 모르는 것과 틀린 것을 덮어쓰지 않았습니다. 그런데 보류처럼 시스템이 멈춘 건은 누가 다시 움직여야 할까요?

## 끝내지 못한 일

보류는 시스템이 스스로 끝내지 못한 일입니다. 쉽게 떠오르는 답은 담당자에게 알림 메일을 보내고, 담당자가 확인해 손으로 처리하는 것입니다.

이 답은 메일이 지나간 뒤에 깨집니다. 여러 사람이 받으면 저마다 다른 사람이 볼 것이라 여길 수 있습니다. 한 사람이 읽고 다른 일을 해도 다시 알리는 것이 없습니다. 담당자가 시스템 밖에서 직접 보내면 데이터베이스에는 여전히 보류로 남고, 다른 사람이 또 보낼 수 있습니다. 결국 마감이 지난 뒤 고객의 문의로 알게 됩니다.

저는 담당자가 직접 발송하는 방식, 곧 사람이 손으로 처리하게 두는 방식은 안 될 것 같다고 봤습니다. 정확히는 수기로 처리해야 하는 일까지 시스템으로 만들어 두고 싶었어요. 알림은 메일이든 무엇이든 보내야 하고, 에스컬레이션(처리되지 않으면 더 윗사람에게 알리는 것)은 필수라고 봤습니다.

그래서 이 설계에서는 사람의 할 일을 데이터베이스의 한 행으로 만듭니다. 행에는 종류, 대상, 이유, 상태, 담당자 한 명, 기한이 있습니다. 발송 건을 보류로 바꾸는 트랜잭션에서 이 행도 함께 넣습니다. 담당자는 "다시 보내기"나 "그만두기"를 고르고, 실행은 시스템이 합니다. 이전 글이 업무가 답할 질문으로 남긴, 다시 보낼지 그대로 둘지의 선택이 여기입니다. **사람은 판단하고, 실행은 시스템이 합니다.**

알림은 바로 담당자에게 갑니다. 24시간이 지나면 담당자와 팀장에게, 48시간이 지나면 담당자와 부서장에게 알리고, 그 뒤로도 24시간마다 알립니다. 이 값들은 시작값입니다. 메일을 읽어도, 담당자를 바꿔도 기한은 계속 가고, 처리가 끝나야 멈춥니다.

<figure class="fail-task-embed">
<style>
.fail-task-embed{margin:2em 0;padding:1em .5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--ink:#1b2a41;--muted:#54667e;--accent:#1f6fd0;--box:#ffffff;}
[data-theme="dark"] .fail-task-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--ink:#e6eefc;--muted:#98abc9;--accent:#68b6ff;--box:#12213a;}
.fail-task-embed svg{display:block;width:100%;max-width:400px;height:auto;margin:0 auto;}
.fail-task-embed .ft-group{fill:none;stroke:var(--muted);stroke-width:1;stroke-dasharray:3 4;}
.fail-task-embed .ft-axis{fill:none;stroke:var(--muted);stroke-width:1.5;}
.fail-task-embed .ft-dot{fill:var(--muted);}
.fail-task-embed .ft-end{fill:var(--box);stroke:var(--muted);stroke-width:2;}
.fail-task-embed .ft-open{fill:var(--box);stroke:var(--accent);stroke-width:2;}
.fail-task-embed .ft-tick{fill:none;stroke:var(--accent);stroke-width:2;}
.fail-task-embed .ft-done{fill:var(--accent);}
.fail-task-embed .ft-title{fill:var(--ink);font-size:15px;font-weight:700;}
.fail-task-embed .ft-name{fill:var(--ink);font-size:14px;font-weight:700;text-anchor:middle;}
.fail-task-embed .ft-sub{fill:var(--muted);font-size:13px;}
.fail-task-embed .ft-time{fill:var(--accent);font-size:13px;font-weight:700;}
.fail-task-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;word-break:keep-all;}
</style>
<svg viewBox="0 0 360 326" role="img" aria-label="위쪽은 알림 한 번. 메일이 한 번 간 뒤 다시 알리는 것이 없고, 마감 뒤 고객 문의로 알게 된다. 아래쪽은 끝날 때까지 열려 있는 일. 바로 담당자에게, 24시간에 담당자와 팀장에게, 48시간에 담당자와 부서장에게 알리며, 읽음이 아니라 처리 완료에서만 닫힌다.">
<rect class="ft-group" x="6" y="4" width="348" height="102" rx="10"/>
<text class="ft-title" x="16" y="27">떠오르는 답: 알림 한 번</text>
<path class="ft-axis" d="M28 58H322"/>
<circle class="ft-dot" cx="28" cy="58" r="6"/>
<circle class="ft-end" cx="328" cy="58" r="6"/>
<text class="ft-sub" x="18" y="86">메일 한 통</text>
<text class="ft-sub" text-anchor="middle" x="175" y="49">다시 알리는 것이 없음</text>
<text class="ft-sub" text-anchor="end" x="344" y="86">마감 뒤 문의로 앎</text>
<text class="ft-title" x="16" y="137">고친 답: 끝날 때까지 열린 일</text>
<rect class="ft-open" x="28" y="152" width="300" height="42" rx="8"/>
<text class="ft-name" x="178" y="178">할 일 하나: 열려 있음</text>
<circle class="ft-done" cx="338" cy="173" r="7"/>
<path class="ft-tick" d="M32 194V214M148 194V214M254 194V214"/>
<text class="ft-time" x="24" y="232">바로</text>
<text class="ft-time" text-anchor="middle" x="148" y="232">24시간</text>
<text class="ft-time" text-anchor="middle" x="254" y="232">48시간</text>
<text class="ft-sub" x="24" y="252">담당자</text>
<text class="ft-sub" text-anchor="middle" x="148" y="252">담당자</text>
<text class="ft-sub" text-anchor="middle" x="148" y="270">팀장</text>
<text class="ft-sub" text-anchor="middle" x="254" y="252">담당자</text>
<text class="ft-sub" text-anchor="middle" x="254" y="270">부서장</text>
<text class="ft-time" text-anchor="end" x="348" y="142">처리 완료</text>
<text class="ft-name" x="180" y="308">"읽음"은 시계를 멈추지 않음</text>
</svg>
<figcaption>알림은 지나가고, 할 일은 끝나야 닫힙니다.</figcaption>
</figure>

여기서 배운 것은 **사람에게 넘기는 것은 알림을 보내는 일이 아니라, 끝나야 닫히는 상태를 만드는 일**이라는 점입니다. 잃는 것은 할 일을 모으는 처리함을 만들어 지켜봐야 한다는 것과, 윗사람이 받는 알림이 늘어난다는 것입니다.

빈틈도 남아 있습니다. 이 글에서 말한 보류는 키 기한이 지난 건이므로, "다시 보내기"를 고르면 고객이 두 번 받을 수 있습니다. 담당자는 이 위험을 알고 골라야 합니다. 또 에스컬레이션은 알리는 장치일 뿐이라, 마감 창 72시간(발송을 시작해 끝낼 때까지 쓸 수 있는 시간) 안에 처리된다고 보장하지 않습니다.

**여기까지 제가 하려던 이야기는** 이렇습니다. 모르는 발송과 틀린 고지서에 이어, 사람의 할 일도 끝날 때까지 남는 상태가 됐습니다. 그렇다면 다음에 실패를 설계할 때는 무엇부터 물어야 할까요?

## 그래서 무엇을 배웠나

재시도 횟수는 설정값이라 운영하면서 바꿀 수 있습니다. 바꾸기 어려운 쪽은 그 횟수를 다 쓴 자리에 무엇이 있느냐입니다. 상태가 없으면 "모름"은 "실패"로 적히고, 틀린 고지서는 덮어써지고, 사람의 일은 메일함에 남습니다.

그래서 실패를 설계할 때 먼저 둘 질문은 이것입니다. 시스템이 여기서 멈추면 **무엇이 남고, 누가 보고, 무엇을 근거로 다시 움직이는가?** 답이 비어 있는 자리에는 횟수를 아무리 잘 정해도 대처가 없습니다.
